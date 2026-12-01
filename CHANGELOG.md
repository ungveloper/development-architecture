# 개인 개발 아키텍처 변경 기록

## v1.3 — 2026-12-01

**분류:** `변경:` — `guna-rentcar-web` 실제 소스 검토 후 사용자가 선택한 9개 후보만 개인 규칙에 반영.

- **A01:** `_components/common/<기능>/` 하위 컴포넌트 폴더화 기준.
- **A02:** 실제 사용처·전이 의존성에 따른 페이지 소유권 및 common 승격 판단.
- **A03:** UI/Hook/Service/Utils/Lib 책임 경계.
- **A04:** API·Service·외부 SDK·환경변수의 서버 경계.
- **A05:** ARIA/Label/앵커의 대상 ID 일치와 중복 방지.
- **A06:** 존재하는 라우트·링크·리디렉션·SEO·Sitemap·Robots·Canonical·공개 상태 동기화.
- **A08:** 개인정보와 공개 변경 API 최소 보호 원칙 (구체 레이트 리밋 정책 등은 보류).
- **A11:** 상호작용 범위에 맞는 Client Component 경계.
- **A12:** 현재 소스 우선, README/현행 구조 문서와 과거 감사 기록의 구별.
- **제외:** A07·A09·A10은 개정하지 않음. 기존 v1.2는 `versions/v1.2.md`로 보존. `guna-rentcar-web` 소스 변경 없음.

## v1.2 — 2026-11-30

**분류:** `변경:` — 각 역할별 코드의 페이지 소유 영역과 공통 재사용 영역을 명시.

- **페이지 전용 UI 소유·섹션 묶음 정정(2026-11-30):** 페이지 전용 섹션과 하위 컴포넌트는 `_ui/<페이지>/`에서 관리한다. 관련 파일이 여러 개면 `<섹션>/index.tsx`와 관련 파일로 묶고, 한 파일이면 `<섹션>.tsx`를 사용한다. `_components/common/`은 공통 UI에 한정한다.

- **정정:** `_ui/home/`, `_ui/about/`는 페이지 전용 섹션과 하위 컴포넌트를 모두 관리한다. 실제 다중 페이지·레이아웃에서 재사용하는 UI만 `_components/common/`으로 승격한다.
- Header·Footer는 `_components/common/header/index.tsx`, `_components/common/footer/index.tsx`; Header 전용 nav-item은 `common/header/` 내부에 유지한다.
- `_data`, `_types`, `_utils`, `_lib`, `_hooks`, `_services`, `_schemas`에도 동일한 `<페이지>/` / `common/` 원칙 적용. 기존 공용 SEO·Fonts·Auth·Env는 `_lib/common/`의 기능별 하위 폴더에서 관리한다.
- 페이지 진입 `page.tsx`가 `_ui/<페이지>/<섹션명>.tsx`를 직접 조립하는 기존 결정은 유지. 하위 페이지 전용 UI도 `_ui/<페이지>/`에서 관리한다.
- `_shadcn`, `_fonts`, `_styles/globals.css`, 라우트 특수 파일은 프레임워크·생성 도구 예외로 유지한다. 개별 애플리케이션 프로젝트의 파일 이동은 별도 검증 후 수행한다.
- 기존 v1.1 문서는 `versions/v1.1.md`에 보존한다.

## v1.1 — 2026-11-27

**분류:** `변경:` — 확정된 개인 개발 방식과 문서의 충돌을 바로잡고 적용 기준을 보완함.

- **페이지 Route Group:** 일반 화면을 `app/(page)` 아래에 구성하고, 기존 그룹명은 사용하지 않는다. 괄호 그룹명은 URL에 포함되지 않는다.
- **페이지 직접 조립:** `page.tsx`에서 `_ui/home/first.tsx`, `_ui/home/second.tsx` 등 독립 섹션을 직접 호출. `overview.tsx` 및 고정 `section.tsx` 생성 규칙 폐기.
- **공통 Header/Footer:** `app/_components/header/index.tsx`, `app/_components/footer/index.tsx`는 실제 구현 파일. `index.ts` 재수출 배럴과 구별.
- **shadcn 선택 관리:** 사용 프로젝트에만 `app/_shadcn/components/ui`, `app/_shadcn/lib` 등 배치하고 `components.json` 경로 매핑. shadcn 생성 코드의 Named Export·Variant 호환성 유지.
- **절대 Import:** 프로젝트 내부 TS/TSX Import는 `@/` 사용. 루트 `app`은 `@/* -> ./*`, `src/app`은 `@/* -> ./src/*` 매핑. `next/font/local` 파일 경로 등 기술상 예외 명시.
- **글로벌 CSS:** `app/_styles/globals.css`에 배치, 해당 Root Layout에서 Import. shadcn의 `components.json.tailwind.css` 연동 필요.
- **기타:** 로컬 폰트를 사용하는 경우 `app/_fonts/<font-name>/` 리소스와 `app/_lib/fonts/<font-name>.ts` 설정을 분리; 명시적 `ReactNode`는 타입 전용 Import.
- **폰트 폴더 규칙 보완(2026-11-27):** v1.1의 폰트 설정 단일 파일 예시를 역할별 폴더로 정정. 사용 프로젝트에만 적용하며 `next/font/local`의 파일 경로 및 Layout Import를 함께 검증.
- **DOM ID 기준 보완(2026-11-27):** 개발자 도구 탐색용 ID는 부모 섹션·Header·Footer의 최상위 DOM에만 기본 부여. 내부 `nav`·`li` 및 자식 컴포넌트에는 ID를 강제하지 않는다. 실제 앵커·ARIA·label 연결은 예외로 유지하고 React `key`와 DOM ID를 구분한다.
- 기존의 Tailwind 12그룹과 세부 정렬, SEO, 디자인 토큰, 인증·인가, AI 작업 정책은 유지.

**출처:** 2026-11-27 첨부 `아카이브.zip`의 기존 페이지 라우트, `_ui`, `_components`, `_shadcn`, `tsconfig.json`, `components.json`, `app/globals.css`와 사용자의 직접 확정 규칙.

## v1.0 — 2026-11-20

- 최초 개인 개발 아키텍처 규칙 확정.
- 원본 보관: [`versions/v1.0.md`](./versions/v1.0.md).

> 이 저장소는 개발 아키텍처 **문서**를 관리합니다. 변경 사항을 실제 프로젝트에 적용할 때는 프로젝트 소스를 분석하고, Import/CSS/CLI 설정을 개별적으로 이동·검증해야 합니다.
