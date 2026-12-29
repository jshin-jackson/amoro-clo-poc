# Apache Amoro 설치 및 자동 Compaction 검증 Runbook

**CLO Alternative PoC | 2026-12-28**  
Apple Silicon MacBook / Docker / Apache Amoro 0.9.0-incubating (c10547a)

자동 MINOR Optimization 2회 성공. 22,000건 전체 레코드 양방향 비교 불일치 0건. CLO 전체 대체 가능성은 미검증.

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

양방향 diff_count=0. 중복을 포함한 전체 행 값 동일. 재수행 시 실제 Snapshot ID 사용.

## 7. Troubleshooting
| 증상 | 조치 |
|---|---|
| MinIO 이미지 pull denied / 401 | bitnamilegacy 이미지 |
| Console 접속 불가 | MINIO_BROWSER=on |
| Catalog 생성 시 그룹 없음 | Optimizer Group 먼저 생성 |
| Cannot find memory in properties | memory=1024 |
| .files metadata table NoSuchNamespaceException | UI Files / Details / Snapshots 사용; 근본 원인 미확정 |
| Optimizing IDLE | 파일 수, Snapshot, 최적화 이력 확인 |

## 8. 종료 및 재시작
```bash
docker compose stop
docker compose up -d
```
재시작은 미검증. down -v는 MinIO volume 삭제. AMS 메타스토어 영속성 별도 검증 필요.

## 9. 최종 판정
- PASS: ARM64 Docker, REST Catalog, S3, Iceberg V2, 자동 MINOR Optimization 2회, Time Travel 및 전체 데이터 비교.
- FAIL: SQL metadata table 조회 (UI 대체).
- 미검증: 정확한 trigger, MAJOR/FULL, Delete, Snapshot Expiration, Orphan Cleanup, Partitioning, 동시성, External Catalog, HDFS/Ozone, Kerberos/Ranger, 대용량 성능 및 HA.

## 10. 공개본 안내
원본 Runbook 기반 공개용 텍스트 버전. 고객사 이름과 인증정보 제외. 스크린샷은 공개 전 검토가 필요하여 미포함. 문서 작성 중 환경 재실행하지 않음.
