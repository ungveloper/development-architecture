# Personal Development Architecture

개인 개발 아키텍처 및 AI 협업 코딩 규칙을 관리하는 저장소입니다.

이 저장소는 특정 서비스의 소스 코드가 아닌, 여러 프로젝트에 공통으로 적용할 **개인 개발 표준**을 보관합니다.

## 문서

| 파일 | 설명 | 활용 방법 |
| --- | --- | --- |
| [MY_DEVELOPMENT_ARCHITECTURE.md](./MY_DEVELOPMENT_ARCHITECTURE.md) | 최신 정식 아키텍처 표준(현재 v1.3). 폴더·컴포넌트·상태·Tailwind·SEO·API·AI 수정 규칙을 포함 | 개발 설계와 코드 수정의 최우선 기준 |
| [AI_DEVELOPMENT_INSTRUCTIONS.md](./AI_DEVELOPMENT_INSTRUCTIONS.md) | ChatGPT에 전달할 간결한 실행 지침 | ChatGPT 프로젝트 지침에 넣어 활용 |
| [FUTURE_UPDATE_BACKLOG.md](./FUTURE_UPDATE_BACKLOG.md) | 후속 버전에서 논의할 테스트·로깅·배포·보안 심화·성능 항목 | 규칙 업데이트 시 참조 |
| [versions/v1.2.md](./versions/v1.2.md) | v1.3 이전 정식 v1.2 전문 보존 | 변경 전 규칙 비교·보존 |
| [versions/v1.1.md](./versions/v1.1.md) | v1.2 개정 이전의 정식 v1.1 전문 보존 | 이전 규칙 비교·보존 |
| [versions/v1.0.md](./versions/v1.0.md) | v1.0 확정 시점의 변경 전 원본 보관본 | 과거 버전 비교·보존 |

## 다른 프로젝트에서 사용하기

1. 새 프로젝트의 ChatGPT 프로젝트 지침에 `AI_DEVELOPMENT_INSTRUCTIONS.md`의 내용을 반영합니다.
2. 정식 아키텍처 문서 `MY_DEVELOPMENT_ARCHITECTURE.md`의 최신 내용을 첨부하거나 접근 가능한 자료로 제공합니다.
3. 실제 소스 코드도 함께 제공하고, 이 문서의 확정 규칙에 따라 작성·수정하도록 요청합니다.
4. 요약 지침과 정식 문서가 충돌하면 **정식 아키텍처 문서**를 우선합니다.

## ChatGPT에서 사용하는 프롬프트

다른 프로젝트에서 코드를 작성하거나 수정할 때 아래 내용을 복사하여 ChatGPT의 프로젝트 지침 또는 요청 메시지에 사용할 수 있습니다.

```text
다음 GitHub Repository에 정의된 최신 개인 개발 아키텍처를 기준으로 코드를 작성하고 수정해줘.

아키텍처 저장소
https://github.com/ungveloper/development-architecture

AI 개발 지침
https://github.com/ungveloper/development-architecture/blob/main/AI_DEVELOPMENT_INSTRUCTIONS.md

정식 아키텍처 규칙
https://github.com/ungveloper/development-architecture/blob/main/MY_DEVELOPMENT_ARCHITECTURE.md

작업마다 두 문서의 최신 실제 내용을 다시 읽고, 확정된 모든 규칙을 적용해줘.

1. 두 문서가 충돌한다면 정식 아키텍처 문서를 우선한다.
2. 기존 아키텍처 규칙 안에서는 적극적으로 코드를 개선한다.
3. 규칙을 벗어나는 새로운 설계나 추가 개선은 임의로 적용하지 않고 제안한다.
4. 기존 프로젝트 구조를 먼저 분석하고, 재사용 가능한 코드를 우선 확인한다.
5. Tailwind 클래스 정렬, 개행, DOM ID, 컴포넌트 분리, SEO 규칙을 준수한다.
6. 수정 후 변경 파일, 아키텍처 준수 여부, 실제 검증 결과를 보고한다.

GitHub 문서를 읽을 수 없다면 임의로 규칙을 추측하지 말고 접근할 수 없음을 알려줘.
```

> **참고:** GitHub 링크를 제공하는 것만으로 모든 AI 환경에서 파일을 자동으로 읽을 수 있는 것은 아닙니다. 문서에 접근할 수 없다면 Markdown 파일을 직접 첨부하세요. AI 개발 지침은 요약본이며 정식 아키텍처 문서를 우선합니다.

## v1.3 선택 항목 보완 (2026-12-01)

`guna-rentcar-web` 소스의 실제 사용 사례를 검토해 **선택된 A01·A02·A03·A04·A05·A06·A08·A11·A12만** 개인 아키텍처 규칙으로 보완했습니다.

- **A01·A02:** 공용 UI도 하위 파일이 여럿이면 기능 폴더에 묶고, 페이지 전용→`common` 승격은 실제 의존성으로 판단합니다.
- **A03·A04:** UI/Hook/Service/Utils/Lib와 API/외부 연동의 책임·서버 전용 경계를 정리합니다.
- **A05·A06:** 기능용 ARIA/Label ID 연결, 실제 라우트·SEO·공개 상태와 Sitemap/링크 일치를 확인합니다.
- **A08·A11·A12:** 개인정보·공개 API의 최소 보호, Client Component 경계, 코드와 현행 문서의 일치를 관리합니다.

