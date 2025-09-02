---
description: 'Workflow Definition Language (WDL), 통합 패턴, 엔터프라이즈 자동화 모범 사례를 포함한 Azure Logic Apps 및 Power Automate 워크플로우 개발 가이드라인'
applyTo: "**/*.json,**/*.logicapp.json,**/workflow.json,**/*-definition.json,**/*.flow.json"
---

# Azure Logic Apps 및 Power Automate 지침

## 개요

이 지침은 JSON 기반 Workflow Definition Language (WDL)를 사용하여 고품질 Azure Logic Apps 및 Microsoft Power Automate 워크플로우 정의를 작성하는 데 도움을 줍니다. Azure Logic Apps는 서비스와 프로토콜 간의 통합을 단순화하는 1,400개 이상의 커넥터를 제공하는 클라우드 기반 iPaaS(Integration Platform as a Service)입니다. 이 가이드라인을 따라 견고하고 효율적이며 유지보수 가능한 클라우드 워크플로우 자동화 솔루션을 만드세요.

## Workflow Definition Language 구조

Logic Apps 또는 Power Automate 플로우 JSON 파일을 작업할 때, 워크플로우가 다음 표준 구조를 따르는지 확인하세요:

```json
{
  "definition": {
    "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
    "actions": { },
    "contentVersion": "1.0.0.0",
    "outputs": { },
    "parameters": { },
    "staticResults": { },
    "triggers": { }
  },
  "parameters": { }
}
```

## Azure Logic Apps 및 Power Automate 개발 모범 사례

### 1. 트리거

- **시나리오에 따라 적절한 트리거 유형 사용**:
  - **Request 트리거**: 동기식 API와 같은 워크플로우용
  - **Recurrence 트리거**: 예약된 작업용
  - **이벤트 기반 트리거**: 반응형 패턴용 (Service Bus, Event Grid 등)
- **적절한 트리거 설정 구성**:
  - 합리적인 타임아웃 기간 설정
  - 대용량 데이터 소스에 페이지네이션 설정 사용
  - 적절한 인증 구현

```json
"triggers": {
  "manual": {
    "type": "Request",
    "kind": "Http",
    "inputs": {
      "schema": {
        "type": "object",
        "properties": {
          "requestParameter": {
            "type": "string"
          }
        }
      }
    }
  }
}
```

### 2. 액션

- **액션을 목적을 나타내도록 설명적으로 명명**
- **복잡한 워크플로우를 논리적 그룹화를 위해 스코프를 사용하여 구성**
- **다양한 작업에 적절한 액션 유형 사용**:
  - API 호출을 위한 HTTP 액션
  - 내장 통합을 위한 커넥터 액션
  - 변환을 위한 데이터 작업 액션

```json
"actions": {
  "Get_Customer_Data": {
    "type": "Http",
    "inputs": {
      "method": "GET",
      "uri": "https://api.example.com/customers/@{triggerBody()?['customerId']}",
      "headers": {
        "Content-Type": "application/json"
      }
    },
    "runAfter": {}
  }
}
```

### 3. 오류 처리 및 신뢰성

- **견고한 오류 처리 구현**:
  - 실패를 처리하기 위해 "runAfter" 구성 사용
  - 일시적 오류에 대한 재시도 정책 구성
  - 오류 분기를 위해 "runAfter" 조건이 있는 스코프 사용
- **중요한 작업에 대한 폴백 메커니즘 구현**
- **외부 서비스 호출에 타임아웃 추가**
- **복잡한 오류 처리 시나리오에 runAfter 조건 사용**

### 4. 표현식 및 함수

- **데이터 변환을 위해 내장 표현식 함수 사용**
- **표현식을 간결하고 읽기 쉽게 유지**
- **복잡한 표현식을 주석으로 문서화**

일반적인 표현식 패턴:

- 문자열 조작: `concat()`, `replace()`, `substring()`
- 컬렉션 작업: `filter()`, `map()`, `select()`
- 조건부 로직: `if()`, `and()`, `or()`, `equals()`
- 날짜/시간 조작: `formatDateTime()`, `addDays()`
- JSON 처리: `json()`, `array()`, `createArray()`

