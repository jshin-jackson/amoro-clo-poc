# Apache Amoro 설치, 자동 Compaction 및 Snapshot Expiration 검증 Runbook

**CLO Alternative PoC | 2026-12-28 ~ 2026-12-29**  
Apple Silicon MacBook / Docker / Apache Amoro 0.9.0-incubating (c10547a)

자동 MINOR Optimization 및 Automatic Snapshot Expiration 성공. 최종 23,000건, Compaction 전후 전체 레코드 양방향 비교 불일치 0건. CLO 전체 대체 가능성은 미검증.

## 1. 구성
ARM64 Docker, Amoro AMS 및 Spark Terminal, Internal Iceberg REST Catalog, Local Optimizer (1 core / 1 GB), MinIO S3 warehouse.

## 2. Docker 설치
[Apache Amoro Quick Start](https://amoro.apache.org/quick-start/). MinIO 이미지 pull 실패로 bitnamilegacy 이미지 사용. 세 이미지 모두 linux/arm64 확인.

```bash
uname -m
docker pull apache/amoro:latest
docker pull bitnamilegacy/minio:latest
docker pull bitnamilegacy/minio-client:latest
mkdir -p ~/amoro-poc/amoro
cd ~/amoro-poc
```

compose.yaml (공개용으로 인증정보를 환경변수로 대체; 변경 후 재실행 미검증). MINIO_ROOT_USER 및 MINIO_ROOT_PASSWORD를 설정한다.

```yaml
services:
  minio:
    image: bitnamilegacy/minio:latest
    container_name: minio
    environment:
      - MINIO_ROOT_USER=${MINIO_ROOT_USER}
      - MINIO_ROOT_PASSWORD=${MINIO_ROOT_PASSWORD}
      - MINIO_DOMAIN=minio
      - MINIO_API_PORT_NUMBER=9000
      - MINIO_CONSOLE_PORT_NUMBER=9001
      - MINIO_BROWSER=on
    networks:
      amoro_network:
        aliases:
          - warehouse.minio
    ports:
      - "9001:9001"
      - "9000:9000"
    volumes:
      - minio_data:/bitnami/minio/data
  mc:
    depends_on:
      - minio
    image: bitnamilegacy/minio-client:latest
    container_name: mc
    networks:
      amoro_network:
    environment:
      - AWS_ACCESS_KEY_ID=${MINIO_ROOT_USER}
      - AWS_SECRET_ACCESS_KEY=${MINIO_ROOT_PASSWORD}
      - AWS_REGION=us-east-1
    entrypoint:
      - /bin/bash
      - -c
      - |
        until mc alias set minio http://minio:9000 "$$AWS_ACCESS_KEY_ID" "$$AWS_SECRET_ACCESS_KEY" && mc ls minio; do
          sleep 2
        done
        mc mb --ignore-existing minio/warehouse || exit 1
        mc anonymous set public minio/warehouse || exit 1
    restart: "no"
  amoro:
    image: apache/amoro:latest
    container_name: amoro
    depends_on:
      mc:
        condition: service_completed_successfully
    ports:
      - "8081:8081"
      - "1630:1630"
      - "1260:1260"
    environment:
      - JVM_XMS=1024
    networks:
      amoro_network:
    volumes:
      - ./amoro:/tmp/warehouse
    command: ["/entrypoint.sh", "ams"]
    tty: true
    stdin_open: true
networks:
  amoro_network:
    driver: bridge
volumes:
  minio_data:
```

```bash
docker compose up -d
docker compose ps -a
docker logs mc
docker logs --tail 100 amoro
```

MinIO Console: http://localhost:9001. Amoro UI: http://localhost:1630. mc exited (0), minio/amoro running 확인. 로컬 PoC 전용: 공개 bucket, 외부 바인딩 포트, legacy 이미지 및 latest 태그는 운영 환경에 부적합하다.

## 3. Optimizer 및 Catalog
Optimizing → Optimizer Groups → Add Group: local-optimizer, localContainer, memory=1024.

| Catalog 설정 | 값 |
|---|---|
| Name | iceberg_catalog |
| Metastore | Internal |
| Table Format | Iceberg |
| Optimizer Group | local-optimizer |
| Storage | S3 |
| Endpoint | http://minio:9000 |
| Region | us-east-1 |
| Authentication | AK/SK (로컬 MinIO 인증정보) |
| warehouse | s3://warehouse/ |
| s3.path-style-access | true |

REST URI: http://127.0.0.1:1630/api/iceberg/rest.

Optimizing → Optimizers → Create Optimizer: local-optimizer, Parallelism 1. RUNNING, 1 Core / 1 G 확인.

## 4. 테이블 생성 및 데이터 입력
Terminal → Use iceberg_catalog. SQL 각각 실행.

```sql
SHOW DATABASES;
CREATE DATABASE iceberg_catalog.poc;
CREATE TABLE iceberg_catalog.poc.compaction_test (
 id BIGINT, device_id STRING, temperature DOUBLE, event_time TIMESTAMP
) USING iceberg TBLPROPERTIES (
 'format-version'='2',
 'write.format.default'='parquet',
 'self-optimizing.enabled'='true'
);
INSERT INTO iceberg_catalog.poc.compaction_test
SELECT id, CONCAT('DEVICE_', CAST(id % 100 AS STRING)),
 ROUND(20 + RAND() * 80, 2), CURRENT_TIMESTAMP()
FROM range(1000);
SELECT COUNT(*) FROM iceberg_catalog.poc.compaction_test;
```

실측: 1,000건, 1 file, 6.47 KB, ZSTD, Health Score 100.

## 5. 자동 Compaction
다음 INSERT를 별도 실행으로 반복한다. 첫 10회 이후 1차 최적화, 추가 10회 이후 21,000건 및 11개 파일 확인.

```sql
INSERT INTO iceberg_catalog.poc.compaction_test
SELECT id + 1000, CONCAT('DEVICE_', CAST(id % 100 AS STRING)),
 ROUND(20 + RAND() * 80, 2), CURRENT_TIMESTAMP()
FROM range(1000);
SHOW TBLPROPERTIES iceberg_catalog.poc.compaction_test;
```

21,000건 상태에서 추가 1회:

```sql
INSERT INTO iceberg_catalog.poc.compaction_test
SELECT id + 21000, CONCAT('DEVICE_', CAST(id % 100 AS STRING)),
 ROUND(20 + RAND() * 80, 2), CURRENT_TIMESTAMP()
FROM range(1000);
```

Tables → compaction_test → Optimizing / Details / Files / Snapshots 확인.

| 지표 | 1차 | 2차 |
|---|---:|---:|
| Records | 11,000 | 22,000 |
| Input files | 11 | 12 |
| Output files | 1 | 1 |
| Input size | 66.20 KB | 109.83 KB |
| Output size | 44.13 KB | 71.21 KB |
| 파일 수 감소율 | 90.91% | 91.67% |
| 파일 크기 감소율 | 33.34% | 35.16% |
| Duration | 1s | <1s |
| Status | SUCCESS | SUCCESS |

1차 Process ID 1473286211166208, 2차 1473290515087360. 정확한 자동 최적화 trigger는 미확정. 이전 Snapshot 참조 파일은 유지될 수 있다.

## 6. Snapshot 및 데이터 정합성

| 구분 | Snapshot ID | Records |
|---|---|---:|
| Before | 2766704189344569116 | 22000 |
| After | 4036314992129487534 | 22000 |

```sql
WITH before_compaction AS (
 SELECT * FROM iceberg_catalog.poc.compaction_test
 VERSION AS OF 2766704189344569116
), after_compaction AS (
 SELECT * FROM iceberg_catalog.poc.compaction_test
 VERSION AS OF 4036314992129487534
)
SELECT 'before_minus_after' AS check_type, COUNT(*) AS diff_count
FROM (SELECT * FROM before_compaction EXCEPT ALL SELECT * FROM after_compaction) AS diff1
UNION ALL
SELECT 'after_minus_before' AS check_type, COUNT(*) AS diff_count
FROM (SELECT * FROM after_compaction EXCEPT ALL SELECT * FROM before_compaction) AS diff2;
```

양방향 diff_count=0. 중복을 포함한 전체 행 값 동일. 재수행 시 실제 Snapshot ID 사용. 아래 자동 만료 테스트 이후 이 절의 두 Snapshot은 만료되었으므로 과거 검증 기록으로만 사용한다.


## 7. Automatic Snapshot Expiration (2026-12-29)

### 7.1 검증 환경 및 초기 상태

Apache Amoro 0.9.0-incubating (c10547a), Iceberg V2, MinIO, 기존 compaction_test 테이블 사용. 초기 22,000건, 최신 Snapshot의 활성 데이터 파일 1개, MinIO data 경로의 물리적 Parquet 객체 13개.

| Snapshot ID | Operation | Records | Data files |
|---|---|---:|---:|
| 2766704189344569116 | append | 22,000 | 12 |
| 4036314992129487534 | replace (optimizing) | 22,000 | 1 |

### 7.2 자동 만료 실행 주기 설정

로컬 PoC 전용으로 실행 주기를 1시간에서 1분으로 단축한다. 기존 설정을 먼저 백업한다.

```bash
docker exec amoro cp /usr/local/amoro/conf/plugins/process-factories.yaml /usr/local/amoro/conf/plugins/process-factories.yaml.bak
docker exec amoro sed -i 's/expire-snapshots.interval: "1h"/expire-snapshots.interval: "1min"/' /usr/local/amoro/conf/plugins/process-factories.yaml
docker exec amoro grep -A 1 'expire-snapshots.enabled' /usr/local/amoro/conf/plugins/process-factories.yaml
docker restart amoro
```

```yaml
expire-snapshots.enabled: "true"
expire-snapshots.interval: "1min"
```

Amoro UI의 Cleanup 이력에서 EXPIRE-SNAPSHOTS / SUCCESS 확인. 설정은 1분이며 실측 실행 간격은 약 2분, 실행 시간은 약 5초였다.

### 7.3 테이블 보존 정책 설정

Spark Terminal에서 실행한다.

```sql
ALTER TABLE iceberg_catalog.poc.compaction_test SET TBLPROPERTIES (
    'table-expire.enabled'='true',
    'snapshot.keep.duration'='5min',
    'snapshot.keep.min-count'='1'
);
SHOW TBLPROPERTIES iceberg_catalog.poc.compaction_test;
```

TTL 5분은 테스트 전용이다. 최소 보존 개수 1은 설정값이며, 해당 정책의 독립 검증 결과를 의미하지 않는다.

### 7.4 신규 Snapshot 생성 및 자동 만료 확인

```sql
INSERT INTO iceberg_catalog.poc.compaction_test
SELECT id, CONCAT('expire_test_', CAST(id AS STRING)),
       ROUND(20.0 + RAND(42) * 15.0, 2), CURRENT_TIMESTAMP()
FROM RANGE(1000001, 1001001);
```

```bash
docker logs --since 15m amoro 2>&1 | grep -Ei 'Expiring snapshots older than|SnapshotsExpiringProcess|Cleaning up expired files'
```

신규 INSERT: 2026-12-29 08:34:46 UTC. 자동 만료 실행: 08:35:35.864 UTC. 실제 cutoff: 08:30:35.864 UTC (실행 시각 - 5분). 기존 Snapshot 2개가 자동 만료되었으며, 이어 자동 Compaction도 완료되었다. 수동 Snapshot 만료 명령은 실행하지 않았다.

Amoro UI → Tables → compaction_test → Snapshots에서 확인한 결과:

| Snapshot ID | Operation | Records | Data files |
|---|---|---:|---:|
| 4840515218912318657 | append | 23,000 | 2 |
| 7024986208506117484 | replace (optimizing) | 23,000 | 1 |

관찰된 만료 기준은 신규 append 이후 갱신되었다. TTL만으로 모든 이전 Snapshot이 즉시 삭제되는 것은 아니며, 보존 조건을 고려한다.

### 7.5 MinIO 물리적 파일 정리

MinIO Console → warehouse/poc/compaction_test/data/ 확인.

| 지표 | 테스트 전 | 테스트 후 |
|---|---:|---:|
| 물리적 Parquet 객체 | 13 | 3 |
| 최신 Snapshot 활성 파일 | 1 | 1 |
| 전체 레코드 | 22,000 | 23,000 |

INSERT 및 Compaction으로 각각 1개 파일이 추가된 것을 고려하면 기존 객체 12개가 정리된 것으로 관찰된다. 물리적 객체 수 순감소율은 76.9%이며, 저장 용량 감소율은 아니다. 보존된 append Snapshot이 참조하는 파일은 유지된다.

### 7.6 데이터 건수 및 전체 레코드 정합성

```sql
SELECT COUNT(*) AS total_records,
       SUM(CASE WHEN device_id LIKE 'expire_test_%' THEN 1 ELSE 0 END) AS new_records,
       SUM(CASE WHEN device_id LIKE 'expire_test_%' THEN 0 ELSE 1 END) AS original_records
FROM iceberg_catalog.poc.compaction_test;
```

| total_records | new_records | original_records |
|---:|---:|---:|
| 23000 | 1000 | 22000 |

```sql
WITH before_data AS (
    SELECT * FROM iceberg_catalog.poc.compaction_test
    VERSION AS OF 4840515218912318657
), after_data AS (
    SELECT * FROM iceberg_catalog.poc.compaction_test
    VERSION AS OF 7024986208506117484
)
SELECT 'before_minus_after' AS check_type, COUNT(*) AS diff_count
FROM (SELECT * FROM before_data EXCEPT ALL SELECT * FROM after_data) a
UNION ALL
SELECT 'after_minus_before' AS check_type, COUNT(*) AS diff_count
FROM (SELECT * FROM after_data EXCEPT ALL SELECT * FROM before_data) b;
```

| check_type | diff_count |
|---|---:|
| before_minus_after | 0 |
| after_minus_before | 0 |

보존된 두 Snapshot 사이에서 중복을 포함한 전체 레코드 값이 동일함을 확인했다. 재수행 시 실제 Snapshot ID를 사용한다.

### 7.7 만료된 Snapshot의 Time Travel 검증

```sql
SELECT COUNT(*) FROM iceberg_catalog.poc.compaction_test
VERSION AS OF 2766704189344569116;
```

예상 및 실제 결과: `Cannot find snapshot with ID 2766704189344569116`. 의도된 negative test로 PASS. 만료된 Snapshot은 더 이상 Time Travel로 조회할 수 없다.

### 7.8 테스트 설정 복원

```sql
ALTER TABLE iceberg_catalog.poc.compaction_test
UNSET TBLPROPERTIES IF EXISTS (
    'table-expire.enabled',
    'snapshot.keep.duration',
    'snapshot.keep.min-count'
);
SHOW TBLPROPERTIES iceberg_catalog.poc.compaction_test;
```

세 속성 제거, self-optimizing.enabled=true 및 최신 Snapshot ID 유지 확인.

```bash
docker exec amoro cp /usr/local/amoro/conf/plugins/process-factories.yaml.bak /usr/local/amoro/conf/plugins/process-factories.yaml
docker exec amoro grep -A 1 'expire-snapshots.enabled' /usr/local/amoro/conf/plugins/process-factories.yaml
```

설정 파일에서 enabled=true, interval=1h 복원 확인. 실행 중인 AMS에 적용하려면 다음 명령을 실행한다.

```bash
docker restart amoro
```

복원 후 최종 재시작 및 데이터 재확인은 아직 수행 결과가 확인되지 않았다. 설정 복원은 이미 만료된 Snapshot이나 삭제된 파일을 복구하지 않는다.

## 8. Troubleshooting
| 증상 | 조치 |
|---|---|
| MinIO 이미지 pull denied / 401 | bitnamilegacy 이미지 |
| Console 접속 불가 | MINIO_BROWSER=on |
| Catalog 생성 시 그룹 없음 | Optimizer Group 먼저 생성 |
| Cannot find memory in properties | memory=1024 |
| .files metadata table NoSuchNamespaceException | UI Files / Details / Snapshots 사용; 근본 원인 미확정 |
| Optimizing IDLE | 파일 수, Snapshot, 최적화 이력 확인 |

## 9. 종료 및 재시작
```bash
docker compose stop
docker compose up -d
```
docker restart amoro 이후 자동 Snapshot Expiration 재실행 확인. compose stop/up 재시작은 별도 미검증. down -v는 MinIO volume 삭제. AMS 메타스토어 영속성 별도 검증 필요.

## 10. 최종 판정
- PASS: ARM64 Docker, REST Catalog, S3, Iceberg V2, 자동 MINOR Optimization, Automatic Snapshot Expiration, 물리적 파일 정리, 유효/만료 Snapshot Time Travel 검증 및 전체 데이터 비교.
- 미검증: 정확한 trigger, MAJOR/FULL, Delete, 최소 Snapshot 보존 개수 독립 검증, Orphan Cleanup, Partitioning, 동시성, External Catalog, HDFS/Ozone, Kerberos/Ranger, 대용량 성능 및 HA.

## 11. 공개본 안내
원본 Runbook 기반 공개용 텍스트 버전. 고객사 이름과 인증정보 제외. 스크린샷은 공개 전 검토가 필요하여 미포함. 문서 작성 중 환경 재실행하지 않음.
