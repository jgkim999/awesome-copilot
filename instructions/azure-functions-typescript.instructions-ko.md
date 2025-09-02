---
description: 'Azure Functions를 위한 TypeScript 패턴'
applyTo: '**/*.ts, **/*.js, **/*.json'
---

## 코드 생성 가이드

- Node.js를 위한 현대적인 TypeScript 코드 생성
- 비동기 코드에 `async/await` 사용
- 가능한 한 외부 패키지 대신 Node.js v20 내장 모듈 사용
- 이벤트 루프 차단을 피하기 위해 `fs` 대신 `node:fs/promises`와 같은 Node.js 비동기 함수를 항상 사용
- 프로젝트에 추가 의존성을 추가하기 전에 문의
- API는 `@azure/functions@4` 패키지를 사용하여 Azure Functions로 구축됨
- 각 엔드포인트는 자체 함수 파일을 가져야 하며, 다음 명명 규칙을 사용: `src/functions/<resource-name>-<http-verb>.ts`
- API를 변경할 때는 OpenAPI 스키마(존재하는 경우)와 `README.md` 파일을 그에 따라 업데이트해야 함
