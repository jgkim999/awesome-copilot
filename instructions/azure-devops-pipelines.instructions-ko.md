---
description: 'Azure DevOps Pipeline YAML 파일 모범 사례'
applyTo: '**/azure-pipelines.yml, **/azure-pipelines*.yml, **/*.pipeline.yml'
---

# Azure DevOps Pipeline YAML 모범 사례

## 일반 가이드라인

- 적절한 들여쓰기(2칸)로 YAML 구문을 일관되게 사용
- 파이프라인, 스테이지, 작업, 단계에 대해 항상 의미 있는 이름과 표시 이름 포함
- 적절한 오류 처리와 조건부 실행 구현
- 파이프라인을 재사용 가능하고 유지보수 가능하게 만들기 위해 변수와 매개변수 사용
- 서비스 연결과 권한에 대해 최소 권한 원칙 준수
- 문제 해결을 위한 포괄적인 로깅과 진단 포함

## 파이프라인 구조

- 더 나은 시각화와 제어를 위해 스테이지를 사용하여 복잡한 파이프라인 구성
- 관련 단계를 그룹화하고 가능할 때 병렬 실행을 활성화하기 위해 작업 사용
- 스테이지와 작업 간의 적절한 의존성 구현
- 재사용 가능한 파이프라인 구성 요소를 위해 템플릿 사용
- 파이프라인 파일을 집중적이고 모듈화하여 유지 - 큰 파이프라인을 여러 파일로 분할

## 빌드 모범 사례

- 일관성을 위해 특정 에이전트 풀 버전과 VM 이미지 사용
- 빌드 성능 향상을 위해 의존성(npm, NuGet, Maven 등) 캐시
- 의미 있는 이름과 보존 정책으로 적절한 아티팩트 관리 구현
- 버전 번호와 빌드 메타데이터에 빌드 변수 사용
- 코드 품질 게이트(린팅, 테스팅, 보안 스캔) 포함
- 빌드가 재현 가능하고 환경 독립적인지 확인

## 테스팅 통합

- 빌드 프로세스의 일부로 단위 테스트 실행
- 표준 형식(JUnit, VSTest 등)으로 테스트 결과 게시
- 코드 커버리지 보고와 품질 게이트 포함
- 적절한 스테이지에서 통합 및 엔드투엔드 테스트 구현
- 가능할 때 테스트 영향 분석을 사용하여 테스트 실행 최적화
- 빠른 피드백을 위해 테스트 실패 시 빠른 실패

## 보안 고려사항

- 민감한 구성과 비밀에 Azure Key Vault 사용
- 변수 그룹으로 적절한 비밀 관리 구현
- 최소 필요 권한으로 서비스 연결 사용
- 보안 스캔(의존성 취약점, 정적 분석) 활성화
- 프로덕션 배포에 승인 게이트 구현
- 가능할 때 서비스 주체 대신 관리 ID 사용

## 배포 전략

- 적절한 환경 승격 구현 (개발 → 스테이징 → 프로덕션)
- 적절한 환경 타겟팅으로 배포 작업 사용
- 적절할 때 블루-그린 또는 카나리 배포 전략 구현
- 롤백 메커니즘과 상태 검사 포함
- 일관된 배포를 위해 코드형 인프라(ARM, Bicep, Terraform) 사용
- 환경별 적절한 구성 관리 구현

## 변수 및 매개변수 관리

- 파이프라인 간 공유 구성을 위해 변수 그룹 사용
- 유연한 파이프라인 실행을 위해 런타임 매개변수 구현
- 브랜치나 환경에 따른 조건부 변수 사용
- 민감한 변수를 보안하고 비밀로 표시
- 변수 목적과 예상 값 문서화
- 복잡한 변수 로직을 위해 변수 템플릿 사용

## 성능 최적화

