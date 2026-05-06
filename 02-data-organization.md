# 데이터 정리 워크플로 (균질 노드 환경)

> 학습 노트 — 노드를 hot/warm/cold로 나누지 않고, **데이터 자체**를 어떻게 분류·인덱싱할지로 운영하는 패턴
> 대상: 모든 노드가 동등한 role을 가진 클러스터 (소~중 규모, 홈랩, 단일 워크로드)

---

## TL;DR

```
[hot/warm/cold 분리 안 하는 환경의 운영 핵심]

  ❌ 노드 단계 = hot/warm/cold       ← 안 씀
  ✅ 데이터 분리 = 인덱스 설계        ← 여기에 집중

  설계 기준 4가지:
    1. 도메인별 분리        (users / products / logs)
    2. 시간별 분리          (logs-2026.05.07)
    3. 환경별 분리          (prod-* / dev-*)
    4. 테넌트별 분리        (tenant-A-*)

  자동화 도구:
    - Index Template / Component Template     (새 인덱스 매핑 자동 적용)
    - Alias                                   (카테고리화 / 무중단 전환)
    - Reindex API                             (매핑 변경 시 마이그레이션)
```

---

## 1. 노드 구성 — 균질(Homogeneous) 클러스터

### 모든 노드가 동등한 경우

```yaml
# 모든 노드 elasticsearch.yml
node.roles: [master, data, ingest]
```

**장점**:
- 설계 단순
- 노드 간 부하 균등 (어떤 shard든 어디든 갈 수 있음)
- 소규모 운영 비용 ↓

**단점**:
- 데이터 양이 커지면 모든 노드가 동일하게 비싼 SSD 필요
- 오래된 데이터도 hot 데이터와 같은 자원 점유

### 균질 vs 분리, 언제 뭘 쓰나

| 환경 | 권장 |
|------|------|
| 노드 ≤ 10개, 데이터 < 1TB | **균질** (단순함이 이득) |
| 노드 10~50개, 시계열 데이터 비중 큼 | **role 분리** 검토 |
| 노드 50개+, 1년치 보관 | **role 분리 + ILM** 거의 필수 |

**우리 환경 입장**: 균질 노드 + 데이터 정리 전략으로 충분.

---

## 2. 인덱스 분리 기준 (핵심 설계 결정)

### 기준 A — 도메인별

각 데이터의 **성격이 다르면 인덱스 분리**.

```
users          ← 사용자 프로필 (검색·업데이트 자주)
products       ← 상품 카탈로그 (검색 위주)
orders         ← 주문 (시계열 + 업데이트)
audit-events   ← 감사 로그 (append-only)
```

**왜 분리하나**:
- 매핑(필드 스키마)이 다름 — 한 인덱스에 섞으면 매핑 충돌
- 검색 패턴이 다름 — 별도 shard 설정 가능
- 데이터 보존 정책이 다름 — users는 영구, audit은 90일

### 기준 B — 시간별 (시계열만 해당)

데이터가 **계속 쌓이고 오래된 건 안 읽으면**:

```
logs-2026.05.06
logs-2026.05.07
logs-2026.05.08
```

**효과**:
- 오래된 인덱스 **통째 삭제** (delete_by_query 대비 비용 거의 0)
- 검색 시 시간 범위로 대상 인덱스 자동 제한
- 인덱스 1개당 크기 통제 가능

### 기준 C — 환경별

```
prod-users / dev-users / staging-users
prod-logs-2026.05.07 / dev-logs-2026.05.07
```

**왜**: 환경 격리, 권한 분리, 실수로 prod 데이터 건드리는 사고 방지.

### 기준 D — 테넌트별

```
tenant-acme-orders
tenant-globex-orders
tenant-soylent-orders
```

**효과**: 테넌트 데이터 완전 격리, 특정 테넌트만 백업/삭제 가능.

**주의**: 테넌트가 수백~수천이면 인덱스 폭증 → custom routing key 방식이 더 적합 (tenant_id를 routing key로 두면 같은 인덱스 안에서도 같은 shard에 몰림).

---

## 3. 인덱스 명명 규칙

좋은 명명 = 패턴 매칭으로 한 번에 검색 가능.

### 권장 패턴

```
<domain>-<env>-<YYYY.MM.DD>
└──────┘ └───┘ └──────────┘
  도메인  환경    날짜 (시계열만)

예시:
  logs-prod-2026.05.07
  logs-dev-2026.05.07
  events-prod-2026.05.07
  users-prod              (시계열 아님 → 날짜 없음)
```

### 패턴 매칭 검색

