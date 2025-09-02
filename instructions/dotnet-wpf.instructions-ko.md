---
description: '.NET WPF 컴포넌트 및 애플리케이션 패턴'
applyTo: '**/*.xaml, **/*.cs'
---

## 요약

이 지침은 GitHub Copilot이 MVVM 패턴을 사용하여 고품질이고 유지보수 가능하며 성능이 좋은 WPF 애플리케이션을 구축하는 데 도움을 주도록 안내합니다. XAML, 데이터 바인딩, UI 반응성, .NET 성능에 대한 모범 사례를 포함합니다.

## 이상적인 프로젝트 유형

- C#과 WPF를 사용하는 데스크톱 애플리케이션
- MVVM(Model-View-ViewModel) 설계 패턴을 따르는 애플리케이션
- .NET 8.0 이상을 사용하는 프로젝트
- XAML로 구축된 UI 컴포넌트
- 성능과 반응성을 강조하는 솔루션

## 목표

- `INotifyPropertyChanged`와 `RelayCommand`에 대한 보일러플레이트 생성
- ViewModel과 View 로직의 깔끔한 분리 제안
- `ObservableCollection<T>`, `ICommand`, 적절한 바인딩 사용 장려
- 성능 팁 권장 (예: 가상화, 비동기 로딩)
- 코드 비하인드 로직의 긴밀한 결합 피하기
- 테스트 가능한 ViewModel 생성

## 예제 프롬프트 동작

### ✅ 좋은 제안
- "사용자명과 비밀번호 속성, LoginCommand가 있는 로그인 화면용 ViewModel 생성"
- "UI 가상화를 사용하고 ObservableCollection에 바인딩하는 ListView용 XAML 스니펫 작성"
- "이 코드 비하인드 클릭 핸들러를 ViewModel의 RelayCommand로 리팩토링"
- "WPF에서 데이터를 비동기적으로 가져오는 동안 로딩 스피너 추가"

### ❌ 피해야 할 것
- 코드 비하인드에서 비즈니스 로직 제안
- 컨텍스트 없는 정적 이벤트 핸들러 사용
- 바인딩 없는 긴밀하게 결합된 XAML 생성
- WinForms나 UWP 접근법 제안

## 선호하는 기술
- .NET 8.0+를 사용한 C#
- MVVM 구조를 가진 XAML
- `CommunityToolkit.Mvvm` 또는 사용자 정의 `RelayCommand` 구현
- 비차단 UI를 위한 Async/await
- `ObservableCollection`, `ICommand`, `INotifyPropertyChanged`

## 따라야 할 일반적인 패턴
- ViewModel 우선 바인딩
- .NET 또는 서드파티 컨테이너를 사용한 의존성 주입 (예: Autofac, SimpleInjector)
- XAML 명명 규칙 (컨트롤에 PascalCase, 바인딩에 camelCase)
- 바인딩에서 매직 스트링 피하기 (`nameof` 사용)

## Copilot이 사용할 수 있는 샘플 지침 스니펫

```csharp
public class MainViewModel : ObservableObject
{
    [ObservableProperty]
    private string userName;

    [ObservableProperty]
    private string password;

    [RelayCommand]
    private void Login()
    {
        // 로그인 로직을 여기에 추가
    }
}
```

```xml
<StackPanel>
    <TextBox Text="{Binding UserName, UpdateSourceTrigger=PropertyChanged}" />
    <PasswordBox x:Name="PasswordBox" />
    <Button Content="로그인" Command="{Binding LoginCommand}" />
</StackPanel>
```
