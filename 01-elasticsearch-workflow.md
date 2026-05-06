# Elasticsearch 운영 워크플로

> 학습 노트 — 노드 역할, 샤드 분배, ILM / Rollover 자동화
> 목적: ES가 "데이터 자동으로 흘러가는 것처럼" 보이는 메커니즘을 정확히 이해하기

---

## TL;DR — 한 장 요약

```
[설계는 사람이 한 번]
  1. 노드에 role 부여 (master / data_hot / data_warm / data_cold / data_frozen)
  2. ILM 정책 정의 (단계별 자동 액션)
  3. 인덱스 템플릿에 정책 연결
  4. write alias 또는 Data Stream 생성

[그 다음은 ES가 알아서]
  - 클라이언트는 alias 한 개에만 색인
  - shard 30GB 도달 → Rollover로 새 인덱스 자동 생성
  - 7일 지난 인덱스 → warm 노드로 shard 이동
  - 30일 지난 인덱스 → snapshot으로 변환
  - 365일 지난 인덱스 → 자동 삭제
```

---

## 1. 기본 모델

| 용어 | 정의 |
|------|------|
| **Index** | 논리적 데이터 단위 (예: `logs-2026.05.07`). 클라이언트가 보는 이름 |
| **Shard** | 인덱스가 물리적으로 쪼개진 조각. 실제 데이터 저장 단위 (Lucene 인덱스) |
| **Primary shard** | 원본 데이터 조각. 인덱스 생성 시 개수 고정 |
| **Replica shard** | 원본의 복제본. 다른 노드에 보관 → HA + 읽기 분산. 개수 변경 가능 |
| **Alias** | 여러 인덱스를 하나의 이름으로 묶는 포인터. 클라이언트가 인덱스 이름 변경을 모르게 함 |
| **Data Stream** | alias + rollover + ILM을 하나로 추상화한 신버전 (ES 7.9+) |

**왜 샤딩하나** — 3가지 이유:
1. **수평 확장**: 단일 노드 디스크 한계 돌파
2. **병렬 검색**: 쿼리가 모든 shard에서 동시 실행
3. **고가용성**: replica로 노드 장애 시 즉시 복구

---

## 2. 노드 역할 (Role)

### 역할 종류

| Role | 책임 | 특징 |
|------|------|------|
| `master` | 클러스터 메타데이터 관리 | 데이터 저장 X. 보통 3개 (홀수, quorum) |
| `data_hot` | 최근 데이터 (쓰기 + 검색 활발) | SSD, 빠른 CPU |
| `data_warm` | 7~30일 데이터 (읽기만) | HDD, 느린 CPU |
| `data_cold` | 30~90일 데이터 (가끔 검색) | searchable snapshot 형태 |
| `data_frozen` | 90일+ 데이터 (아카이브 검색) | S3 등 object storage 기반 |
| `ingest` | 색인 전 전처리 파이프라인 실행 | grok, geoip 등 |
| `coordinating` | 쿼리 라우팅 + 결과 병합만 | 데이터 X, master X |

### 설정 방법

```yaml
# elasticsearch.yml (노드 시작 시)
node.name: hot-node-01
node.roles: [data_hot]

# K8s ECK Operator의 경우
spec:
  nodeSets:
    - name: hot
      count: 5
      config:
        node.roles: [data_hot]
    - name: warm
      count: 3
      config:
        node.roles: [data_warm]
```

### 15개 노드 분배 예시

```
master 전용  3개 ── 메타데이터만, 데이터 X
data_hot     5개 ── SSD, 최근 7일
data_warm    4개 ── HDD, 7~30일
data_cold    2개 ── snapshot, 30~90일
data_frozen  1개 ── S3, 90일+
```

---

## 3. 샤드 분배 메커니즘 (가장 헷갈리는 부분)

문서 1개를 indexing 했을 때 **3단계 의사결정**이 동시에 일어남:

### 단계 1 — Routing (어느 shard로 갈지)

```
shard_id = hash(_routing 또는 _id) % number_of_primary_shards
```

- 같은 `_id`는 **항상 같은 shard**로 (deterministic)
- 그래서 primary shard 개수는 인덱스 생성 후 변경 불가 (변경하면 hash 결과가 달라져서 모든 문서를 재배치해야 함 → reindex)
- `_routing` 필드를 명시하면 같은 routing key를 가진 문서들이 같은 shard에 몰림 → multi-tenant 검색 최적화