#### Power Automate 조건에서 표현식 사용

Power Automate는 여러 값을 확인하기 위해 조건에서 고급 표현식을 지원합니다. 복잡한 논리 조건을 작업할 때 다음 패턴을 사용하세요:

- 단일 값 비교: 기본 조건 디자이너 인터페이스 사용
- 여러 조건: 고급 모드에서 고급 표현식 사용

Power Automate 조건의 일반적인 논리 표현식 함수:

| 표현식    | 설명                                     | 예제                                                                                    |
| --------- | ---------------------------------------- | --------------------------------------------------------------------------------------- |
| `and`     | 두 인수가 모두 참이면 true 반환          | `@and(equals(item()?['Status'], 'completed'), equals(item()?['Assigned'], 'John'))`     |
| `or`      | 인수 중 하나가 참이면 true 반환          | `@or(equals(item()?['Status'], 'completed'), equals(item()?['Status'], 'unnecessary'))` |
| `equals`  | 값이 같은지 확인                         | `@equals(item()?['Status'], 'blocked')`                                                 |
| `greater` | 첫 번째 값이 두 번째 값보다 큰지 확인    | `@greater(item()?['Due'], item()?['Paid'])`                                             |
| `less`    | 첫 번째 값이 두 번째 값보다 작은지 확인  | `@less(item()?['dueDate'], addDays(utcNow(),1))`                                        |
| `empty`   | 객체, 배열 또는 문자열이 비어있는지 확인 | `@empty(item()?['Status'])`                                                             |
| `not`     | 불린 값의 반대를 반환                    | `@not(contains(item()?['Status'], 'Failed'))`                                           |

예제: 상태가 "completed" 또는 "unnecessary"인지 확인:

```
@or(equals(item()?['Status'], 'completed'), equals(item()?['Status'], 'unnecessary'))
```

예제: 상태가 "blocked"이고 특정 사람에게 할당되었는지 확인:

```
@and(equals(item()?['Status'], 'blocked'), equals(item()?['Assigned'], 'John Wonder'))
```

**참고:** Power Automate에서 표현식의 이전 단계에서 동적 값에 액세스할 때, 컬렉션의 속성에 안전하게 액세스하기 위해 `item()?['PropertyName']` 구문을 사용하세요.

### 5. 매개변수 및 변수

- **환경 간 재사용성을 위해 워크플로우를 매개변수화**
- **워크플로우 내 임시 값에 변수 사용**
- **기본값과 설명이 있는 명확한 매개변수 스키마 정의**

```json
"parameters": {
  "apiEndpoint": {
    "type": "string",
    "defaultValue": "https://api.dev.example.com",
    "metadata": {
      "description": "API 엔드포인트의 기본 URL"
    }
  }
},
"variables": {
  "requestId": "@{guid()}",
  "processedItems": []
}
```

### 6. 제어 흐름

- **분기 로직에 조건 사용**
- **독립적인 작업에 병렬 분기 구현**
- **컬렉션에 합리적인 배치 크기로 foreach 루프 사용**
- **적절한 종료 조건으로 until 루프 적용**

### 7. 보안 모범 사례

- **가능할 때 관리 ID 사용**
- **Key Vault에 비밀 저장**
- **연결에 최소 권한 액세스 구현**
- **인증으로 API 엔드포인트 보안**
- **HTTP 트리거에 IP 제한 구현**
- **매개변수와 메시지의 민감한 데이터에 데이터 암호화 적용**
- **Logic Apps 리소스 액세스 제어에 Azure RBAC 사용**
- **워크플로우와 연결의 정기적인 보안 검토 수행**

## 성능 최적화

- **불필요한 액션 최소화**
- **가능할 때 배치 작업 사용**
- **복잡성을 줄이기 위해 표현식 최적화**
- **적절한 타임아웃 값 구성**
- **대용량 데이터 세트에 페이지네이션 구현**
- **병렬화 가능한 작업에 동시성 제어 구현**

### 워크플로우 설계 모범 사례

