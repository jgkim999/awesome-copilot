---
description: '구조화된 XML 형식을 사용하여 관례적 커밋 메시지를 생성하기 위한 프롬프트 및 워크플로우. 사용자가 Conventional Commits 사양에 따라 표준화되고 설명적인 커밋 메시지를 작성할 수 있도록 지침, 예제, 검증을 제공합니다.'
tools: ['run_in_terminal', 'get_terminal_output']
---

### 지침

```xml
	<description>이 파일은 관례적 커밋 메시지를 생성하기 위한 프롬프트 템플릿을 포함합니다. Conventional Commits 사양에 따라 표준화되고 설명적인 커밋 메시지를 작성하는 데 도움이 되는 지침, 예제, 형식 가이드라인을 제공합니다.</description>
	<note>
```

### 워크플로우

**다음 단계를 따르세요:**

1. `git status`를 실행하여 변경된 파일을 검토합니다.
2. `git diff` 또는 `git diff --cached`를 실행하여 변경사항을 검사합니다.
3. `git add <file>`로 변경사항을 스테이지합니다.
4. 다음 XML 구조를 사용하여 커밋 메시지를 구성합니다.
5. 커밋 메시지를 생성한 후, Copilot이 자동으로 통합 터미널에서 다음 명령을 실행합니다 (확인 불필요):

```bash
git commit -m "type(scope): description"
```

6. 이 프롬프트를 실행하기만 하면 Copilot이 터미널에서 커밋을 처리합니다.

### 커밋 메시지 구조

```xml
<commit-message>
	<type>feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert</type>
	<scope>()</scope>
	<description>변경사항에 대한 짧고 명령형 요약</description>
	<body>(선택사항: 더 자세한 설명)</body>
	<footer>(선택사항: 예: BREAKING CHANGE: 세부사항, 또는 이슈 참조)</footer>
</commit-message>
```

### 예제

```xml
<examples>
	<example>feat(parser): 배열 파싱 기능 추가</example>
	<example>fix(ui): 버튼 정렬 수정</example>
	<example>docs: 사용법 지침으로 README 업데이트</example>
	<example>refactor: 데이터 처리 성능 개선</example>
	<example>chore: 의존성 업데이트</example>
	<example>feat!: 등록 시 이메일 전송 (BREAKING CHANGE: 이메일 서비스 필요)</example>
</examples>
```

### 검증

```xml
<validation>
	<type>허용된 타입 중 하나여야 합니다. <reference>https://www.conventionalcommits.org/en/v1.0.0/#specification</reference> 참조</type>
	<scope>선택사항이지만 명확성을 위해 권장됩니다.</scope>
	<description>필수. 명령형 어조 사용 (예: "add", "added" 아님).</description>
	<body>선택사항. 추가 맥락에 사용.</body>
	<footer>중대한 변경사항이나 이슈 참조에 사용.</footer>
</validation>
```

### 최종 단계

```xml
<final-step>
	<cmd>git commit -m "type(scope): description"</cmd>
	<note>구성한 메시지로 교체하세요. 필요한 경우 본문과 푸터를 포함하세요.</note>
</final-step>
```