### 단계 2 — Allocation Filter (그 shard가 살 수 있는 노드 풀)

인덱스 settings에 다음과 같이 박힘:

```json
{
  "index.routing.allocation.include._tier_preference": "data_hot"
}
```

→ ES는 `data_hot` role 가진 노드에만 그 shard를 배치.
→ ILM이 phase 전환 시 **이 설정을 자동으로 바꿈** (hot → warm → cold).
→ 즉, "shard가 다른 종류 노드로 이동"이 아니라 "할 수 있는 노드 풀이 바뀌면 ES가 알아서 옮김".

### 단계 3 — Balancer (풀 안에서 어느 노드 고를지)

같은 role 가진 노드들 사이에서 ES가 자동으로 균형:

- 디스크 사용률 균등
- 노드당 shard 개수 균등
- 같은 인덱스의 primary와 replica는 **반드시 다른 노드로** (HA 보장)
- `cluster.routing.allocation.awareness.attributes`로 zone/rack 분산 가능

### 정리: "노드별로 데이터가 섞여 들어가는" 정체

```
[indexing 요청]
       │
       ▼
(1) Routing 함수 → "이 문서는 shard 3번"
       │
       ▼
(2) Allocation Filter → "shard 3번은 data_hot 노드에만"
       │
       ▼
(3) Balancer → "data_hot 노드 5개 중 디스크 가장 여유로운 hot-node-02"
       │
       ▼
[hot-node-02의 shard 3에 저장 + replica는 hot-node-04에 복제]
```

사용자가 정의하는 건 (2)뿐. (1)·(3)은 ES가 자동.

---

## 4. 샤드·인덱스 설계 기준

### 룰

| 룰 | 값 | 이유 |
|---|---|---|
| Shard 1개 적정 크기 | **10GB ~ 50GB** | 너무 작으면 메타데이터 오버헤드, 크면 rebalance 느림 |
| 노드당 shard 한도 | **JVM heap 1GB당 20개 미만** | shard 메타데이터로 heap 잡아먹음 |
| Primary shard 개수 | **노드 개수의 배수** (검색 위주) | 균등 분산 |
| Primary shard 개수 변경 | **불가** | hash 함수 의존성. 변경하려면 reindex |

### 데이터 성격별 전략

#### A. 시계열 데이터 (로그·메트릭·CTI 이벤트·거래기록)

→ **시간 단위로 인덱스 자체를 분리** (한 인덱스 안에서 shard 늘리는 게 아님)

```
logs-2026.05.06
logs-2026.05.07
logs-2026.05.08
...
```

장점:
- 오래된 데이터 = **인덱스 통째 삭제** (delete_by_query 대비 비용 거의 0)
- 최근 인덱스만 hot 노드, 오래된 건 cold/frozen으로 자동 이동
- 각 인덱스는 primary 1~3개로도 충분 (총량은 인덱스 수로 분산)

#### B. 검색 위주 정적 데이터 (블로그 글, 상품 카탈로그)

→ **단일 인덱스 + 노드 수의 배수 shard**

```
blog-posts (primary=3, replica=1)  ← 노드 3개라면 정확히 1개씩
```

추가가 드물고 검색만 많으니 인덱스 분리 의미 없음.

#### C. Multi-tenant (고객사별 데이터)

| Tenant 수 | 전략 |
|----------|------|
| ≤ 50 | tenant별 인덱스 분리 |
| 수천 | 같은 인덱스 + custom routing key (tenant_id) — 검색 시 1개 shard만 조회 |

---

## 5. Rollover — 인덱스 자동 갈아타기

### 핵심 개념: Write Alias

```
write alias: "logs"          ← 클라이언트는 이 이름만 사용
              │
              └──> 현재 write index: logs-000001
```

### 트리거 조건 (셋 중 하나라도 충족 시)

| 조건 | 의미 |
|------|------|
| `max_primary_shard_size: 30gb` | shard 1개가 30GB 넘으면 |
| `max_age: 7d` | 인덱스 만든 지 7일 지나면 |
| `max_docs: 100000000` | 문서 1억 개 넘으면 |

