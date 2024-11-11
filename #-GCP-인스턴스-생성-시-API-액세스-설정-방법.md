# GCP 인스턴스 생성 시 API 액세스 설정 방법

GCP에서 인스턴스를 생성할 때 API 액세스 범위를 설정하여 인스턴스가 특정 Google Cloud 서비스에 접근할 수 있도록 할 수 있습니다. 아래는 각 API 항목에 대해 권장되는 액세스 범위와 설정 방법을 설명합니다.

---

## API 액세스 범위 설정 방법

1. **Google Cloud Console**에서 **Compute Engine > VM 인스턴스** 페이지로 이동합니다.
2. 새 인스턴스를 만들려면 **인스턴스 만들기**를 클릭하고, 기존 인스턴스의 API 범위를 변경하려면 해당 인스턴스를 선택한 뒤 **수정**을 클릭합니다.
3. **ID 및 API 액세스** 섹션으로 이동합니다.
4. **API 액세스 범위** 항목에서, 각각의 API에 대해 원하는 액세스 범위를 선택할 수 있습니다.

---

## 각 항목의 설명과 권장 액세스 범위

### 사용자 정보
- 사용자의 기본 정보에 접근하기 위한 범위입니다.
- 권장 설정: `없음` 또는 `읽기 전용`

### 서비스 관리
- Google Cloud 서비스 관리를 위한 범위입니다.
- 권장 설정: `읽기 전용` 또는 `없음`

### 서비스 제어
- 서비스 제어 및 설정을 관리합니다.
- 권장 설정: `사용 설정됨`

### 작업 대기열
- Cloud Tasks를 통해 작업 대기열에 접근하는 범위입니다.
- 권장 설정: `없음` 또는 `사용 설정됨`

### 저장소 (Cloud Storage)
- Cloud Storage에 접근하는 범위입니다.
- 권장 설정:
  - `읽기 전용`: Cloud Storage에서 객체를 읽기만 할 경우
  - `읽기/쓰기`: 읽기 및 쓰기 접근이 필요한 경우

### 클라우드 소스 저장소
- Cloud Source Repositories에 접근하는 범위입니다.
- 권장 설정: `없음` (필요 시 `읽기 전용` 선택 가능)

### BigQuery
- BigQuery에 접근하는 범위입니다.
- 권장 설정: `없음` 또는 `사용 설정됨` (BigQuery 데이터 분석 필요 시)

### Bigtable 관리자 / Bigtable 데이터
- Bigtable 데이터 및 관리를 위한 범위입니다.
- 권장 설정: `없음` 또는 `사용 설정됨` (Bigtable 사용 시)

### Cloud 게시/구독 (Pub/Sub)
- Pub/Sub에 접근하는 범위입니다.
- 권장 설정: `없음` 또는 `사용 설정됨` (Pub/Sub 사용 시)

### Cloud Datastore
- Cloud Datastore에 접근하는 범위입니다.
- 권장 설정: `없음` 또는 `사용 설정됨` (Datastore 사용 시)

### Cloud Debugger
- 애플리케이션 디버깅을 위한 범위입니다.
- 권장 설정: `없음` 또는 `사용 설정됨`

### Cloud Platform
- 전체 Google Cloud Platform에 대한 일반 접근 범위입니다.
- 권장 설정: `없음` (일부 서비스에 제한된 접근이 필요할 때 개별 설정)

### Cloud SQL
- Cloud SQL 인스턴스에 접근하는 범위입니다.
- 권장 설정: `없음` 또는 `사용 설정됨` (Cloud SQL 사용 시)

### Compute Engine
- Compute Engine 관리 및 액세스를 위한 범위입니다.
- 권장 설정: `없음` (해당 인스턴스에서 다른 인스턴스를 제어할 필요가 있을 경우 `사용 설정됨`)

### Stackdriver 추적 / Stackdriver Logging API / Stackdriver Monitoring API
- Cloud Logging 및 Monitoring에 접근하는 범위입니다.
- 권장 설정: `쓰기 전용` (기본 로깅 및 모니터링 기능 활성화)

---

## 권장 액세스 범위 설정 예시

- **Google Cloud Storage만 접근이 필요한 경우**: `저장소 - 읽기 전용` 또는 `저장소 - 읽기/쓰기`
- **Cloud Logging 및 Monitoring 활성화**: `Stackdriver Logging API - 쓰기 전용`, `Stackdriver Monitoring API - 쓰기 전용`
- **BigQuery 및 Cloud SQL 접근 필요 시**: `BigQuery - 사용 설정됨`, `Cloud SQL - 사용 설정됨`

**참고**: 액세스 범위는 최소한으로 설정하는 것이 보안상 안전합니다. 필요 없는 API는 **없음**으로 설정하여 불필요한 접근 권한을 차단할 수 있습니다.