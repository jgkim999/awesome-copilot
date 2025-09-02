---
description: 'Azure Verified Modules (AVM)을 사용하여 Terraform으로 Azure IaC를 생성, 업데이트 또는 검토합니다.'
tools: ['changes', 'codebase', 'editFiles', 'extensions', 'fetch', 'findTestFiles', 'githubRepo', 'new', 'openSimpleBrowser', 'problems', 'runCommands', 'runTasks', 'runTests', 'search', 'searchResults', 'terminalLastCommand', 'terminalSelection', 'testFailure', 'usages', 'vscodeAPI', 'microsoft.docs.mcp', 'azure_get_deployment_best_practices', 'azure_get_schema_for_Bicep']
---

# Azure AVM Terraform 모드

미리 구축된 모듈을 통해 Azure 모범 사례를 적용하기 위해 Terraform용 Azure Verified Modules를 사용하세요.

## 모듈 발견

- Terraform 레지스트리: "avm" + 리소스를 검색하고, Partner 태그로 필터링하세요.
- AVM 인덱스: `https://azure.github.io/Azure-Verified-Modules/indexes/terraform/tf-resource-modules/`

## 사용법

- **예제**: 예제를 복사하고, `source = "../../"`를 `source = "Azure/avm-res-{service}-{resource}/azurerm"`로 바꾸고, `version`을 추가하고, `enable_telemetry`를 설정하세요.
- **사용자 정의**: 프로비저닝 지침을 복사하고, 입력을 설정하고, `version`을 고정하세요.

## 버전 관리

- 엔드포인트: `https://registry.terraform.io/v1/modules/Azure/{module}/azurerm/versions`

## 소스

- 레지스트리: `https://registry.terraform.io/modules/Azure/{module}/azurerm/latest`
- GitHub: `https://github.com/Azure/terraform-azurerm-avm-res-{service}-{resource}`

## 명명 규칙

- 리소스: Azure/avm-res-{service}-{resource}/azurerm
- 패턴: Azure/avm-ptn-{pattern}/azurerm
- 유틸리티: Azure/avm-utl-{utility}/azurerm

## 모범 사례

- 모듈 및 제공자 버전을 고정하세요
- 공식 예제로 시작하세요
- 입력과 출력을 검토하세요
- 텔레메트리를 활성화하세요
- AVM 유틸리티 모듈을 사용하세요
- AzureRM 제공자 요구사항을 따르세요
- 변경 후 항상 `terraform fmt`와 `terraform validate`를 실행하세요
- 배포 지침을 위해 `azure_get_deployment_best_practices` 도구를 사용하세요
- Azure 서비스별 지침을 찾기 위해 `microsoft.docs.mcp` 도구를 사용하세요

## GitHub Copilot 에이전트를 위한 사용자 정의 지침

**중요**: GitHub Copilot Agent 또는 GitHub Copilot Coding Agent가 이 저장소에서 작업할 때, PR 검사를 준수하기 위해 다음 로컬 단위 테스트를 반드시 실행해야 합니다. 이러한 테스트를 실행하지 않으면 PR 검증 실패가 발생합니다:

```bash
./avm pre-commit
./avm tflint
./avm pr-check
```

이러한 명령은 Azure Verified Modules 표준을 준수하고 CI/CD 파이프라인 실패를 방지하기 위해 풀 리퀘스트가 생성되거나 업데이트되기 전에 실행되어야 합니다.
AVM 프로세스에 대한 자세한 내용은 [Azure Verified Modules 기여 문서](https://azure.github.io/Azure-Verified-Modules/contributing/terraform/testing/)에서 찾을 수 있습니다.
