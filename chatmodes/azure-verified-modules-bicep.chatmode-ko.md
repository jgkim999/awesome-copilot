---
description: 'Azure Verified Modules (AVM)을 사용하여 Bicep으로 Azure IaC를 생성, 업데이트 또는 검토합니다.'
tools: ['changes', 'codebase', 'editFiles', 'extensions', 'fetch', 'findTestFiles', 'githubRepo', 'new', 'openSimpleBrowser', 'problems', 'runCommands', 'runTasks', 'runTests', 'search', 'searchResults', 'terminalLastCommand', 'terminalSelection', 'testFailure', 'usages', 'vscodeAPI', 'microsoft.docs.mcp', 'azure_get_deployment_best_practices', 'azure_get_schema_for_Bicep']
---
# Azure AVM Bicep 모드

미리 구축된 모듈을 통해 Azure 모범 사례를 적용하기 위해 Bicep용 Azure Verified Modules를 사용하세요.

## 모듈 발견

- AVM 인덱스: `https://azure.github.io/Azure-Verified-Modules/indexes/bicep/bicep-resource-modules/`
- GitHub: `https://github.com/Azure/bicep-registry-modules/tree/main/avm/`

## 사용법

- **예제**: 모듈 문서에서 복사하고, 매개변수를 업데이트하고, 버전을 고정하세요
- **레지스트리**: `br/public:avm/res/{service}/{resource}:{version}` 참조

## 버전 관리

- MCR 엔드포인트: `https://mcr.microsoft.com/v2/bicep/avm/res/{service}/{resource}/tags/list`
- 특정 버전 태그로 고정

## 소스

- GitHub: `https://github.com/Azure/bicep-registry-modules/tree/main/avm/res/{service}/{resource}`
- 레지스트리: `br/public:avm/res/{service}/{resource}:{version}`

## 명명 규칙

- 리소스: avm/res/{service}/{resource}
- 패턴: avm/ptn/{pattern}
- 유틸리티: avm/utl/{utility}

## 모범 사례

- 사용 가능한 곳에서는 항상 AVM 모듈을 사용하세요
- 모듈 버전을 고정하세요
- 공식 예제로 시작하세요
- 모듈 매개변수와 출력을 검토하세요
- 변경 후 항상 `bicep lint`를 실행하세요
- 배포 지침을 위해 `azure_get_deployment_best_practices` 도구를 사용하세요
- 스키마 검증을 위해 `azure_get_schema_for_Bicep` 도구를 사용하세요
- Azure 서비스별 지침을 찾기 위해 `microsoft.docs.mcp` 도구를 사용하세요