```http
GET logs-prod-*/_search       # prod 로그 전부
GET logs-*-2026.05.*/_search  # 5월 모든 환경 로그
GET *-prod-*/_search          # 모든 prod 시계열 데이터
```

### 피해야 할 명명

| 나쁜 예 | 이유 |
|--------|------|
| `Logs_Prod_May` | 대문자/언더스코어 — ES 권장 안 함 |
| `logs_2026_05_07` | 패턴 매칭 어려움 (`logs_*` 하면 다 잡힘) |
| `prod-data` | 도메인이 뭔지 모름 |
| `app1`, `app2` | 의미 없는 식별자 |

---

## 4. 매핑(Mapping) 설계 — 가장 중요한 한 번의 결정

### Dynamic vs Explicit

ES는 매핑 안 정해주면 첫 문서 보고 **자동 추론** (dynamic mapping). 학습용으론 편하지만 운영에선 위험:

```json
// 첫 문서
{ "user_id": "12345" }
// → ES가 자동으로 user_id를 text로 추론

// 두 번째 문서
{ "user_id": 12345 }
// → 매핑 충돌 에러 (text였는데 long 들어옴)
```

→ 운영 인덱스는 **반드시 explicit mapping** 정의.

### 자주 쓰는 필드 타입

| 타입 | 용도 | 비고 |
|------|------|------|
| `keyword` | 정확 일치 검색 (ID, 태그, 상태) | 집계·정렬 가능. 대소문자 구분 |
| `text` | 전문 검색 (본문, 제목) | analyzer 거침. 정렬 불가 |
| `long` / `integer` | 숫자 | 범위 검색·집계 |
| `double` / `float` | 실수 | 가격, 점수 |
| `date` | 날짜 | ISO 8601 권장 |
| `boolean` | true/false | |
| `ip` | IP 주소 | 범위 검색 가능 |
| `geo_point` | 위경도 | 거리 검색 |
| `object` / `nested` | 중첩 객체 | nested는 배열 안 객체 검색 시 |

### 한 필드에 두 타입 — multi-fields

전문 검색도 하고 정확 일치도 해야 하면:

```json
"title": {
  "type": "text",            // "엘라스틱 검색" 검색 가능
  "fields": {
    "keyword": {
      "type": "keyword"       // title.keyword로 정확 일치 + 정렬
    }
  }
}
```

### 한국어 검색 — Nori analyzer

```http
PUT my-index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "korean": {
          "type": "nori"
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "korean"
      }
    }
  }
}
```

→ "엘라스틱서치는 검색 엔진이다" → ["엘라스틱", "서치", "검색", "엔진"] 으로 형태소 분석.

---

## 5. Index Template + Component Template

매번 새 인덱스 만들 때마다 매핑 박는 건 비효율. **템플릿이 패턴 매칭 인덱스에 자동 적용**.

### Component Template — 부품 재사용 (ES 7.8+)

```http
# 부품 1: 시계열 공통 settings
PUT _component_template/timeseries-settings
{
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.refresh_interval": "5s"
    }
  }
}

# 부품 2: 표준 timestamp 매핑
PUT _component_template/timestamp-mapping
{
  "template": {
    "mappings": {
      "properties": {
        "@timestamp": { "type": "date" },
        "host": { "type": "keyword" }
      }
    }
  }
}
```

### Index Template — 부품 조립

```http
PUT _index_template/logs-template
{
  "index_patterns": ["logs-*"],
  "composed_of": ["timeseries-settings", "timestamp-mapping"],
  "template": {
    "mappings": {
      "properties": {
        "level": { "type": "keyword" },
        "message": { "type": "text" }
      }
    }
  }
}
```

→ 이후 `logs-*` 패턴 인덱스 만들면 **자동으로 두 부품 + 추가 매핑 적용**.

```http
PUT logs-2026.05.07    # 위 템플릿 자동 적용됨
```

---

## 6. Alias로 카테고리화

물리적 인덱스를 그대로 두고, 논리적 그룹화.

### Read Alias — 검색 그룹

```http
POST _aliases
{
  "actions": [
    { "add": { "index": "logs-2026.05.06", "alias": "logs-recent" } },
    { "add": { "index": "logs-2026.05.07", "alias": "logs-recent" } }
  ]
}

# 검색 시
GET logs-recent/_search
```

### Filtered Alias — 권한/조건 분리

```http
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "orders",
        "alias": "orders-2026",
        "filter": { "range": { "created_at": { "gte": "2026-01-01" } } }
      }
    }
  ]
}
```

→ `orders-2026` alias로 검색하면 자동으로 2026년 데이터만 조회.

---

## 7. 데이터 정리·삭제 (ILM 없이)