### 동작

```
[Before]
logs (alias) ──> logs-000001 (write)  ← 30GB 도달

[Rollover 트리거]
logs-000002 자동 생성
logs (alias) ──> logs-000002 (write)
              └─> logs-000001 (read only, 더 이상 쓰기 X)

[클라이언트]
계속 "logs"로 indexing → 자동으로 logs-000002에 쓰임
검색은 "logs-*" 패턴이면 둘 다 조회
```

→ 클라이언트 코드는 인덱스 이름 변경을 **전혀 모르고 살아도 됨**.

---

## 6. ILM — 인덱스 생명주기 5단계

```
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌──────────┐   ┌────────┐
│  HOT    │──>│  WARM   │──>│  COLD   │──>│  FROZEN  │──>│ DELETE │
│ (쓰기+  │   │ (읽기   │   │ (가끔   │   │ (아카이브)│   │        │
│  검색)  │   │  자주)  │   │  검색)  │   │          │   │        │
└─────────┘   └─────────┘   └─────────┘   └──────────┘   └────────┘
   SSD          HDD          느린 HDD       S3 / object   삭제됨
```

### 단계별 자동 액션

| Phase | 트리거 시점 (예시) | 자동 액션 | 노드 |
|-------|-------------------|----------|------|
| **Hot** | 인덱스 생성 직후 | `rollover` (조건 충족 시 새 인덱스로 갈아탐) | `data_hot` |
| **Warm** | rollover 후 7일 | `shrink` (shard 합치기), `forcemerge` (segment 정리), `set_priority`, replica 줄이기 | `data_warm` |
| **Cold** | rollover 후 30일 | `searchable_snapshot` (snapshot 형태로 변환, 검색 가능) | `data_cold` |
| **Frozen** | rollover 후 90일 | partial mount (S3 저장, 캐시 통한 검색) | `data_frozen` |
| **Delete** | rollover 후 365일 | 인덱스 삭제 | — |

### Rollover와 ILM의 관계

```
ILM 정책 (전체 워크플로)
  ├─ Hot phase
  │   └─ rollover 액션  ← Rollover는 ILM의 한 액션
  ├─ Warm phase
  │   ├─ shrink
  │   ├─ forcemerge
  │   └─ allocate (warm 노드로 이동)
  ├─ Cold phase
  │   └─ searchable_snapshot
  └─ Delete phase
      └─ delete
```

Rollover는 단독 사용 가능하지만, 보통 ILM 정책 안의 한 단계로 묶어 씀.

---

## 7. 정책 정의 보일러플레이트 (Kibana → Dev Tools)

```http
# 1. ILM 정책 정의
PUT _ilm/policy/logs-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "30gb",
            "max_age": "7d"
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "shrink": { "number_of_shards": 1 },
          "forcemerge": { "max_num_segments": 1 },
          "allocate": { "number_of_replicas": 1 }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "searchable_snapshot": { "snapshot_repository": "my-s3-repo" }
        }
      },
      "delete": {
        "min_age": "365d",
        "actions": { "delete": {} }
      }
    }
  }
}

# 2. 인덱스 템플릿 — 어떤 인덱스 패턴이 이 정책 받을지
PUT _index_template/logs-template
{
  "index_patterns": ["logs-*"],
  "template": {
    "settings": {
      "index.lifecycle.name": "logs-policy",
      "index.lifecycle.rollover_alias": "logs",
      "number_of_shards": 3,
      "number_of_replicas": 1
    }
  }
}

# 3. 첫 인덱스 + write alias 생성
PUT logs-000001
{
  "aliases": {
    "logs": { "is_write_index": true }
  }
}

# 4. 클라이언트는 이제부터 "logs" alias로만 색인
POST logs/_doc
{ "message": "hello", "@timestamp": "2026-05-07T12:00:00Z" }
```

이 4개로 끝. 이후 모든 동작이 자동.

---

## 8. Data Streams — 신버전 추상화 (ES 7.9+)

위의 alias + rollover 보일러플레이트를 단순화:

```http
PUT _data_stream/logs
# 알아서 .ds-logs-2026.05.07-000001 만들고 alias 잡고 ILM 연결
```