- 적절할 때 병렬 작업과 매트릭스 전략 사용
- 의존성과 빌드 출력에 대한 적절한 캐싱 전략 구현
- 전체 히스토리가 필요하지 않을 때 Git 작업에 얕은 클론 사용
- 멀티 스테이지 빌드와 레이어 캐싱으로 Docker 이미지 빌드 최적화
- 파이프라인 성능을 모니터링하고 병목 지점 최적화
- 파이프라인 리소스 트리거를 효율적으로 사용

## 모니터링 및 관찰가능성

- 파이프라인 전체에 포괄적인 로깅 포함
- 배포 추적을 위해 Azure Monitor와 Application Insights 사용
- 실패와 성공에 대한 적절한 알림 전략 구현
- 배포 상태 검사와 자동 롤백 트리거 포함
- 개선 기회를 식별하기 위해 파이프라인 분석 사용
- 파이프라인 동작과 문제 해결 단계 문서화

## 템플릿 및 재사용성

- 일반적인 패턴을 위한 파이프라인 템플릿 생성
- 완전한 파이프라인 상속을 위해 확장 템플릿 사용
- 재사용 가능한 작업 시퀀스를 위해 단계 템플릿 구현
- 복잡한 변수 로직을 위해 변수 템플릿 사용
- 안정성을 위해 템플릿을 적절히 버전 관리
- 템플릿 매개변수와 사용 예제 문서화

## 브랜치 및 트리거 전략

- 다양한 브랜치 타입에 적절한 트리거 구현
- 관련 파일이 변경될 때만 빌드를 트리거하기 위해 경로 필터 사용
- 메인/마스터 브랜치에 적절한 CI/CD 트리거 구성
- 코드 검증을 위해 풀 리퀘스트 트리거 사용
- 유지보수 작업을 위해 예약된 트리거 구현
- 다중 저장소 시나리오를 위해 리소스 트리거 고려

## 예제 구조

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
      - main
      - develop
  paths:
    exclude:
      - docs/*
      - README.md

variables:
  - group: shared-variables
  - name: buildConfiguration
    value: 'Release'

stages:
  - stage: Build
    displayName: '빌드 및 테스트'
    jobs:
      - job: Build
        displayName: '애플리케이션 빌드'
        pool:
          vmImage: 'ubuntu-latest'
        steps:
          - task: UseDotNet@2
            displayName: '.NET SDK 사용'
            inputs:
              version: '8.x'
          
          - task: DotNetCoreCLI@2
            displayName: '의존성 복원'
            inputs:
              command: 'restore'
              projects: '**/*.csproj'
          
          - task: DotNetCoreCLI@2
            displayName: '애플리케이션 빌드'
            inputs:
              command: 'build'
              projects: '**/*.csproj'
              arguments: '--configuration $(buildConfiguration) --no-restore'

  - stage: Deploy
    displayName: '스테이징에 배포'
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployToStaging
        displayName: '스테이징 환경에 배포'
        environment: 'staging'
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  displayName: 'drop 아티팩트 다운로드'
                  artifact: drop
                - task: AzureWebApp@1
                  displayName: 'Azure Web App에 배포'
                  inputs:
                    azureSubscription: 'staging-service-connection'
                    appType: 'webApp'
                    appName: 'myapp-staging'
                    package: '$(Pipeline.Workspace)/drop/**/*.zip'
```

## 피해야 할 일반적인 안티패턴

- YAML 파일에 민감한 값을 직접 하드코딩
- 불필요한 빌드를 유발하는 지나치게 광범위한 트리거 사용
- 단일 스테이지에서 빌드와 배포 로직 혼합
- 적절한 오류 처리와 정리 구현하지 않기
- 업그레이드 계획 없이 더 이상 사용되지 않는 작업 버전 사용
- 유지보수하기 어려운 모놀리식 파이프라인 생성
- 명확성을 위한 적절한 명명 규칙 사용하지 않기
- 파이프라인 보안 모범 사례 무시
