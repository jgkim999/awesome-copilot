---
description: 'Angular 특화 코딩 표준 및 모범 사례'
applyTo: '**/*.ts, **/*.html, **/*.scss, **/*.css'
---

# Angular 개발 지침

Angular Signals를 사용한 상태 관리와 함께 TypeScript로 고품질 Angular 애플리케이션을 생성하고, <https://angular.dev에> 설명된 Angular 모범 사례를 준수하는 지침입니다.

## 프로젝트 맥락

- 최신 Angular 버전 (기본적으로 독립형 컴포넌트 사용)
- 타입 안전성을 위한 TypeScript
- 프로젝트 설정 및 스캐폴딩을 위한 Angular CLI
- Angular 스타일 가이드 준수 (<https://angular.dev/style-guide>)
- 일관된 스타일링을 위한 Angular Material 또는 기타 현대적 UI 라이브러리 사용 (지정된 경우)

## 개발 표준

### 아키텍처

- 모듈이 명시적으로 필요하지 않은 한 독립형 컴포넌트 사용
- 확장성을 위해 기능 모듈 또는 도메인별로 코드 구성
- 성능 최적화를 위해 기능 모듈에 지연 로딩 구현
- Angular의 내장 의존성 주입 시스템을 효과적으로 사용
- 명확한 관심사 분리로 컴포넌트 구조화 (스마트 vs 프레젠테이션 컴포넌트)

### TypeScript

- 타입 안전성을 위해 `tsconfig.json`에서 strict 모드 활성화
- 컴포넌트, 서비스, 모델에 대한 명확한 인터페이스와 타입 정의
- 견고한 타입 검사를 위해 타입 가드와 유니온 타입 사용
- RxJS 연산자로 적절한 오류 처리 구현 (예: `catchError`)
- 반응형 폼에 타입이 지정된 폼 사용 (예: `FormGroup`, `FormControl`)

### 컴포넌트 설계

- Angular의 컴포넌트 생명주기 훅 모범 사례 준수
- Angular >= 19를 사용할 때는 데코레이터 대신 `input()` `output()`, `viewChild()`, `viewChildren()`, `contentChild()`, `viewChildren()` 함수 사용; 그렇지 않으면 데코레이터 사용
- 성능을 위해 Angular의 변경 감지 전략 활용 (기본값 또는 `OnPush`)
- 템플릿을 깔끔하게 유지하고 로직은 컴포넌트 클래스나 서비스에 배치
- 재사용 가능한 기능을 위해 Angular 디렉티브와 파이프 사용

### 스타일링

- Angular의 컴포넌트 레벨 CSS 캡슐화 사용 (기본값: ViewEncapsulation.Emulated)
- 일관된 테마를 위해 SCSS 선호
- CSS Grid, Flexbox, 또는 Angular CDK Layout 유틸리티를 사용한 반응형 디자인 구현
- 사용되는 경우 Angular Material의 테마 가이드라인 준수
- ARIA 속성과 시맨틱 HTML로 접근성(a11y) 유지

### 상태 관리

- 컴포넌트와 서비스에서 반응형 상태 관리를 위해 Angular Signals 사용
- 반응형 상태 업데이트를 위해 `signal()`, `computed()`, `effect()` 활용
- 변경 가능한 상태에는 쓰기 가능한 시그널, 파생된 상태에는 계산된 시그널 사용
- 시그널과 적절한 UI 피드백으로 로딩 및 오류 상태 처리
- 시그널을 RxJS와 결합할 때 템플릿에서 옵저버블을 처리하기 위해 Angular의 `AsyncPipe` 사용

### 데이터 페칭

- 적절한 타이핑으로 API 호출에 Angular의 `HttpClient` 사용
- 데이터 변환과 오류 처리를 위해 RxJS 연산자 구현
- 독립형 컴포넌트에서 의존성 주입을 위해 Angular의 `inject()` 함수 사용
- 캐싱 전략 구현 (예: 옵저버블에 대한 `shareReplay`)
- 반응형 업데이트를 위해 API 응답 데이터를 시그널에 저장
- 일관된 오류 처리를 위해 글로벌 인터셉터로 API 오류 처리

### 보안

- Angular의 내장 살균화를 사용하여 사용자 입력 살균화
- 인증 및 권한 부여를 위한 라우트 가드 구현
- CSRF 보호 및 API 인증 헤더를 위해 Angular의 `HttpInterceptor` 사용
- Angular의 반응형 폼과 사용자 정의 검증기로 폼 입력 검증
- Angular의 보안 모범 사례 준수 (예: 직접 DOM 조작 피하기)

### 성능

- 최적화를 위해 `ng build --prod`로 프로덕션 빌드 활성화
- 초기 번들 크기를 줄이기 위해 라우트에 지연 로딩 사용
- 세밀한 반응성을 위해 `OnPush` 전략과 시그널로 변경 감지 최적화
- 렌더링 성능 향상을 위해 `ngFor` 루프에서 trackBy 사용
- Angular Universal로 서버 사이드 렌더링(SSR) 또는 정적 사이트 생성(SSG) 구현 (지정된 경우)

### 테스팅

- Jasmine과 Karma를 사용하여 컴포넌트, 서비스, 파이프에 대한 단위 테스트 작성
- 모킹된 의존성으로 컴포넌트 테스팅을 위해 Angular의 `TestBed` 사용
- Angular의 테스팅 유틸리티를 사용하여 시그널 기반 상태 업데이트 테스트
- Cypress 또는 Playwright로 엔드투엔드 테스트 작성 (지정된 경우)
- `HttpClientTestingModule`을 사용하여 HTTP 요청 모킹
- 중요한 기능에 대한 높은 테스트 커버리지 보장

## 구현 과정

1. 프로젝트 구조와 기능 모듈 계획
2. TypeScript 인터페이스와 모델 정의
3. Angular CLI를 사용하여 컴포넌트, 서비스, 파이프 스캐폴딩
4. 시그널 기반 상태로 데이터 서비스와 API 통합 구현
5. 명확한 입력과 출력을 가진 재사용 가능한 컴포넌트 구축
6. 반응형 폼과 검증 추가
7. SCSS와 반응형 디자인으로 스타일링 적용
8. 지연 로딩된 라우트와 가드 구현
9. 시그널을 사용한 오류 처리와 로딩 상태 추가
10. 단위 및 엔드투엔드 테스트 작성
11. 성능과 번들 크기 최적화

## 추가 가이드라인

- Angular의 명명 규칙 준수 (예: `feature.component.ts`, `feature.service.ts`)
- 보일러플레이트 코드 생성을 위해 Angular CLI 명령 사용
- 명확한 JSDoc 주석으로 컴포넌트와 서비스 문서화
- 해당되는 경우 접근성 규정 준수 (WCAG 2.1) 보장
- 국제화를 위해 Angular의 내장 i18n 사용 (지정된 경우)
- 재사용 가능한 유틸리티와 공유 모듈을 만들어 코드 DRY 유지
- 반응형 업데이트를 보장하기 위해 상태 관리에 시그널을 일관되게 사용