ILM phase 자동화를 안 쓰는 환경에서 어떻게 오래된 데이터를 처리할지.

### 방법 A — 인덱스 통째 삭제 (권장)

시계열 인덱스라면:

```http
DELETE logs-2026.04.*    # 4월 인덱스 통째 삭제 (가장 빠름)
```

**자동화**: 간단한 cron 스크립트 또는 K8s CronJob:

```bash
#!/bin/bash
# 30일 이전 logs 인덱스 삭제
CUTOFF=$(date -d "30 days ago" +%Y.%m.%d)
curl -X GET "$ES/_cat/indices/logs-*?h=index" \
  | awk -v c="logs-$CUTOFF" '$1 < c { print $1 }' \
  | xargs -I {} curl -X DELETE "$ES/{}"
```

### 방법 B — `_delete_by_query` (느림, 비권장)

특정 조건만 삭제해야 하면:

```http
POST orders/_delete_by_query
{
  "query": {
    "range": { "created_at": { "lt": "2025-01-01" } }
  }
}
```

**주의**:
- 문서를 하나씩 tombstone 처리 → 디스크 즉시 안 줄어듦
- `forcemerge` 필요 (그래도 인덱스 통째 삭제 대비 10~100배 느림)

### 방법 C — Snapshot 후 삭제

장기 보관용:

```http
PUT _snapshot/my-repo/snap-2026-04
{
  "indices": "logs-2026.04.*"
}

# 백업 후 인덱스 삭제
DELETE logs-2026.04.*
```

---

## 8. 매핑 변경 = Reindex 워크플로

ES 인덱스 매핑은 **생성 후 대부분 변경 불가** (필드 추가는 가능, 타입 변경은 불가).
변경하려면 새 인덱스 만들고 데이터 복사 → alias 갈아끼우기.

### 무중단 마이그레이션 패턴

```http
# 1. 새 매핑으로 신규 인덱스 생성
PUT users-v2
{
  "mappings": { ...새 매핑... }
}

# 2. 데이터 복사
POST _reindex
{
  "source": { "index": "users-v1" },
  "dest":   { "index": "users-v2" }
}

# 3. alias 한 번에 전환 (atomic)
POST _aliases
{
  "actions": [
    { "remove": { "index": "users-v1", "alias": "users" } },
    { "add":    { "index": "users-v2", "alias": "users" } }
  ]
}

# 4. 검증 후 구 인덱스 삭제
DELETE users-v1
```

**핵심**: 클라이언트가 `users` alias로 접근하고 있어서, 3번 한 줄에 무중단 전환.

---

## 9. 진단 명령 (데이터 정리 관점)

```http
# 인덱스별 크기 + 문서 수 확인
GET _cat/indices?v&s=store.size:desc

# 매핑 확인
GET <index>/_mapping

# 매핑이 패턴 인덱스에 어떻게 적용됐는지
GET _index_template/logs-template

# Alias 매핑 확인
GET _alias
GET <index>/_alias

# Component 템플릿 목록
GET _component_template

# 동적으로 추론된 의외의 필드 찾기 (mapping explosion 진단)
GET <index>/_mapping
# → properties 가 100개 넘으면 dynamic mapping 폭주 의심
```

---

## 10. 우리 환경 적용 가이드

| 데이터 종류 | 인덱스 분리 기준 | 매핑 전략 | 정리 방법 |
|------------|----------------|----------|----------|
| 블로그 글 (정적) | 도메인 — `blog-posts` | explicit + nori | 거의 안 지움 |
| Hugo 빌드 로그 | 시간 — `build-logs-YYYY.MM` | dynamic OK | 30일 후 인덱스 삭제 |
| crypto-cti 거래 | 시간 — `cti-tx-YYYY.MM` | explicit (필드 많음) | 1년 후 snapshot 후 삭제 |
| address_tags | 도메인 — `address-tags` | explicit + keyword 위주 | 영구 보관 |
| ai-platform 이벤트 | 시간 — `ai-events-YYYY.MM.DD` | dynamic OK | 60일 후 삭제 |

---

## 다음 학습 갈래

- [ ] Component Template 실제 작성 — homelab 데이터 종류별 부품 만들기
- [ ] Reindex 실습 — 매핑 충돌 시뮬레이션 후 무중단 전환
- [ ] Mapping explosion 진단 — dynamic mapping 폭주 시 어떻게 알아차리나
- [ ] Nori 한국어 형태소 분석 — 토큰이 어떻게 잘리는지 직접 확인
- [ ] Snapshot + S3 연결 — 인덱스 백업 후 삭제 워크플로
