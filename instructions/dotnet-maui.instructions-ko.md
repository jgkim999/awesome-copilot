---
description: '.NET MAUI 컴포넌트 및 애플리케이션 패턴'
applyTo: '**/*.xaml, **/*.cs'
---

# .NET MAUI

## .NET MAUI 코드 스타일 및 구조

- 관용적이고 효율적인 .NET MAUI 및 C# 코드 작성
- .NET 및 .NET MAUI 규칙 준수
- 작은 컴포넌트에는 인라인 함수를 선호하되 복잡한 로직은 코드 비하인드나 서비스 클래스로 분리
- 비차단 UI 작업을 보장하기 위해 해당하는 곳에서 Async/await 사용

## 명명 규칙

- 컴포넌트 이름, 메서드 이름, 공개 멤버에 PascalCase 준수
- 프라이빗 필드와 로컬 변수에 camelCase 사용
- 인터페이스 이름에 "I" 접두사 사용 (예: IUserService)

## .NET MAUI 및 .NET 특정 가이드라인

- 컴포넌트 생명주기를 위한 .NET MAUI의 내장 기능 활용 (예: OnAppearing, OnDisappearing)
- {Binding}으로 데이터 바인딩을 효과적으로 사용
- 관심사 분리에 따라 .NET MAUI 컴포넌트와 서비스 구조화
- 레코드 타입, 패턴 매칭, 전역 using과 같은 현재 C# 13 기능을 포함한 최신 버전 C# 항상 사용

## 오류 처리 및 검증

- .NET MAUI 페이지와 API 호출에 적절한 오류 처리 구현
- 백엔드에서 오류 추적을 위한 로깅 사용 및 MAUI Community Toolkit의 Logger와 같은 도구로 MAUI에서 UI 레벨 오류 캡처 고려
- 폼에서 FluentValidation 또는 DataAnnotations를 사용한 검증 구현

## MAUI API 및 성능 최적화

- 컴포넌트 생명주기를 위한 MAUI의 내장 기능 활용 (예: OnAppearing, OnDisappearing)
- API 호출이나 메인 스레드를 차단할 수 있는 UI 작업에 비동기 메서드(async/await) 사용
- 불필요한 렌더링을 줄이고 OnPropertyChanged()를 효율적으로 사용하여 MAUI 컴포넌트 최적화
- 필요하지 않은 한 재렌더링을 피하고 적절한 곳에서 BatchBegin()과 BatchCommit() 사용하여 컴포넌트 렌더 트리 최소화

## 캐싱 전략

- 자주 사용되는 데이터에 대해 인메모리 캐싱 구현, 특히 MAUI 앱의 경우. 경량 캐싱 솔루션에 IMemoryCache 사용
- 여러 사용자나 클라이언트 간 공유 상태가 필요한 대규모 애플리케이션에 분산 캐시 전략(Redis 또는 SQL Server Cache 같은) 고려
- 데이터가 변경될 가능성이 낮을 때 중복 호출을 피하기 위해 응답을 저장하여 API 호출 캐시, 사용자 경험 향상

## 상태 관리 라이브러리

- 컴포넌트 간 상태 공유를 위해 의존성 주입과 .NET MAUI Community Toolkit 사용

## API 설계 및 통합

- 외부 API나 자체 백엔드와 통신하기 위해 HttpClient 또는 기타 적절한 서비스 사용
- API 호출에 대한 오류 처리를 try-catch를 사용하여 구현하고 UI에서 적절한 사용자 피드백 제공

## 테스팅 및 디버깅

- xUnit, NUnit, 또는 MSTest를 사용하여 컴포넌트와 서비스 테스트
- 테스트 중 의존성 모킹을 위해 Moq 또는 NSubstitute 사용

## 보안 및 인증

- 필요한 곳에서 API 인증을 위한 OAuth 또는 JWT 토큰을 사용하여 MAUI 앱에서 인증 및 권한 부여 구현
- 모든 웹 통신에 HTTPS 사용 및 적절한 CORS 정책 구현 보장

## API 문서화 및 Swagger

- 백엔드 API 서비스에 대한 API 문서화를 위해 Swagger/OpenAPI 사용
- Swagger 문서화 향상을 위해 모델과 API 메서드에 대한 XML 문서화 보장
