---
description: 'Azure Verified Modules (AVM) 및 Terraform'
applyTo: '**/*.terraform, **/*.tf, **/*.tfvars, **/*.tfstate, **/*.tflint.hcl, **/*.tf.json, **/*.tfvars.json'
---

# Azure Verified Modules (AVM) Terraform

## 개요

Azure Verified Modules (AVM)는 Azure 모범 사례를 따르는 사전 구축되고 테스트되며 검증된 Terraform 및 Bicep 모듈입니다. 이러한 모듈을 사용하여 신뢰할 수 있는 Azure Infrastructure as Code (IaC)를 생성, 업데이트 또는 검토하세요.

## GitHub Copilot 에이전트를 위한 사용자 정의 지침

**중요**: GitHub Copilot Agent 또는 GitHub Copilot Coding Agent가 이 저장소에서 작업할 때, PR 검사를 준수하기 위해 다음 로컬 단위 테스트를 반드시 실행해야 합니다. 이러한 테스트를 실행하지 않으면 PR 검증 실패가 발생합니다:

```bash
./avm pre-commit
./avm tflint
./avm pr-check
```

이러한 명령은 Azure Verified Modules 표준을 준수하고 CI/CD 파이프라인 실패를 방지하기 위해 풀 리퀘스트를 생성하거나 업데이트하기 전에 실행되어야 합니다.
AVM 프로세스에 대한 자세한 내용은 [Azure Verified Modules 기여 문서](https://azure.github.io/Azure-Verified-Modules/contributing/terraform/testing/)에서 확인할 수 있습니다.

**이러한 테스트를 실행하지 않으면 PR 검증 실패가 발생하고 성공적인 병합이 방지됩니다.**

## 모듈 검색

### Terraform Registry

- "avm" + 리소스 이름으로 검색
- 공식 AVM 모듈을 찾기 위해 "Partner" 태그로 필터링
- 예제: "avm storage account" 검색 → Partner로 필터링

### 공식 AVM 인덱스

- **Terraform 리소스**: `https://azure.github.io/Azure-Verified-Modules/indexes/terraform/tf-resource-modules/`
- **Terraform 패턴**: `https://azure.github.io/Azure-Verified-Modules/indexes/terraform/tf-pattern-modules/`
- **Bicep 리소스**: `https://azure.github.io/Azure-Verified-Modules/indexes/bicep/bicep-resource-modules/`
- **Bicep 패턴**: `https://azure.github.io/Azure-Verified-Modules/indexes/bicep/bicep-pattern-modules/`

## Terraform 모듈 사용법

### 예제에서

1. 모듈 문서에서 예제 코드 복사
2. `source = "../../"`를 `source = "Azure/avm-res-{service}-{resource}/azurerm"`로 교체
3. `version = "~> 1.0"` 추가 (사용 가능한 최신 버전 사용)
4. `enable_telemetry = true` 설정

### 처음부터

1. 모듈 문서에서 Provision Instructions 복사
2. 필수 및 선택적 입력 구성
3. 모듈 버전 고정
4. 원격 측정 활성화

### 사용 예제

```hcl
module "storage_account" {
  source  = "Azure/avm-res-storage-storageaccount/azurerm"
  version = "~> 0.1"

  enable_telemetry    = true
  location            = "East US"
  name                = "mystorageaccount"
  resource_group_name = "my-rg"

  # 추가 구성...
}
```

## 명명 규칙

### 모듈 유형

- **리소스 모듈**: `Azure/avm-res-{service}-{resource}/azurerm`
  - 예제: `Azure/avm-res-storage-storageaccount/azurerm`
- **패턴 모듈**: `Azure/avm-ptn-{pattern}/azurerm`
  - 예제: `Azure/avm-ptn-aks-enterprise/azurerm`
- **유틸리티 모듈**: `Azure/avm-utl-{utility}/azurerm`
  - 예제: `Azure/avm-utl-regions/azurerm`

### 서비스 명명

- 서비스와 리소스에 kebab-case 사용
- Azure 서비스 이름 준수 (예: `storage-storageaccount`, `network-virtualnetwork`)

## 버전 관리

### 사용 가능한 버전 확인

- 엔드포인트: `https://registry.terraform.io/v1/modules/Azure/{module}/azurerm/versions`
- 예제: `https://registry.terraform.io/v1/modules/Azure/avm-res-storage-storageaccount/azurerm/versions`

### 버전 고정 모범 사례

- 비관적 버전 제약 사용: `version = "~> 1.0"`
- 프로덕션용 특정 버전 고정: `version = "1.2.3"`
- 업그레이드 전 항상 변경 로그 검토

## 모듈 소스

### Terraform Registry

- **URL 패턴**: `https://registry.terraform.io/modules/Azure/{module}/azurerm/latest`
- **예제**: `https://registry.terraform.io/modules/Azure/avm-res-storage-storageaccount/azurerm/latest`

### GitHub 저장소

- **URL 패턴**: `https://github.com/Azure/terraform-azurerm-avm-{type}-{service}-{resource}`
- **예제**:
  - 리소스: `https://github.com/Azure/terraform-azurerm-avm-res-storage-storageaccount`
  - 패턴: `https://github.com/Azure/terraform-azurerm-avm-ptn-aks-enterprise`

## 개발 모범 사례

### 모듈 사용법

- ✅ **항상** 모듈과 프로바이더 버전 고정
- ✅ **시작**은 모듈 문서의 공식 예제로
- ✅ **구현 전** 모든 입력과 출력 검토
- ✅ **원격 측정 활성화**: `enable_telemetry = true`
- ✅ **일반적인 패턴에 AVM 유틸리티 모듈 사용**
- ✅ **AzureRM 프로바이더 요구사항과 제약 준수**

### 코드 품질

- ✅ **변경 후 항상** `terraform fmt` 실행
- ✅ **변경 후 항상** `terraform validate` 실행
- ✅ **의미 있는 변수 이름과 설명 사용**
- ✅ **적절한 태그와 메타데이터 추가**
- ✅ **복잡한 구성 문서화**

### 검증 요구사항

풀 리퀘스트를 생성하거나 업데이트하기 전에:

```bash
# 코드 포맷
terraform fmt -recursive

# 구문 검증
terraform validate

# AVM별 검증 (필수)
./avm pre-commit
./avm tflint
./avm pr-check
```

## 도구 통합

### 사용 가능한 도구 활용

- **배포 가이드**: `azure_get_deployment_best_practices` 도구 사용
- **서비스 문서**: Azure 서비스별 가이드를 위해 `microsoft.docs.mcp` 도구 사용
- **스키마 정보**: Bicep 리소스를 위해 `azure_get_schema_for_Bicep` 사용

### GitHub Copilot 통합

AVM 저장소 작업 시:

1. 새 리소스를 만들기 전에 항상 기존 모듈 확인
2. 공식 예제를 시작점으로 사용
3. 커밋 전에 모든 검증 테스트 실행
4. 예제에서 사용자 정의나 편차 문서화

## 일반적인 패턴

### 리소스 그룹 모듈

```hcl
module "resource_group" {
  source  = "Azure/avm-res-resources-resourcegroup/azurerm"
  version = "~> 0.1"

  enable_telemetry = true
  location         = var.location
  name            = var.resource_group_name
}
```

### 가상 네트워크 모듈

```hcl
module "virtual_network" {
  source  = "Azure/avm-res-network-virtualnetwork/azurerm"
  version = "~> 0.1"

  enable_telemetry    = true
  location            = module.resource_group.location
  name                = var.vnet_name
  resource_group_name = module.resource_group.name
  address_space       = ["10.0.0.0/16"]
}
```

## 문제 해결

### 일반적인 문제

1. **버전 충돌**: 모듈과 프로바이더 버전 간 호환성 항상 확인
2. **누락된 의존성**: 모든 필수 리소스가 먼저 생성되었는지 확인
3. **검증 실패**: 커밋 전에 AVM 검증 도구 실행
4. **문서**: 항상 최신 모듈 문서 참조

### 지원 리소스

- **AVM 문서**: `https://azure.github.io/Azure-Verified-Modules/`
- **GitHub 이슈**: 특정 모듈의 GitHub 저장소에서 문제 보고
- **커뮤니티**: Azure Terraform Provider GitHub 토론

## 규정 준수 체크리스트

AVM 관련 코드를 제출하기 전에:

- [ ] 모듈 버전이 고정됨
- [ ] 원격 측정이 활성화됨
- [ ] 코드가 포맷됨 (`terraform fmt`)
- [ ] 코드가 검증됨 (`terraform validate`)
- [ ] AVM pre-commit 검사 통과 (`./avm pre-commit`)
- [ ] TFLint 검사 통과 (`./avm tflint`)
- [ ] AVM PR 검사 통과 (`./avm pr-check`)
- [ ] 문서가 업데이트됨
- [ ] 예제가 테스트되고 작동함