차이:
- Data Stream은 **append-only** (update/delete by id 불가, 시계열 전용)
- alias 방식은 update 가능 (검색 위주 데이터에 적합)

→ **신규 시계열 데이터**라면 Data Streams. **검색 위주 + update 필요**면 alias 방식.

---

## 9. 진단·확인 명령

### 클러스터 단

```http
GET _cluster/health
GET _cluster/health?level=indices
GET _cat/nodes?v
GET _cat/nodes?v&h=name,node.role,heap.percent,disk.used_percent
```

### 인덱스 단

```http
GET _cat/indices?v&s=store.size:desc
GET <index>/_settings
GET <index>/_mapping
GET <index>/_count
```

### Shard 분배

```http
GET _cat/shards?v
GET _cat/shards/<index>?v&h=index,shard,prirep,state,docs,store,node

# 미배정 shard 원인
GET _cluster/allocation/explain
```

### ILM 상태

```http
# 모든 ILM 정책
GET _ilm/policy

# 특정 인덱스가 지금 어느 phase / step인지
GET <index>/_ilm/explain

# ILM이 멈췄나?
GET _ilm/status

# 막혔을 때 강제 진행
POST _ilm/start
POST <index>/_ilm/retry
```

### Kibana GUI 매핑

| 보고 싶은 것 | Kibana 위치 |
|------------|-------------|
| 인덱스 목록 / health / shard 수 | Stack Management → Index Management |
| ILM 정책 시각화 / 편집 | Stack Management → Index Lifecycle Policies |
| 클라이언트가 데이터를 보는 창구 | Stack Management → Data Views (구 Index Patterns) |
| Raw query 실행 | Management → Dev Tools → Console |

---

## 10. 흔한 문제 패턴

| 증상 | 원인 후보 | 진단 명령 |
|------|----------|----------|
| Cluster health = red | unassigned primary shard | `GET _cluster/allocation/explain` |
| Cluster health = yellow | unassigned replica (노드 부족) | `GET _cat/shards \| grep UNASSIGNED` |
| Kibana Discover에서 "No data" | Data View 미생성, 또는 timestamp 필드 잘못 지정 | Stack Management → Data Views |
| 인덱스는 있는데 count=0 | 클라이언트가 다른 인덱스로 보냄 / bulk 에러 무시 | Python 컨테이너 로그 확인 |
| ILM이 다음 phase로 안 넘어감 | rollover_alias 미설정, snapshot repo 미존재 | `GET <index>/_ilm/explain` 의 `step_info` |
| Small shard problem (검색 느림) | shard 1개당 데이터가 < 1GB로 너무 많이 쪼개짐 | `_cat/shards`로 store 컬럼 확인 |
| 노드 메모리 부족 | 노드당 shard가 너무 많음 (heap 1GB당 20개 초과) | `GET _cat/nodes?h=name,heap.percent,shard.count` |

---

## 부록: 데이터 흐름 다이어그램

```mermaid
flowchart TD
    A[Client app<br/>Python / Filebeat / Logstash] -->|POST /logs/_doc| B[Coordinating node]
    B --> C{Routing<br/>hash _id mod shards}
    C -->|shard 0| D[Allocation Filter<br/>data_hot only]
    C -->|shard 1| D
    C -->|shard 2| D
    D --> E[Balancer<br/>가장 여유로운 hot 노드 선택]
    E --> F[hot-node-02<br/>primary shard 1]
    F -.replica.-> G[hot-node-04<br/>replica shard 1]

    F -->|7일 후 ILM warm phase| H[warm 노드로 이동]
    H -->|30일 후 cold phase| I[Searchable snapshot]
    I -->|365일 후 delete phase| J[삭제]
```

---

## 다음 학습 갈래

- [ ] Docker Compose로 hot 2 + warm 1 + master 1 클러스터 띄워서 ILM phase 전환 직접 관찰
- [ ] `_cat/shards` 결과를 보면서 routing → allocation → balancer 흐름 추적
- [ ] Custom routing key 실험 — multi-tenant 검색 최적화
- [ ] Searchable Snapshot (S3) 연결 — cold/frozen phase 실전
- [ ] 장애 시뮬레이션 — 노드 1개 죽이고 unassigned shard 복구 과정 관찰