- **최적의 디자이너 성능을 위해 워크플로우를 50개 액션 이하로 제한**
- **필요할 때 복잡한 비즈니스 로직을 여러 개의 작은 워크플로우로 분할**
- **무중단 배포가 필요한 미션 크리티컬 로직 앱에 배포 슬롯 사용**
- **트리거와 액션 정의에서 하드코딩된 속성 피하기**
- **트리거와 액션 정의에 대한 맥락을 제공하는 설명적 주석 추가**
- **더 나은 성능을 위해 공유 커넥터 대신 내장 작업 사용**
- **B2B 시나리오와 EDI 메시지 처리에 Integration Account 사용**
- **조직 전체의 표준 패턴에 워크플로우 템플릿 재사용**
- **가독성 유지를 위해 스코프와 액션의 깊은 중첩 피하기**

### 모니터링 및 관찰가능성

- **워크플로우 실행과 메트릭을 캡처하기 위해 진단 설정 구성**
- **관련 워크플로우 실행을 연관시키기 위해 추적 ID 추가**
- **적절한 세부 수준으로 포괄적인 로깅 구현**
- **워크플로우 실패와 성능 저하에 대한 알림 설정**
- **엔드투엔드 추적과 모니터링에 Application Insights 사용**

## 플랫폼 유형 및 고려사항

### Azure Logic Apps vs Power Automate

Azure Logic Apps와 Power Automate는 동일한 기본 워크플로우 엔진과 언어를 공유하지만, 다른 대상 청중과 기능을 가집니다:

- **Power Automate**:
  - 비즈니스 사용자를 위한 사용자 친화적 인터페이스
  - Power Platform 생태계의 일부
  - Microsoft 365 및 Dynamics 365와의 통합
  - UI 자동화를 위한 데스크톱 플로우 기능

- **Azure Logic Apps**:
  - 엔터프라이즈급 통합 플랫폼
  - 고급 기능을 가진 개발자 중심
  - 더 깊은 Azure 서비스 통합
  - 더 광범위한 모니터링 및 운영 기능

### Logic App 유형

#### Consumption Logic Apps

- 실행당 지불 가격 모델
- 서버리스 아키텍처
- 가변적이거나 예측할 수 없는 워크로드에 적합

#### Standard Logic Apps

- App Service Plan 기반 고정 가격
- 예측 가능한 성능
- 로컬 개발 지원
- VNet과의 통합

#### Integration Service Environment (ISE)

- 전용 배포 환경
- 더 높은 처리량과 더 긴 실행 기간
- VNet 리소스에 직접 액세스
- 격리된 런타임 환경

## 일반적인 통합 패턴

### 아키텍처 패턴

- **중재자 패턴**: Logic Apps/Power Automate를 시스템 간 오케스트레이션 레이어로 사용
- **콘텐츠 기반 라우팅**: 콘텐츠에 따라 메시지를 다른 대상으로 라우팅
- **메시지 변환**: 형식 간 메시지 변환 (JSON, XML, EDI 등)
- **분산-수집**: 작업을 병렬로 분산하고 결과 집계
- **프로토콜 브리징**: 다른 프로토콜을 가진 시스템 연결 (REST, SOAP, FTP 등)
- **클레임 체크**: 대용량 페이로드를 blob 저장소나 데이터베이스에 외부 저장
- **사가 패턴**: 실패에 대한 보상 액션으로 분산 트랜잭션 관리
- **코레오그래피 패턴**: 중앙 오케스트레이터 없이 여러 서비스 조정

## DevOps 및 Logic Apps용 CI/CD

### 소스 제어 및 버전 관리

- **Logic App 정의를 소스 제어에 저장** (Git, Azure DevOps, GitHub)
- **여러 환경에 배포를 위해 ARM 템플릿 사용**
- **릴리스 주기에 적합한 브랜치 전략 구현**
- **태그나 버전 속성을 사용하여 Logic Apps 버전 관리**

### 자동화된 배포

- **자동화된 배포를 위해 Azure DevOps 파이프라인이나 GitHub Actions 사용**
- **환경별 값에 대한 매개변수화 구현**
- **무중단 배포를 위해 배포 슬롯 사용**
- **CI/CD 파이프라인에 배포 후 검증 테스트 포함**

---

<!-- Azure Logic Apps 및 Power Automate 지침 끝 -->
