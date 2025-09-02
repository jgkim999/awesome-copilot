---
description: '.NET Framework 프로젝트 작업 가이드. 프로젝트 구조, C# 언어 버전, NuGet 관리, 모범 사례를 포함합니다.'
applyTo: '**/*.csproj, **/*.cs'
---

# .NET Framework 개발

## 빌드 및 컴파일 요구사항
- `dotnet build` 대신 항상 `msbuild /t:rebuild`를 사용하여 솔루션이나 프로젝트를 빌드하세요

## 프로젝트 파일 관리

### 비 SDK 스타일 프로젝트 구조
.NET Framework 프로젝트는 현대적인 SDK 스타일 프로젝트와 크게 다른 레거시 프로젝트 형식을 사용합니다:

- **명시적 파일 포함**: 모든 새 소스 파일은 `<Compile>` 요소를 사용하여 프로젝트 파일(`.csproj`)에 **반드시** 명시적으로 추가되어야 합니다
  - .NET Framework 프로젝트는 SDK 스타일 프로젝트처럼 디렉토리의 파일을 자동으로 포함하지 않습니다
  - 예시: `<Compile Include="Path\To\NewFile.cs" />`

- **암시적 임포트 없음**: SDK 스타일 프로젝트와 달리 .NET Framework 프로젝트는 일반적인 네임스페이스나 어셈블리를 자동으로 임포트하지 않습니다

- **빌드 구성**: Debug/Release 구성을 위한 명시적 `<PropertyGroup>` 섹션 포함

- **출력 경로**: 명시적 `<OutputPath>` 및 `<IntermediateOutputPath>` 정의

- **대상 프레임워크**: `<TargetFramework>` 대신 `<TargetFrameworkVersion>` 사용
  - 예시: `<TargetFrameworkVersion>v4.7.2</TargetFrameworkVersion>`

## NuGet 패키지 관리
- .NET Framework 프로젝트에서 NuGet 패키지를 설치하고 업데이트하는 것은 여러 파일에 대한 조정된 변경이 필요한 복잡한 작업입니다. 따라서 **이 프로젝트에서 NuGet 패키지를 설치하거나 업데이트하려고 시도하지 마세요**.
- 대신 NuGet 참조 변경이 필요한 경우, 사용자에게 Visual Studio NuGet Package Manager나 Visual Studio 패키지 관리자 콘솔을 사용하여 NuGet 패키지를 설치하거나 업데이트하도록 요청하세요.
- NuGet 패키지를 권장할 때는 .NET Framework나 .NET Standard 2.0과 호환되는지 확인하세요 (.NET Core나 .NET 5+ 전용이 아닌).

## C# 언어 버전은 7.3
- 이 프로젝트는 C# 7.3 기능만으로 제한됩니다. 다음 사용을 피하세요:

### C# 8.0+ 기능 (지원되지 않음):
  - Using 선언 (`using var stream = ...`)
  - Await using 문 (`await using var resource = ...`)
  - Switch 표현식 (`variable switch { ... }`)
  - Null 병합 할당 (`??=`)
  - 범위 및 인덱스 연산자 (`array[1..^1]`, `array[^1]`)
  - 기본 인터페이스 메서드
  - 구조체의 읽기 전용 멤버
  - 정적 로컬 함수
  - Nullable 참조 타입 (`string?`, `#nullable enable`)

### C# 9.0+ 기능 (지원되지 않음):
  - 레코드 (`public record Person(string Name)`)
  - Init 전용 속성 (`{ get; init; }`)
  - 최상위 프로그램 (Main 메서드 없는 프로그램)
  - 패턴 매칭 향상
  - 대상 타입 new 표현식 (`List<string> list = new()`)

### C# 10+ 기능 (지원되지 않음):
  - 전역 using 문
  - 파일 범위 네임스페이스
  - 레코드 구조체
  - 필수 멤버

### 대신 사용 (C# 7.3 호환):
  - 중괄호가 있는 전통적인 using 문
  - Switch 표현식 대신 switch 문
  - Null 병합 할당 대신 명시적 null 검사
  - 수동 인덱싱을 사용한 배열 슬라이싱
  - 기본 인터페이스 메서드 대신 추상 클래스나 인터페이스

## 환경 고려사항 (Windows 환경)
- 백슬래시를 사용한 Windows 스타일 경로 사용 (예: `C:\path\to\file.cs`)
- 터미널 작업을 제안할 때 Windows에 적합한 명령 사용
- 파일 시스템 작업 시 Windows별 동작 고려

## 일반적인 .NET Framework 함정 및 모범 사례

### Async/Await 패턴
- **ConfigureAwait(false)**: 교착 상태를 피하기 위해 라이브러리 코드에서 항상 `ConfigureAwait(false)` 사용:
  ```csharp
  var result = await SomeAsyncMethod().ConfigureAwait(false);
  ```
- **sync-over-async 피하기**: `.Result`나 `.Wait()` 또는 `.GetAwaiter().GetResult()` 사용하지 마세요. 이러한 sync-over-async 패턴은 교착 상태와 성능 저하를 일으킬 수 있습니다. 비동기 호출에는 항상 `await` 사용하세요.

### DateTime 처리
- **타임스탬프에 DateTimeOffset 사용**: 절대 시점에는 `DateTime`보다 `DateTimeOffset` 선호
- **DateTimeKind 지정**: `DateTime` 사용 시 항상 `DateTimeKind.Utc` 또는 `DateTimeKind.Local` 지정
- **문화권 인식 형식 지정**: 직렬화/파싱에 `CultureInfo.InvariantCulture` 사용

### 문자열 작업
- **연결에 StringBuilder**: 여러 문자열 연결에 `StringBuilder` 사용
- **StringComparison**: 문자열 작업에 항상 `StringComparison` 지정:
  ```csharp
  string.Equals(other, StringComparison.OrdinalIgnoreCase)
  ```

### 메모리 관리
- **Dispose 패턴**: 관리되지 않는 리소스에 대해 `IDisposable`을 적절히 구현
- **Using 문**: `IDisposable` 객체를 항상 using 문으로 감싸기
- **대형 객체 힙 피하기**: LOH 할당을 피하기 위해 객체를 85KB 미만으로 유지

### 구성
- **ConfigurationManager 사용**: `ConfigurationManager.AppSettings`를 통해 앱 설정에 액세스
- **연결 문자열**: `<appSettings>`가 아닌 `<connectionStrings>` 섹션에 저장
- **변환**: 환경별 설정에 web.config/app.config 변환 사용

### 예외 처리
- **특정 예외**: 일반적인 `Exception`이 아닌 특정 예외 타입 캐치
- **예외 삼키지 않기**: 항상 예외를 적절히 로그하거나 다시 던지기
- **일회용 리소스에 using 사용**: 예외가 발생해도 적절한 정리 보장

### 성능 고려사항
- **박싱 피하기**: 값 타입과 제네릭의 박싱/언박싱 인식
- **문자열 인터닝**: 자주 사용되는 문자열에 `string.Intern()` 신중하게 사용
- **지연 초기화**: 비용이 많이 드는 객체 생성에 `Lazy<T>` 사용
- **핫 패스에서 리플렉션 피하기**: 가능할 때 `MethodInfo`, `PropertyInfo` 객체 캐시