**미선택 A07·A09·A10은 변경하지 않았습니다.** `guna-rentcar-web`의 소스 파일은 이 저장소의 문서 패치로 이동·수정되지 않습니다. 직전 v1.2 전문은 [`versions/v1.2.md`](./versions/v1.2.md)에서 확인할 수 있습니다.

## v1.2 적용 구조 (v1.1 정정 포함)

- 일반 화면은 `app/(page)/` Route Group을 사용하고, 페이지 조립은 각 라우트의 `page.tsx`가 직접 수행합니다. 단일 파일 섹션은 `_ui/home/second.tsx`, 관련 파일이 여러 개인 섹션은 `_ui/home/first/index.tsx`와 `_ui/home/first/feature-card.tsx`처럼 한 폴더로 묶습니다. `first.tsx`와 `first/`를 함께 만들지 않으며 `overview.tsx`·`section.tsx`도 기본 생성하지 않습니다.
- Header·Footer는 `app/_components/common/header/index.tsx`, `app/_components/common/footer/index.tsx`를 사용합니다. 페이지 전용 섹션과 하위 UI는 모두 `_ui/home/`, `_ui/about/` 등에 두며, 실제 공용 UI만 `_components/common/`으로 승격합니다.
- shadcn은 사용하는 프로젝트에서만 `app/_shadcn/`에 별도 관리합니다.
- TS/TSX 내부 Import는 `@/` 절대 경로를 사용합니다. `tsconfig.json`의 `@/*`는 실제 `app` 또는 `src/app` 기준으로 매핑합니다.
- `globals.css`의 기본 경로는 `app/_styles/globals.css`이며, shadcn을 사용하는 경우 `components.json`의 CSS 경로도 함께 갱신합니다.
- DOM ID는 개발자 도구에서 찾기 쉬운 주요 부모 섹션·Header·Footer의 최상위 영역에만 기본 부여합니다. 분리된 Header 자식 `nav`·`li` 등에는 강제하지 않으며, 접근성·앵커에 필요한 ID는 예외로 둡니다.
- 로컬 폰트를 사용하는 경우에만 실제 리소스는 `app/_fonts/<font-name>/`, 공용 폰트 설정은 `app/_lib/common/fonts/<font-name>.ts`에 분리합니다.

- `_data`, `_types`, `_utils`, `_lib`, `_hooks`, `_services`, `_schemas`도 페이지별 폴더를 기본으로 사용하고, 실제 여러 페이지가 공유하면 각 역할의 `common/`으로 승격합니다. 공통 SEO·인증·환경변수 설정도 `_lib/common/` 아래에서 역할을 나눕니다.
- `_ui`의 최상위 섹션 직접 조립 방식과 shadcn·전역 CSS 등 도구 관리 경로는 유지합니다.

자세한 변경 이유와 예외는 [정식 아키텍처 문서](./MY_DEVELOPMENT_ARCHITECTURE.md)의 v1.2 변경 기록을 참고하세요.

## 적용 범위

- 범용 개인 원칙: 책임 분리, 컴포넌트 최소 단위 설계, 의존성, 네이밍, AI 수정·보고 계약
- 주요 기술 환경: TypeScript, React, Next.js App Router, Tailwind CSS
- 다른 프레임워크를 사용할 때는 프레임워크 전용 파일명보다 설계 원칙을 우선하여 적용합니다.

## 버전 관리

- 현재 정식 버전: **v1.3**
- 최신 규칙의 **고정 경로**는 `MY_DEVELOPMENT_ARCHITECTURE.md`, 최신 AI 지침의 고정 경로는 `AI_DEVELOPMENT_INSTRUCTIONS.md`입니다. 버전이 올라가도 파일명을 바꾸지 않습니다.
- 이전 정식 버전은 `versions/vX.Y.md`에 원본으로 보존합니다. 또한 릴리스별 Git Tag(예: `v1.0`, `v1.1`)를 사용하면 당시 저장소 전체 상태를 다시 볼 수 있습니다.
- 차기 버전 개정 시: 현재 문서 보관 → 최신 정식 문서 수정 → AI 지침과 README 동기화 → 보류 목록 갱신 → 커밋 및 태그 추가 순으로 진행합니다.
- Git 커밋 메시지는 **`추가: `**(새 기능), **`고침: `**(치명적 오류 수정), **`변경: `**(그 외 수정)을 사용합니다. 본 문서 구조 변경은 `변경:`을 사용합니다.
- 미확정 확장 항목은 `FUTURE_UPDATE_BACKLOG.md`에 별도로 기록합니다.

> **참고:** 이전의 `MY_DEVELOPMENT_ARCHITECTURE_V1.0.md` 주소는 이번 구조 전환 후 더 이상 사용하지 않습니다. 최신 파일 URL을 기준으로 다른 프로젝트의 지침을 업데이트하세요. 이전 내용은 `versions/v1.0.md`에 보존되어 있습니다.
