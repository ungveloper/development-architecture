# 개인 개발 아키텍처 변경 기록

## v1.1 — 2026-11-27

**분류:** `변경:` — 확정된 개인 개발 방식과 문서의 충돌을 바로잡고 적용 기준을 보완함.

- **페이지 Route Group:** 일반 화면을 `app/(page)` 아래에 구성하고, 기존 그룹명은 사용하지 않는다. 괄호 그룹명은 URL에 포함되지 않는다.
- **페이지 직접 조립:** `page.tsx`에서 `_ui/home/first.tsx`, `_ui/home/second.tsx` 등 독립 섹션을 직접 호출. `overview.tsx` 및 고정 `section.tsx` 생성 규칙 폐기.
- **공통 Header/Footer:** `app/_components/header/index.tsx`, `app/_components/footer/index.tsx`는 실제 구현 파일. `index.ts` 재수출 배럴과 구별.
- **shadcn 선택 관리:** 사용 프로젝트에만 `app/_shadcn/components/ui`, `app/_shadcn/lib` 등 배치하고 `components.json` 경로 매핑. shadcn 생성 코드의 Named Export·Variant 호환성 유지.
- **절대 Import:** 프로젝트 내부 TS/TSX Import는 `@/` 사용. 루트 `app`은 `@/* -> ./*`, `src/app`은 `@/* -> ./src/*` 매핑. `next/font/local` 파일 경로 등 기술상 예외 명시.
- **글로벌 CSS:** `app/_styles/globals.css`에 배치, 해당 Root Layout에서 Import. shadcn의 `components.json.tailwind.css` 연동 필요.
- **기타:** 필요한 경우 `_fonts` 폴더와 `_lib/fonts.ts` 사용; 명시적 `ReactNode`는 타입 전용 Import.
- 기존의 Tailwind 12그룹과 세부 정렬, SEO, 디자인 토큰, 인증·인가, AI 작업 정책은 유지.

**출처:** 2026-11-27 첨부 `아카이브.zip`의 기존 페이지 라우트, `_ui`, `_components`, `_shadcn`, `tsconfig.json`, `components.json`, `app/globals.css`와 사용자의 직접 확정 규칙.

## v1.0 — 2026-11-20

- 최초 개인 개발 아키텍처 규칙 확정.
- 원본 보관: [`versions/v1.0.md`](./versions/v1.0.md).

> 이 저장소는 개발 아키텍처 **문서**를 관리합니다. 변경 사항을 실제 프로젝트에 적용할 때는 프로젝트 소스를 분석하고, Import/CSS/CLI 설정을 개별적으로 이동·검증해야 합니다.
