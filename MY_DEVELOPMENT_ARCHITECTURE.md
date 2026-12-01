# 개인 개발 아키텍처 표준 v1.3

> **최신 문서의 고정 경로:** `MY_DEVELOPMENT_ARCHITECTURE.md` — 버전 업 시 파일명은 유지한다. 직전 v1.2는 [`versions/v1.2.md`](./versions/v1.2.md), v1.1은 [`versions/v1.1.md`](./versions/v1.1.md), 최초 v1.0은 [`versions/v1.0.md`](./versions/v1.0.md)에 보존한다.

> **문서 성격:** 개발자 개인의 범용 설계 규칙. 특정 서비스·브랜드·프로젝트에 종속되지 않는다.  
> **최초 확정일:** 2026-11-20 · **v1.3 개정일:** 2026-12-01  
> **상태:** v1.3 확정 — 선택된 9개(A01·A02·A03·A04·A05·A06·A08·A11·A12) 규칙 보완. v1.2의 페이지·common 구조 및 기존 스타일 기준 유지  
> **주 적용 환경:** TypeScript / React / Next.js App Router / Tailwind CSS. 프레임워크 전용 규칙은 명시적으로 구분한다.  
> **핵심 목표:** 사람과 AI가 같은 파일 배치·책임 분리·코드 변경 기준을 사용하도록 한다.

## 목차

1. [문서 사용법과 판단 우선순위](#1-문서-사용법과-판단-우선순위)
2. [설계 철학](#2-설계-철학)
3. [최상위 디렉터리와 라우트 그룹](#3-최상위-디렉터리와-라우트-그룹)
4. [페이지·UI·공통 컴포넌트](#4-페이지ui공통-컴포넌트)
5. [DOM ID, HTML, 접근성](#5-dom-id-html-접근성)
6. [데이터·타입·로직 계층](#6-데이터타입로직-계층)
7. [의존성 및 Import·Export](#7-의존성-및-importexport)
8. [네이밍 규칙](#8-네이밍-규칙)
9. [React·Next.js 데이터 흐름과 상태](#9-reactnextjs-데이터-흐름과-상태)
10. [캐싱·갱신·실패·상태 UI](#10-캐싱갱신실패상태-ui)
11. [Tailwind 및 CSS 작성 규칙](#11-tailwind-및-css-작성-규칙)
12. [디자인 토큰과 전역 스타일](#12-디자인-토큰과-전역-스타일)
13. [SEO 중앙 관리](#13-seo-중앙-관리)
14. [입력 검증·API·인증·환경변수](#14-입력-검증api인증환경변수)
15. [ChatGPT 코드 변경 계약](#15-chatgpt-코드-변경-계약)
16. [기능 추가 표준 예시](#16-기능-추가-표준-예시)
17. [완료 체크리스트](#17-완료-체크리스트)
18. [미확정·후속 업데이트](#18-미확정후속-업데이트)

---

## 1. 문서 사용법과 판단 우선순위

### 1.1 규범 용어

- **[필수]**: 새로운 코드와 관련 수정 코드에서 반드시 준수한다.
- **[기본]**: 우선 적용한다. 실제 조건이 맞지 않으면 적합한 대안을 선택하고 이유를 남긴다.
- **[선택]**: 요구가 발생할 때 도입한다. 아직 사용하지 않는 폴더·도구는 미리 만들지 않는다.
- **[보류]**: v1.0에서 최종 설계를 정하지 않았다. 확정 규칙처럼 적용하지 않는다.

### 1.2 충돌 시 우선순위

1. 보안·데이터 무결성·접근성과 같은 필수 안전 제약 및 프레임워크의 실제 동작 조건
2. 사용자가 이번 작업에서 명시한 요구와 범위
3. 이 문서의 확정 개인 아키텍처 규칙
4. 현재 프로젝트에서 명시적으로 승인된 프로젝트별 예외
5. 일반적인 라이브러리 관례와 AI의 개인적 선호

규칙 충돌이나 모호함이 있으면 조용히 새 아키텍처를 도입하지 않는다. **기존 확정 규칙을 최대한 유지하고, 규칙 밖의 변경은 제안한다.**

### 1.3 범용 규칙과 프레임워크 전용 규칙

컴포넌트 분리, 계층 책임, 의존성, 명명, 변경 통제는 **범용 개인 규칙**이다. `(page)`, `page.tsx`, Server Component, Tailwind `@theme` 등은 **Next.js·React·Tailwind 사용 프로젝트에 적용하는 전용 규칙**이다. 다른 기술을 쓰는 프로젝트에는 파일명·API를 억지로 복제하지 말고 원칙만 대응시킨다.

## 2. 설계 철학

1. **[필수] 역할별 책임 분리:** UI, 공통 컴포넌트, 정적 데이터, 공유 타입, 순수 함수, 기술 연동, Hook, 비즈니스 서비스를 구분한다.
2. **[필수] 적극적인 최소 단위 분리:** 한 파일·컴포넌트는 가능한 한 작고 독립적인 책임을 가진다. 별도 의미가 있는 카드·아이템·지도·필터·액션 묶음은 분리한다.
3. **[필수] 구조의 예측 가능성:** 파일이 어떤 기능에 속하는지 경로로 추적할 수 있게 한다.
4. **[필수] 의존성 방향 유지:** 하위 공통 계층이 자신을 호출하는 페이지 UI에 의존하지 않는다. 순환 참조를 금지한다.
5. **[기본] 불필요한 깊이·추상화 배제:** 역할이 명확하다고 빈 폴더를 만들거나, 작은 코드마다 독립 폴더·라이브러리를 만들지 않는다.
6. **[필수] 페이지별 우선, 재사용 시 common 승격:** 신규 코드의 책임 소유자가 한 페이지이면 각 역할 폴더의 `<페이지>/`에 둔다. 여러 페이지/레이아웃에서 실제 공유하는 코드는 `<역할>/common/`에 배치한다. 이미 적합한 common 구현이 있다면 우선 재사용한다.
7. **[필수] 검색엔진 친화적 공개 웹페이지:** 시맨틱 HTML, SEO, 서버가 읽을 수 있는 핵심 콘텐츠를 고려한다. SEO 성과 자체를 보장하지는 않는다.
8. **[필수] AI의 수정 기준:** 확정 규칙 내의 관련 코드는 적극 개선할 수 있지만, 규칙을 벗어나는 제안·무관한 대규모 재구성은 사전 승인 없이 시행하지 않는다.

## 3. 최상위 디렉터리와 라우트 그룹

### 3.1 기본 구조 (Next.js App Router)

아래는 프로젝트 루트에 `app/`이 있는 예시다. `src/app`을 쓰면 모든 앱 경로 앞에 `src/`를 붙이고 기존 `@/*` 경로 별칭을 유지한다. **사용하지 않는 기능·역할 폴더를 미리 생성하지 않는다.**

```text
app/
├── (page)/
│   ├── layout.tsx
│   ├── page.tsx                     # _ui/home 섹션 직접 조립
│   └── about/page.tsx               # _ui/about 섹션 직접 조립
├── (api)/api/                       # 실제 API가 있을 때
├── _ui/                             # 페이지 전용 섹션과 하위 UI 컴포넌트
│   ├── home/
│   │   ├── first/                  # 연관된 UI가 2개 이상이어서 폴더로 묶음
│   │   │   ├── index.tsx           # First 섹션의 실제 구현 파일
│   │   │   └── feature-card.tsx    # First 전용 하위 UI
│   │   └── second.tsx              # 관련 하위 파일이 없으면 단일 파일
│   └── about/
│       └── intro/
│           ├── index.tsx           # About Intro 섹션 구현 파일
│           └── member-card.tsx     # Intro 전용 하위 UI
├── _components/                     # 여러 페이지/레이아웃에서 실제 재사용할 때만
│   └── common/
│       ├── header/
│       │   ├── index.tsx
│       │   └── nav-item.tsx         # 공용 Header 내부에서만 사용
│       └── footer/index.tsx
├── _data/
│   ├── home/                        # 홈 전용 데이터 (필요 시)
│   └── common/header/navs.ts       # 공용 Header 메뉴 데이터 (필요 시)
├── _types/
│   ├── home/                        # 홈에서 여러 파일이 공유하는 타입
│   └── common/header/nav-item.ts   # 공용 Header 메뉴 타입
├── _utils/
│   ├── home/                        # 홈 전용 순수 함수 (필요 시)
│   └── common/format-currency.ts    # 페이지 간 공용 순수 함수
├── _lib/
│   ├── home/                        # 홈 전용 기술 연동 (필요 시)
│   └── common/                      # 페이지 간 공용 기술 계층
│       ├── seo/metadata.ts
│       ├── fonts/paperlogy.ts       # 해당 폰트 사용 시
│       ├── auth/                    # 인증 사용 시
│       └── env/server.ts           # 서버 환경변수 관리 시
├── _hooks/                          # 필요 시 home/, about/, common/
├── _services/                       # 필요 시 home/, about/, common/
├── _schemas/                        # 필요 시 home/, about/, common/
├── _shadcn/                         # [선택] CLI 관리 경로 (별도 예외)
├── _fonts/                          # [선택] 실제 .woff2 리소스 (별도 예외)
└── _styles/globals.css             # 글로벌 CSS 진입점 (별도 예외)

tsconfig.json                       # @/* 프로젝트 루트 별칭
components.json                     # [shadcn 사용 시] CLI 경로 설정
```
**조립 책임은 유지한다.** 각 `page.tsx`가 `_ui/<페이지>/<섹션명>`을 직접 Import한다. 단일 파일 섹션이면 `<섹션명>.tsx`, 연관 파일을 함께 관리하면 `<섹션명>/index.tsx`가 이 Import를 받는다. 페이지 전용 카드·필터·항목 등은 해당 섹션 폴더(또는 페이지 폴더)에 두고, 여러 페이지에서 실제 재사용하는 UI만 `_components/common/`에 둔다. `overview.tsx`나 `section.tsx`는 기본 생성 파일이 아니다.

### 3.2 경로 규칙

- **[필수]** 앱 내 최상위 **비라우트 책임 폴더**는 `_ui`, `_components`, `_data`처럼 `_` 접두사로 구분한다.
- **[필수]** `(page)`, `(api)`, `(admin)`은 URL에 나타나지 않는 Next.js **Route Group**으로, 라우트 파일을 분류하는 목적이다. `(api)/api/.../route.ts`에서 URL은 `/api/...`이다.
- **[필수]** 일반 화면의 Route Group 이름은 `(page)`를 기본으로 한다. `_ui/page`, `_data/page`, `_types/page`처럼 그룹명을 단순 반복하는 폴더를 만들지 않고 `_ui/products`처럼 실제 페이지·기능으로 구성한다. `_components`는 여러 페이지 공용의 `common/`을 사용한다.
- **[선택]** 사이트·관리자의 실제 UI 경로가 충돌할 때에는 해당 역할 폴더 안에서 `admin/` 같은 구분용 네임스페이스를 도입한다. 무조건 추가하지 않는다.
- **[필수]** 섹션이 단일 파일이면 `_ui/home/second.tsx`처럼 관리한다. 해당 섹션에 속한 `feature-card.tsx` 등 **연관 파일이 추가되면** 섹션 구현을 `_ui/home/first/index.tsx`로 옮기고 연관 파일을 `_ui/home/first/feature-card.tsx`처럼 **동일 폴더**에 모은다. **`first.tsx`와 `first/`를 동시에 두지 않는다.** `overview.tsx`·`section.tsx`를 강제하지 않는다.
- **[필수]** 폴더 깊이가 늘어난다는 이유만으로 책임을 섞거나, 책임을 나누겠다는 이유만으로 의미 없는 디렉터리 계층을 만들지 않는다.

### 3.3 shadcn 전용 폴더 — 선택 적용

- **[선택]** shadcn을 사용하는 프로젝트에서만 `app/_shadcn`을 생성한다. 미사용 프로젝트에 폴더·라이브러리·설정 파일을 강제하지 않는다.
- **[기본]** 생성된 기본 UI는 `app/_shadcn/components/ui/`, 관련 유틸리티는 `app/_shadcn/lib/`에 둔다. shadcn 전용 Hook이 필요할 때만 `app/_shadcn/hooks/`를 만든다.
- **[필수]** 루트 `components.json`의 CLI 대상 경로와 CSS 진입점 경로를 실제 파일 위치에 맞춘다. 아래 예시의 별칭은 첨부 코드와 동일한 형태다.

```json
{
  "tailwind": { "css": "app/_styles/globals.css" },
  "aliases": {
    "components": "@/app/_shadcn/components",
    "ui": "@/app/_shadcn/components/ui",
    "lib": "@/app/_shadcn/lib",
    "utils": "@/app/_shadcn/lib/utils",
    "hooks": "@/app/_shadcn/hooks"
  }
}
```

이 조각은 `components.json`의 **관련 필드만 표현한 예시**이며, 기존 `style`·`rsc`·`tsx`·`iconLibrary` 등 나머지 설정을 삭제하라는 뜻이 아니다. `src/app`이면 `css`는 `src/app/_styles/globals.css`가 되고, `@/*` 별칭은 `./src/*`를 가리킨다.

- **[필수]** shadcn CLI가 생성한 컴포넌트의 **Named Export, Variant 구성, 도구가 요구하는 클래스 문자열**은 무조건 일반 `_components`의 Default Export / Tailwind 서식 규칙으로 일괄 변환하지 않는다. 버전·동작과 CLI 재생성 호환성을 우선한다.
- **[기본]** 프로젝트 UI에서는 `@/app/_shadcn/components/ui/button`처럼 별칭으로 사용한다. 프로젝트 전용 공통 Header·Footer 등은 `_shadcn`이 아니라 `_components`에서 관리한다.

### 3.4 역할 폴더의 페이지별 / common 사용 범위 — 필수

- **[필수]** 페이지 전용 React UI(최상위 섹션 및 하위 컴포넌트)는 `_ui/<페이지>/`에 둔다. 두 개 이상 페이지 또는 공통 레이아웃에서 실제 공유하는 React UI는 `_components/common/`에 둔다. `_data`, `_types`, `_utils`, `_lib`, `_hooks`, `_services`, `_schemas`는 각 역할 아래에 `<페이지>/`와 `common/` 사용 범위를 구분한다. 필요 없는 폴더는 만들지 않는다.
- **[필수]** 새 파일이 한 페이지에서만 사용되면 `_ui/<페이지>/`(React UI) 또는 해당 비UI 역할의 `<페이지>/`에 둔다. **실제로 두 개 이상 페이지·레이아웃·기능에서 같은 책임으로 재사용하게 되면** React UI는 `_components/common/`, 비UI 파일은 해당 역할의 `common/`으로 이동하고 모든 Import를 갱신한다. 예상 재사용만으로 common에 넣지 않는다.
- **[필수]** `common`은 전역 범위에서 사용할 수 있다는 뜻이지 모든 모듈을 하나의 평평한 폴더에 둔다는 뜻이 아니다. 필요하면 `_lib/common/seo/`, `_components/common/header/`처럼 **common 안에서 기능별 폴더**를 만든다.
- **[필수]** 각 영역의 파일은 자신의 영역 또는 `common/`에 의존한다. `common/`의 모듈이 `home/`·`about/` 같은 페이지 전용 모듈에 의존하거나, 한 페이지 전용 코드가 다른 페이지 전용 내부 모듈에 직접 의존해서는 안 된다. 필요 시 의존 요소도 적정 공통 역할로 이동한다.
- **[기본]** 다중 페이지에 걸친 상품·인증 같은 도메인 기능은 실제 사용 범위를 기준으로 `common/products/`, `common/auth/` 등에서 하위 그룹을 형성한다. **폴더명만 보고 무조건 여러 페이지에 공유되는 것으로 간주하지 않는다.**
- **[필수]** `_ui`는 페이지 전용 UI 전체(독립 섹션·하위 컴포넌트)를 소유한다. `_components/common`은 페이지에 종속되지 않는 공유 UI만 소유한다. 단지 여러 섹션에서만 사용된다는 이유로 페이지 전용 UI를 `common/`으로 옮기지 않는다. `_components/home`·`_components/about` 같은 페이지 전용 컴포넌트 폴더는 만들지 않는다.
- **[예외]** Next.js 라우트 특수 파일, `_styles/globals.css`, 실제 폰트 리소스 `_fonts/`, shadcn CLI가 생성·관리하는 `_shadcn/` 등은 도구 요구사항에 맞는 기존 경로를 유지한다. 전역 CSS를 `_styles/common/globals.css`로 강제 이동하지 않는다.
- **[참고]** 여러 **저장소/사이트**에서 재사용하려고 `common/`에 넣더라도 저장소 간 코드가 자동으로 공유되는 것은 아니다. 실제 공동 배포가 필요하면 별도 패키지·복사·동기화 정책을 선택한다. 이 문서는 별도 패키지 도입을 강제하지 않는다.

### 3.5 [A02] 실제 의존성에 따른 소유권 및 `common` 승격 판단

- **[필수]** 파일 이름이나 컴포넌트의 범용적인 모양이 아닌 **실제 소비하는 페이지·레이아웃·API/기능 진입점과 Import 의존 관계**로 소유 범위를 판단한다. 여러 파일에서 사용하더라도 전부 같은 페이지의 내부 구현이라면 페이지 전용이다.
- **[필수]** `home/` 소유 데이터·타입·유틸을 `event/` 등 다른 페이지에서 사용하기 시작했다면 무관한 페이지의 내부 파일을 그대로 Import하지 않는다. 공통 도메인으로 확인될 때 해당 역할의 `common/<기능>/`으로 승격하며 두 페이지의 Import를 갱신한다. 반대로 한 페이지 내부에서만 사용되는 파일은 성급하게 `common/`으로 옮기지 않는다.
- **[필수]** 승격한 모듈이 기존 페이지 전용 타입·데이터·Hook을 역참조하지 않는지 **전이 의존성**을 점검한다. 옮긴 파일 한 개만 수정해서 불법적인 역방향 의존을 남기지 않는다. Server/Client 경계도 함께 확인한다.
- **[기본]** 동일한 데이터를 표시하는 페이지가 여럿이라도 데이터 원천과 페이지별 표시용 변환은 구분한다. 실제 공통 원천은 공유하고, 페이지별 정렬·문구·화면용 파생 데이터는 해당 페이지에 남길 수 있다.
- **[필수]** 파일 이동 시 기존 호출부, `@/` Import, 타입 전용 Import, 설정 경로를 함께 갱신하고 누락을 점검한다. 이 규칙은 **공유 경계의 결정 기준**이지 모든 도메인 파일의 일괄 이동 명령이 아니다.

## 4. 페이지·UI·공통 컴포넌트

### 4.1 페이지 직접 조립 — 유지

- **[필수]** 라우트의 `page.tsx`가 `_ui/<페이지>/first.tsx`, `second.tsx`, `hero.tsx` 등 독립 섹션을 직접 Import해 호출 순서를 조립한다. `overview.tsx`나 고정 `section.tsx` 중간 파일은 만들지 않는다.
- **[필수]** `_ui/<페이지>/`에는 페이지의 **최상위 독립 섹션과 그 페이지에서만 사용하는 하위 컴포넌트 모두** 둔다. 카드·메뉴 항목·필터·모달 등의 하위 UI가 파일로 분리되어도 `_ui` 소유는 유지한다.
- **[필수]** **섹션에 연관 UI 파일이 추가되는 순간** `<섹션명>.tsx`를 `<섹션명>/index.tsx`로 옮기고 관련 코드를 같은 폴더에 모은다. 예: `_ui/home/first/index.tsx` + `_ui/home/first/feature-card.tsx`. 파일이 단독이면 `_ui/home/second.tsx`로 둔다. 동일 이름의 `first.tsx`와 `first/`를 병행하지 않는다.
- **[필수]** 각 독립 섹션과 Header·Footer 같은 주요 부모 영역의 탐색용 DOM ID만 유지하며, 자식 컴포넌트 최상위 DOM ID는 강제하지 않는다.

```tsx
// app/(page)/page.tsx
import First from '@/app/_ui/home/first';
import Second from '@/app/_ui/home/second';

export default function Home() {
  return <><First /><Second /></>;
}
```

```tsx
// app/_ui/home/first/index.tsx
import FeatureCard from '@/app/_ui/home/first/feature-card';

export default function First() {
  return <section id="home-first"><FeatureCard /></section>;
}
```

### 4.2 `_ui/<페이지>`와 `_components/common` — 필수

| 사용 범위 | 위치 | 예시 |
|---|---|---|
| 단일 파일 Home 섹션 | `_ui/home/` | `second.tsx` |
| 여러 파일로 구성된 Home 섹션 | `_ui/home/first/` | `index.tsx`, `feature-card.tsx` |
| About 페이지 전용 하위 UI | `_ui/about/` | `member-card.tsx` |
| 같은 페이지의 여러 섹션이 공유하는 UI | `_ui/<페이지>/` | `home/shared-badge.tsx` |
| 여러 페이지 또는 공통 레이아웃에서 재사용하는 UI | `_components/common/` | `header/index.tsx`, `footer/index.tsx` |
| 공용 Header 내부에서만 쓰는 자식 UI | `_components/common/header/` | `nav-item.tsx` |
| shadcn CLI 관리 UI | `_shadcn/components/ui/` | `button.tsx` (사용 시에만) |

- **[필수]** `page.tsx`가 직접 조립하는 최상위 섹션과 페이지에 종속된 카드·메뉴·아이템·필터 등 하위 컴포넌트는 모두 `_ui/<페이지>/`에 둔다. 파일을 분리했다는 이유만으로 `_components`로 옮기지 않는다.
- **[필수]** 여러 페이지나 공통 레이아웃에서 실제로 사용되는 React UI만 `_components/common/`으로 승격한다. 이동 시 사용처와 `@/` 절대 Import를 갱신한다.
- **[필수]** Header·Footer는 `app/_components/common/header/index.tsx`, `app/_components/common/footer/index.tsx`에 둔다. 이는 컴포넌트 구현 파일이며 `index.ts` 배럴과 구분한다.
- **[필수]** 공용 Header에서만 사용하는 `nav-item.tsx`는 `_components/common/header/`에 유지한다. 관련 데이터와 여러 파일이 공유하는 타입은 `_data/common/header/`, `_types/common/header/` 등 역할별 공통 경로에 둔다.
- **[필수]** `common`은 페이지별 `_ui`에 역으로 의존하지 않는다. 필요하다면 공통 컴포넌트에 데이터를 Props로 넘기거나, 실제 공용 책임을 분리한다.
- **[필수]** 한 섹션의 관련 파일이 두 개 이상이면 `_ui/<페이지>/<섹션>/`에 묶고 `index.tsx`를 그 섹션의 **실제 구현 파일**로 사용한다. 관련 하위 UI·상태 UI는 같은 폴더 안에 둔다. 한 파일로 충분한 섹션은 `<섹션명>.tsx` 단일 파일을 사용한다. 페이지 내 여러 섹션에서 공유하는 UI만 소속 페이지의 공용 파일로 두되 섹션별 파일을 억지로 병합하지 않는다.
- **[예외]** shadcn CLI에서 생성·관리하는 코드는 `_shadcn/`에 두며, 그 도구가 요구하는 경로·Export 정책을 우선한다.
- **[참고]** 여러 별도 사이트 저장소에서 Header를 재사용하려면 별도 패키지·공유 정책이 필요하다. `common` 폴더 이름만으로 저장소 간 공유가 이루어지지는 않는다.

### 4.3 [A01] 공통 컴포넌트의 파일 묶음 규칙

- **[필수]** `_components/common/`에 속한 컴포넌트도 **하나의 기능을 구성하는 관련 파일이 여러 개면** 기능명 폴더에 모은다. 예: `header/index.tsx`·`header/nav.tsx`·`header/menu.tsx`, `page-hero/index.tsx`·`page-hero/title.tsx`·`page-hero/background.tsx`.
- **[필수]** 폴더형 컴포넌트의 `index.tsx`는 대표 UI를 구현하는 **실제 구현 파일**로 사용하며, 자식 파일을 다른 공통 폴더 최상위에 흩어 놓지 않는다. `header.tsx`와 `header/`처럼 같은 진입 이름의 파일과 폴더가 공존하지 않도록 한다.
- **[기본]** 단일 파일로 충분한 일반 공통 UI(`logo.tsx`, `status-badge.tsx` 등)는 파일 하나로 유지해도 된다. **기존에 확정한 Header·Footer의 `header/index.tsx`·`footer/index.tsx` 경로는 유지**하며, 하위 파일 유무를 이유로 일괄 변경하지 않는다.
- **[필수]** 공통 하위 UI는 그 공통 부모 폴더에 두되, 다른 독립 공통 컴포넌트에서도 실제 재사용하는 책임이 확인되면 적절한 공용 경로로 분리한다. 페이지 전용 `_ui`는 `common`이 직접 Import하지 않는다.
- **[필수]** 파일 이동·폴더화는 동작, Props, Export, React Server/Client 경계, DOM ID·ARIA 참조 및 Import를 유지해야 한다. **여러 저장소/사이트에서 동일 코드를 자동 공유한다는 의미는 아니다.**

## 5. DOM ID, HTML, 접근성

### 5.1 DOM 식별 규칙 — 주요 부모 영역 중심

- **[필수]** DOM `id`는 주로 **개발자 도구에서 페이지의 섹션·주요 부모 영역을 빠르게 검색하고 위치를 찾는 표식**으로 사용한다. React 코드를 작성할 때 `document.getElementById`로 DOM을 조회하기 위한 식별자를 기본 전제로 하지 않는다.
- **[필수]** 페이지를 구성하는 `_ui`의 **독립 섹션 최상위 실제 DOM**에는 `home-first`, `products-faq`처럼 의미가 드러나는 `id`를 직접 명시한다. 공통 Header·Footer처럼 독립된 주요 부모 영역에도 `header`, `footer` 같은 ID를 둔다.
- **[필수]** 그 부모 내부의 자식 UI는 **별도 컴포넌트로 분리되어 있어도 DOM `id`를 기본으로 부여하지 않는다.** Header 내부 `nav`·`li`, 카드·리스트 항목·버튼 등은 부모 ID를 기준으로 찾아가면 된다. 단지 컴포넌트의 최상위 DOM이라는 이유로 ID를 추가하지 않는다.
- **[기본]** 탐색용 부모 ID는 개발자가 소스와 개발자 도구에서 바로 검색할 수 있는 **의미 있는 고정 문자열**을 우선한다. URL(`href`), 라벨, 배열 인덱스를 가공해 자동 생성하거나, 자식마다 `id` Props·데이터 필드를 전달하도록 강제하지 않는다.
- **[필수]** 앵커 링크 대상, `<label htmlFor>`, `aria-labelledby`·`aria-controls` 등 **실제 연결·접근성·동작에 필요한 경우**에는 자식에도 ID를 부여할 수 있다. 그런 경우에만 충돌하지 않는 안정적인 식별자를 사용한다.
- **[필수]** 실제로 부여한 DOM ID는 **동일 문서 안에서 중복되지 않아야 한다.** 부모 섹션을 한 화면에 여러 번 배치한다면 의미가 구분되는 ID를 사용한다.
- **[필수]** React 목록의 `key`는 DOM `id`와 별개의 개념이다. 리스트 항목에 `key`가 필요하다는 이유로 HTML `id`까지 추가하지 않는다.
- **[필수]** Fragment·Provider 등 실제 최상위 DOM이 없는 컴포넌트에 ID용 래퍼를 만들지 않는다. 자식 요소를 찾기 위해 불필요한 DOM도 추가하지 않는다.
- **[필수]** **기존 ID를 삭제하거나 변경할 때**는 CSS ID 선택자·앵커 링크·ARIA 참조·스크립트·테스트 등 사용처를 확인한다. 기능상 실제 의존성이 있는 ID는 무조건 제거하지 않는다.

```tsx
// app/_components/common/header/index.tsx — 부모 영역에만 탐색용 ID 지정
export default function Header() {
  return (
    <header id="header">
      <nav aria-label="주 메뉴">
        <ul>
          <li><a href="/tools">업무 도구</a></li>
        </ul>
      </nav>
    </header>
  );
}
```

하위 항목을 `HeaderNavItem` 컴포넌트로 분리해도 `<li>`에 DOM ID를 새로 만들 필요는 없다. 개발자 도구에서 `#header`로 Header 영역을 찾고 그 아래 요소를 탐색한다.

### 5.1.1 [A05] 기능용 ID와 ARIA 참조 무결성

- **[필수]** 탐색용 ID는 기존처럼 주요 부모에만 기본 부여한다. 단, `aria-controls`, `aria-labelledby`, `aria-describedby`, `htmlFor`, 앵커 `#...` 같은 **기능적 참조**에는 실제 대상 요소의 안정적인 ID가 필요하다.
- **[필수]** 참조를 추가·변경·삭제하거나 관련 컴포넌트 파일을 이동할 때 **참조값과 대상 `id`가 정확히 일치하는지**, 같은 문서에 중복 ID가 없는지 확인한다. 조건부 렌더링·모달·포털 등에서 참조 대상이 노출되는 시점의 접근성도 점검한다.
- **[기본]** 기능적 ID가 필요하지 않은 하위 항목에는 탐색 편의를 위한 ID를 별도로 생성하지 않는다. `aria-controls`와 연결 대상이 불일치하는 상태를 단순 장식으로 취급하지 않는다.
- **[필수]** `React key`·URL·자동 생성 탐색용 ID는 서로 다른 개념이다. 접근성 연결에 필요한 ID는 컴포넌트가 안정적으로 생성·전달하되, 같은 화면의 중복 사용을 고려한다.

### 5.2 시맨틱 HTML·접근성·SEO 우선

- **[필수]** `main`, `section`, `article`, `nav`, `h1`~`h6`, `ul`/`li`, `button`, `a`를 의미에 맞게 사용하고 레이아웃 목적으로는 `div`를 사용한다.
- **[필수]** 동작 실행은 `button`, 위치 이동은 `a` 또는 Next.js `Link`를 사용한다. 클릭 가능한 `div`를 기본 인터랙션으로 사용하지 않는다.
- **[필수]** 적절한 제목 계층, 의미 있는 이미지 `alt`, 폼 `label`, 키보드 이용 가능성, 포커스 표현을 고려한다. ARIA는 필요한 경우에 정확히 사용한다.
- **[필수]** 공개 웹페이지는 검색엔진이 중요한 본문을 이해할 수 있는 HTML 구조와 렌더링 방식을 우선한다.

## 6. 데이터·타입·로직 계층

각 역할의 의미는 유지하고, 그 **안에서 페이지별 / common 범위**를 관리한다.

| 폴더 | 책임 | 페이지 전용 예 | 여러 페이지 공용 예 |
|---|---|---|---|
| `_data` | 정적 데이터 | `_data/home/features.ts` | `_data/common/navigation.ts` |
| `_types` | 여러 파일에서 쓰는 타입 | `_types/about/member.ts` | `_types/common/product.ts` |
| `_utils` | 순수 계산·변환 | `_utils/home/format-score.ts` | `_utils/common/format-currency.ts` |
| `_lib` | 기술·SDK·SEO·인증·환경변수 | `_lib/home/client.ts` | `_lib/common/seo/metadata.ts`, `_lib/common/fonts/paperlogy.ts` |
| `_hooks` | React 재사용 Hook | `_hooks/home/use-home-filter.ts` | `_hooks/common/use-scroll-position.ts` |
| `_services` | 비즈니스 작업·권한 | `_services/about/get-members.ts` | `_services/common/products/get-products.ts` |
| `_schemas` [선택] | 복잡·재사용 검증 | `_schemas/about/contact.ts` | `_schemas/common/auth/signup.ts` |
| `_styles` | Tailwind 진입점·디자인 토큰 | 도구·CSS 목적에 따른 선택 분리 | `_styles/globals.css` (범위 규칙 예외) |

- **[필수]** 새 역할별 코드가 한 페이지에서만 쓰이면 `<역할>/<페이지>/`에 생성한다. 실제 재사용이 발생하면 `<역할>/common/`으로 옮기며 사용처를 함께 수정한다. 단순히 파일이 여러 줄이거나 여러 함수에서 쓰인다는 이유만으로 공통 승격하지 않는다.
- **[필수]** UI 파일에 대량의 정적 반복 콘텐츠를 하드코딩하지 않고 `_data/<페이지>/` 등에 분리한다. 짧은 제목까지 데이터 파일로 옮기지는 않는다.
- **[필수]** 여러 파일에 공유되는 타입은 `_types/<페이지>/` 또는 `_types/common/`에 둔다. 한 컴포넌트 전용 Props는 해당 컴포넌트 파일에 둔다.
- **[필수]** `_data`와 `_types`는 `_ui` 또는 `_components`의 구현에 역으로 의존하지 않는다. 순환 참조를 만들지 않는다.
- **[필수]** `_services`는 비즈니스 흐름·권한을, `_lib`는 기술 연결을 담당한다. 서버 인증·인가와 비밀 정보 보호는 기존 정책대로 유지한다.
- **[기본]** `common/` 안에서 여러 책임이 섞이지 않도록 `seo/`, `auth/`, `products/`처럼 필요할 때 하위 폴더를 둔다.
- **[선택]** `_schemas` 등 아직 필요 없는 폴더는 미리 생성하지 않는다. `_shadcn`, `_styles`, `_fonts`는 각 도구·파일 형식 전용 경로를 유지한다.

## 7. 의존성 및 Import·Export

### 7.1 의존성 방향 — 엄격 적용

| 가져오는 쪽 | 주로 참조 가능한 쪽 | 금지 대표 사례 |
|---|---|---|
| `page.tsx` | 해당 `_ui`, 메타데이터·서비스 등 필요한 하위 역할 | 업무 전체를 진입 파일에 집중 |
| `_ui` | `_components`, `_data`, `_hooks`, `_services`, `_lib`, `_utils`, `_types` | 무관한 다른 페이지 내부 구현 직접 의존 |
| `_components/common` | `common` 범위의 `_data`, `_hooks`, `_utils`, `_types` 및 다른 공용 컴포넌트 | 페이지 전용 `_ui`, `_data/<페이지>`, 기타 페이지 내부 구현에 역방향 의존 |
| `_data` | `_types` | `_ui`, `_components`, Hook 참조 |
| `_types` | 다른 공유 타입 | UI·서비스 런타임 로직 참조 |
| `_utils` | 다른 순수 함수, 공유 타입 | React UI·서비스·인프라 직접 참조 |
| `_lib` | `_utils`, `_types`, 기술 SDK | `_ui`, `_components`, `_hooks` 참조 |
| `_services` | `_lib`, `_utils`, `_types`, 적절한 다른 서비스 | `_ui`, `_components`, `_hooks` 참조 |
| `_hooks` | `_services`, `_lib`, `_utils`, `_types`, 다른 Hook | `_ui` 또는 페이지 조립 코드 참조 |

이 표는 **역할과 관계를 판단하기 위한 기준**이다. 서버 전용 모듈의 클라이언트 import처럼 프레임워크 상 안전하지 않은 참조는 위 표에서 가능해 보이더라도 금지한다. 스키마의 공유/순수 검증 의존성도 같은 원칙을 따른다.

- **[필수]** 순환 참조 금지. 역할 간 의존 방향 외에도 `common`에서 특정 페이지 내부 모듈을 참조하거나 `home`에서 `about`의 전용 모듈을 직접 참조하지 않는다. 공통 책임으로 확인되면 적절한 `<역할>/common/`으로 승격하고 Import를 갱신한다.
- **[필수]** 공유 UI는 가능하면 Props로 필요한 데이터를 전달받고 특정 서비스에 강결합되지 않도록 한다.

### 7.2 Import 경로 — TypeScript/TSX 절대 별칭 통일

- **[필수]** 프로젝트 내부 TypeScript/TSX 모듈 간 Import는 **상대 경로(`./`, `../`)를 사용하지 않고** `@/` 절대 별칭으로 통일한다. 같은 폴더의 UI·타입·유틸도 마찬가지다.
- **[필수]** 프로젝트 루트에 `app/`을 둔 경우 `tsconfig.json`의 `compilerOptions.paths`에 `"@/*": ["./*"]`를 사용한다. `src/app/` 프로젝트에서는 `"@/*": ["./src/*"]`를 사용한다. 기존 프로젝트의 유효한 별칭은 확인 후 유지하며 새 규칙과 충돌하지 않도록 한다.
- **[기본]** `_ui`, `_components`, `_shadcn`마다 별도 별칭을 추가하지 않아도 `@/*` 하나면 충분하다. 추가 별칭은 명확한 필요가 있을 때만 승인한다.
- **[필수]** 타입 전용 Import는 `import type`을 사용한다. TS/TSX 경로 일괄 변경 시 동적 Import와 경로 기반 도구 설정도 함께 확인한다.

```json
{
  "compilerOptions": {
    "paths": { "@/*": ["./*"] }
  }
}
```

```tsx
import First from '@/app/_ui/home/first';
import Header from '@/app/_components/common/header';
import { Button } from '@/app/_shadcn/components/ui/button';
import type { Product } from '@/app/_types/common/product';
```

- **[예외]** `next/font/local`의 `src.path`는 폰트 설정 파일 기준 상대 **파일 경로**를 사용한다(일반 TypeScript Import 구문이 아님). CSS 내부 `@import`와 외부 패키지 Import 역시 각 도구의 경로 해석 규칙을 따른다.
- **[예외]** 외부 도구가 생성·관리하는 파일이나 프레임워크의 제한이 있는 경로는 그 도구의 작동을 우선하며 차이의 이유를 기록한다.

### 7.3 Export 정책

- **[필수]** `_ui`, `_components`의 **대표 React 컴포넌트**는 `export default`를 사용한다.
- **[필수]** `_utils`, `_hooks`, `_lib`, `_services`, `_data`, `_types`의 함수·값·타입은 **Named Export**가 기본이다.
- **[필수]** `page.tsx`, `layout.tsx`, `error.tsx` 등은 Next.js가 요구하는 Export 형식을 우선한다.
- **[기본]** 주 역할이 다른 여러 주요 컴포넌트를 하나의 파일에 넣지 않는다.

### 7.4 `index.ts` 배럴 파일

- **[기본]** 개별 파일 직접 import가 원칙이다.
- **[선택]** 여러 모듈의 명확한 **공개 인터페이스**가 필요할 때만 배럴을 만든다.
- **[필수]** `_ui`의 섹션은 `page.tsx`에서 직접 가져온다. 단일 파일은 `first.tsx`, 관련 파일이 여러 개인 경우는 `first/index.tsx`로 섹션 자체를 구현한다. 후자의 `index.tsx`와 `_components/common/header/index.tsx`는 실제 컴포넌트 구현 파일이지, 재수출 배럴이 아니다. 조립용 배럴은 만들지 않는다.
- **[기본]** `export *`보다 명시적 `export { name } from './file'`을 우선한다.
- **[필수]** 배럴이 순환 참조 또는 서버/클라이언트 경계 혼합을 만들지 않도록 한다.

## 8. 네이밍 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| 폴더·파일 | `kebab-case` | `filter-panel.tsx` |
| 섹션·UI 파일 | 해당 역할을 드러내는 이름 | `first.tsx`, `hero.tsx`, `faq.tsx`, `card.tsx` |
| 같은 폴더의 여러 유사 역할 | 필요한 경우 이름 구체화 | `featured-card.tsx` |
| React 컴포넌트 | 의미 있는 `PascalCase` | `First`, `ProductsFaq`, `Header` |
| 일반 함수 | 동사 중심 `camelCase` | `getProducts`, `formatCurrency` |
| 변수·지역 const | `camelCase` | `selectedProduct` |
| 타입·인터페이스·Enum | `PascalCase` | `Product`, `ProductStatus` |
| Props 타입 | 컴포넌트명 + `Props` | `ProductCardProps` |
| Custom Hook | `use` + `PascalCase` | `useProductFilter` |
| 이벤트 핸들러 | `handle` + 동작 | `handleSubmit` |
| 이벤트 Props | `on` + 동작 | `onSubmit` |
| Boolean | `is`/`has`/`can` 등 상태 의미 | `isLoading`, `hasError` |
| 모듈 수준 고정 설정 상수 | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| 일반 지역 상수 | `camelCase` | `visibleProducts` |
| API 오류 코드 | `UPPER_SNAKE_CASE` | `PRODUCT_NOT_FOUND` |
| DOM ID | 주요 부모 영역에 의미 있는 `kebab-case` | `home-first`, `products-faq`, `header` |

프레임워크가 지정한 `page.tsx`, `layout.tsx`, `route.ts`, `loading.tsx`, `error.tsx`, `not-found.tsx` 등은 예외가 아니라 프레임워크 표준 파일명이다.

## 9. React·Next.js 데이터 흐름과 상태

### 9.1 Server/Client 경계 (Next.js 전용)

- **[필수]** Server Component를 기본으로 한다.
- **[필수]** 상태·이벤트 핸들러·브라우저 API 등 클라이언트 실행이 필요한 **최소 범위**에만 `'use client'`를 선언한다.
- **[기본]** `page.tsx`와 `_ui`의 독립 섹션(`first.tsx`, `faq.tsx` 등)은 특별한 사유가 없으면 Server Component로 유지하고 상호작용 영역만 별도 Client 컴포넌트로 분리한다.
- **[필수]** Client 경계가 import한 코드 전체의 클라이언트 의존성에 영향을 줄 수 있음을 고려한다. 서버 전용 코드와 비밀 정보를 Client에 포함하지 않는다.
- **[필수]** Server → Client Props는 해당 프레임워크에서 허용되는 직렬화 조건을 준수한다. 서버 작업은 적절한 서버 경계에서 실행한다.

### 9.1.1 [A11] Client 경계 크기 결정

- **[필수]** 라우트 `page.tsx`와 정적 콘텐츠/메타데이터는 가능한 한 Server Component로 두고, **입력·검색·필터·다이얼로그 등 실제 상호작용하는 부분**을 Client Component로 분리한다. Client가 필요하다는 이유만으로 페이지 전체에 무조건 `'use client'`를 추가하지 않는다.
- **[기본]** 상호작용 상태가 한 화면을 긴밀하게 제어한다면 해당 화면을 Client 경계로 묶는 것이 더 단순할 수 있다. **더 작은 파일 개수 자체를 목표로 억지 분리하지 않고**, 서버 전용 정보가 Client에 번들링되지 않도록 선택한다.
- **[필수]** Client 모듈의 정적 Import 경계를 검토하여 서버 전용 서비스·환경변수·비밀 정보를 포함하지 않는다. Server → Client로 전달하는 Props 직렬화와 서버에서 렌더링할 콘텐츠의 경계를 확인한다.
- **[기본]** 공용 헤더·애니메이션·필터 컴포넌트가 Client일 때 해당 경계가 확장되는 범위를 확인하고, 상호작용하지 않는 형제 콘텐츠는 가능한 한 서버에 남긴다.

### 9.2 Props·공유 상태

- **[기본]** 데이터는 상위 → 하위로 **명시적 Props**, 사용자 이벤트는 하위 → 상위 **콜백 Props**로 전달한다.
- **[기본]** 상태는 **실제 사용하는 가장 작은 범위**가 소유한다. 두 컴포넌트가 공유해야 할 때 가장 가까운 공통 상위로 끌어올린다.
- **[선택]** 여러 계층의 과도한 Props Drilling 또는 복잡한 페이지·전역 공유가 실제 생길 때 Context / 전역 상태 도구를 도입한다.
- **[필수]** Custom Hook을 여러 곳에서 호출한다고 공유 상태가 자동 생성되는 것은 아니라는 점을 구분한다.

### 9.3 상태 종류별 Source of Truth

| 상태 | 기준값과 저장 위치 |
|---|---|
| 일시적 UI 상태 | 가까운 React 로컬 상태 |
| URL로 공유·복원할 탐색 상태 | URL Path / Search Params |
| 서버의 영속 데이터 | 서버·데이터베이스 및 그 데이터의 조회 캐시 |
| 파생 값 | 기존 상태로부터 계산, 불필요한 중복 저장 배제 |

- **[필수]** URL과 React 상태, 전역 Store에 동일한 값을 무조건 복사하지 않는다.
- **[기본]** 서버 데이터와 클라이언트 UI 상태를 다른 생명주기로 취급한다.

### 9.4 [A03] UI·Hook·Service·Utils의 책임 경계

| 계층 | 주 책임 | 기본적으로 하지 않을 일 |
|---|---|---|
| `_ui`, `_components/common` | 화면 표현·접근성·사용자 이벤트 전달·최소한의 로컬 상태 | 외부 API 요청 상세나 복잡한 업무 처리의 중복 구현 |
| `_hooks/<페이지 또는 common>` | React 상태·이펙트·브라우저 상호작용·여러 UI 간 공통 사용자 흐름 조정 | 서버 비밀키/DB 직접 접근, 순수 계산만을 위해 무조건 Hook 생성 |
| `_services/<페이지 또는 common>` | 업무 동작·데이터 요청 흐름·서버 측 권한 판단과 외부 연동 호출의 조합 | JSX 렌더링·React Hook 호출·UI 상태 직접 소유 |
| `_utils/<페이지 또는 common>` | 입력값을 받아 값을 반환하는 순수 계산·검증·포맷 | React 상태, 브라우저 저장소, 네트워크·DB 접근 |
| `_lib/<페이지 또는 common>` | 기술 SDK·HTTP 클라이언트·환경변수·브라우저 기술 래퍼 | 페이지 UI와 비즈니스 정책을 한곳에 혼합 |

- **[기본]** 컴포넌트 안에서 끝나는 단순 상태·핸들러는 그 컴포넌트에 남긴다. **중복 또는 복잡성이 실제 있을 때에만** Hook·Service로 분리하고 불필요한 파일·폴더를 미리 만들지 않는다.
- **[필수]** 재사용하는 입력 검증·기간 계산·표시 포맷은 필요에 따라 순수 `_utils`로 추출한다. 같은 조건을 UI와 서버가 함께 검증하더라도 **서버는 클라이언트 검증만 신뢰하지 않는다.**
- **[필수]** 컴포넌트·Hook의 Client 경계와 Service·Lib의 서버 전용 모듈 경계를 분리한다. 서버 전용 업무 함수가 Client 번들에 유입되지 않도록 진입점을 구분한다.
- **[기본]** 같은 기능의 파일들이 여러 역할 폴더에 흩어져도 `<페이지>/` 또는 `common/<기능>/` 소유 범위가 일관되면 정상이다. 억지로 단일 거대 파일로 합치지 않는다.

## 10. 캐싱·갱신·실패·상태 UI

### 10.1 서버 데이터 정책

- **[필수]** 캐시는 공개 여부·민감도·최신성·변경 빈도에 맞춰 **데이터별로 선택**한다.
- **[기본]** 변경이 적은 공개 콘텐츠는 캐시 활용, 사용자별 민감 데이터나 결제·재고 등 중요한 정보는 최신성·재확인을 우선한다.
- **[필수]** Mutation 성공 후 **관련된 캐시와 화면만** 무효화·재검증한다.
- **[필수]** 조회 실패·변경 실패를 구분하고, 필요한 사용자 안내·상태 복원·안전한 재시도 경로를 제공한다.
- **[필수]** 재시도는 멱등성과 중복 실행 위험을 검토한다.
- **[기본]** 특정 버전의 Next.js 캐시 API를 범용 규칙으로 고정하지 않고 프로젝트 버전/설정에 맞춰 구현한다.

### 10.2 로딩·오류·빈 데이터

```text
(page)/products/
├── page.tsx
├── loading.tsx           # 필요할 때: 라우트 로딩 진입점
├── error.tsx             # 필요할 때: 라우트 Error Boundary (Client)
└── not-found.tsx         # 필요할 때: 404 UI

_ui/products/list/
├── index.tsx             # 목록 섹션 구현 및 page.tsx 조립 대상
├── loading.tsx           # 필요할 때: 섹션 전용 표시 UI
├── error.tsx             # 필요할 때: 섹션 오류 메시지 UI
└── empty.tsx             # 필요할 때: 결과가 0개인 상태
```

- **[필수]** 라우트 범위의 오류·로딩은 프레임워크의 특수 파일을 적절히 사용한다.
- **[기본]** 특정 섹션에만 필요한 loading·error·empty 등은 `_ui/<페이지>/<섹션>/`에 두고, 그 섹션의 `index.tsx`에서 사용한다. 섹션이 단일 파일일 때에는 무조건 상태 UI 파일을 생성하지 않는다.
- **[필수]** `_ui/.../error.tsx`는 **파일명만으로 자동 Error Boundary가 되지 않는다.** 필요하면 실제 경계를 별도로 구성한다.
- **[필수]** 정상 조회 결과 0건인 `Empty`와 없는 리소스의 `404`를 구별한다.
- **[기본]** 한 페이지 전용 Spinner·ErrorMessage는 `_ui/<페이지>/`, 여러 페이지에서 실제 공유하면 `_components/common/`으로 승격한다.

## 11. Tailwind 및 CSS 작성 규칙

### 11.1 기본 스타일링 전략

- **[필수]** Tailwind CSS를 기본 스타일링 수단으로 사용한다.
- **[선택]** 복잡한 선택자·애니메이션 등 Tailwind만으로 관리하기 불편한 스타일은 CSS Modules 등으로 보완한다.
- **[필수]** 개인 규칙에 맞는 클래스 순서와 줄바꿈 방식을 유지한다. 외부 자동 정렬 도구가 이를 무조건 바꾸게 두지 않는다.
- **[기본]** DOM `id`는 식별·연결 용도이고 CSS 스타일은 클래스 중심으로 관리한다.

### 11.2 확정한 12개 클래스 그룹 — **순서 고정**

| 순서 | 그룹 | 그룹 내부 우선순위 |
|---|---|---|
| **01** | **Position / Layer** | `relative`·`absolute` 등 위치 방식 → `z-*` → `left-*` → `right-*` → `top-*` → `bottom-*` |
| **02** | **Margin** | `m-*` → `mx-*` → `my-*` → `ml-*` → `mr-*` → `mt-*` → `mb-*` |
| **03** | **Width / Height / Size** | `max-w-*` → `max-h-*` → `w-*` → `h-*` |
| **04** | **Padding** | `p-*` → `px-*` → `py-*` → `pl-*` → `pr-*` → `pt-*` → `pb-*` |
| **05** | **Display / Layout** | `block`·`hidden`·`flex`·`grid` → 방향·열 수 등 레이아웃 제어 |
| **06** | **Alignment / Gap** | `justify-*` → `items-*` → `gap-*` (그 외 정렬·간격은 인접 배치) |
| **07** | **Rounded** | `rounded-*` |
| **08** | **Overflow** | `overflow-*` |
| **09** | **Border / Ring** | `border-*` → `ring-*` |
| **10** | **Background** | `bg-*` |
| **11** | **Typography** | **`break-*` → `font-*`(weight) → `text-*`(size) → `leading-*` → `tracking-*` → `text-*`(align) → `text-*`(color)** |
| **12** | **Effects / Interaction** | `shadow-*`, `opacity-*`, `transition-*`, `cursor-*` 등 |

> **중요:** 이는 Tailwind의 기본 정렬이 아니라 **개발자가 직접 확정한 개인 정렬 규칙**이다. `font-*`가 폰트 패밀리를 뜻하거나 `text-*`가 크기·정렬·색상을 뜻하는 경우, 의미를 판별해 알맞은 위치에 둔다. 위에서 명시하지 않은 `min-w`, `min-h`, `inset`, transform 등은 성격이 가장 가까운 그룹에 배치하되, 새로운 세부 순서를 이미 확정한 것처럼 주장하지 않는다.

**Margin / Padding 세부 규칙:** 전체값(`m-*`, `p-*`)이 있다면 먼저, **가로(`mx`, `px`) → 세로(`my`, `py`) → 개별 left → right → top → bottom** 순이다. 동일 속성을 불필요하게 덮어쓰는 중복 클래스는 지양한다.

**Typography 세부 규칙:** `break → font-weight → font-size → line-height → letter-spacing → text-align → font-color` 순서가 **최신 확정안**이다. 과거의 `tracking → leading → font` 순서는 **폐기**한다.

### 11.3 줄바꿈·Variant·템플릿 리터럴

- **[필수]** `className="..."`보다 **``className={`...`}``** 를 우선 사용한다.
- **[필수]** 접두사가 없는 **기본 모바일 클래스는 한 줄**로 연속 작성한다. 기본 클래스의 중간에서 그룹마다 개행하지 않는다.
- **[필수]** **`before:`는 새 줄, `after:`는 별도의 새 줄**에 작성한다.
- **[필수]** **`hover:`, `focus:`, `active:` 등 상태 종류별로 각각 새 줄**에 작성한다. `focus-visible`, `disabled` 등도 같은 취지로 처리한다.
- **[필수]** **`sm:`, `md:`, `lg:`, `xl:`, `2xl:` 등 반응형은 브레이크포인트별 새 줄**에 작성한다. 기본 모바일 → 작은 화면 → 큰 화면 순이다.
- **[필수]** **각 줄 내부에도 12단계 정렬 순서**를 적용한다. 혼합 Variant는 해당 기능의 관련 줄에 가까이 두고 가독성을 유지한다.
- **[기본]** 기존 컴포넌트의 클래스 정렬만 수정할 때 디자인 값이나 동작은 임의로 변경하지 않는다.

```tsx
// 순서 예시: 기본(모바일) / before / after / hover / focus / active / md / xl
<section
  id="products-hero"
  className={`relative z-10 mx-auto my-5 max-w-6xl w-full px-5 py-8 flex flex-col justify-center items-center gap-4 rounded-xl overflow-hidden border border-gray-200 bg-white break-keep font-semibold text-xl leading-7 tracking-tight text-center text-primary shadow-sm transition-colors
    before:absolute before:left-0 before:bottom-0 before:w-full before:h-px before:bg-gray-200
    after:absolute after:right-0 after:top-0 after:w-px after:h-full after:bg-gray-200
    hover:bg-gray-50
    focus-visible:ring-2 focus-visible:ring-primary
    active:opacity-90
    md:my-8 md:px-8 md:py-10 md:gap-6 md:text-2xl
    xl:my-12 xl:max-w-7xl xl:px-12 xl:py-16 xl:gap-8 xl:text-4xl`}
>
  <h2>상품 안내</h2>
</section>
```

> 예시는 그룹 순서와 개행법을 나타내기 위한 것이며 모든 페이지에 위 Tailwind 속성을 넣어야 한다는 뜻은 아니다.

### 11.4 조건부 클래스 및 Variant

- **[기본]** 간단한 조건부 스타일은 기존 ``className={`...`}`` 내부에서 직접 처리한다.
- **[선택]** 조건이 많아져 읽기 어려울 때만 `cn()` 헬퍼와 필요한 충돌 해결을 도입한다.
- **[선택]** 반복해서 사용하는 복잡한 Variant는 별도 스타일 구조 또는 CVA 같은 도구를 검토한다.
- **[필수]** 조건부 클래스가 추가되어도 의미적 그룹 순서·Variant별 개행을 최대한 유지한다.
- **[필수]** Prettier Tailwind 자동 정렬 플러그인이 개인 그룹 순서를 재배열하는 경우 적용하지 않거나 호환되는 대안을 사용한다.

## 12. 디자인 토큰과 전역 스타일

### 12.1 전역 CSS와 디자인 토큰 배치

- **[기본]** 글로벌 Tailwind 진입점은 `app/_styles/globals.css`에 둔다. `app/globals.css`를 기본 경로로 강제하지 않는다. `src/app` 프로젝트라면 `src/app/_styles/globals.css`에 둔다.
- **[필수]** 현재 앱을 감싸는 **Root Layout**에서 이 CSS를 가져온다. 루트 레이아웃이 `app/(page)/layout.tsx`에 있는 프로젝트도 그 파일에서 Import한다. 이미 다른 Root Layout이 있다면 중복 생성하지 않는다.

```tsx
// app/(page)/layout.tsx — Route Group이 Root Layout인 프로젝트의 예
import type { ReactNode } from 'react';
import '@/app/_styles/globals.css';
import Header from '@/app/_components/common/header';
import Footer from '@/app/_components/common/footer';

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="ko">
      <body><Header /><main>{children}</main><Footer /></body>
    </html>
  );
}
```

- **[필수]** shadcn을 설치한 프로젝트는 루트 `components.json`의 `tailwind.css`를 `app/_styles/globals.css`로 함께 수정한다. 그렇지 않으면 shadcn CLI가 옛 경로를 수정하거나 잘못된 CSS를 참조할 수 있다.
- **[기본]** Tailwind 기본값을 우선 활용하고 디자인 시스템의 기본 토큰은 `_styles/globals.css`에 모은다. 실제로 복잡해지면 `_styles/colors.css`, `_styles/typography.css` 등으로 선택 분리한다.
- **[선택]** 반복되는 프로젝트 특수값은 커스텀 토큰으로 확장하고, 일회성 값은 적절한 Tailwind 임의값을 활용할 수 있다.
- **[필수]** 기존 프로젝트에 확립된 디자인 토큰·색상·다크 모드가 있다면 파일 이동 중에도 그대로 보존한다. CSS 파일 경로만 바꾸기 위해 스타일을 재설계하지 않는다.
- **[선택]** 로컬 폰트를 사용하는 프로젝트에서만 실제 폰트 리소스(`.woff`, `.woff2` 등)를 `app/_fonts/<font-name>/`에, 폰트 설정 파일을 `app/_lib/common/fonts/<font-name>.ts`에 분리한다. 사용하지 않으면 폰트 관련 폴더·설정을 생성하지 않는다.
- **[필수 — 로컬 폰트 사용 시]** 폰트 설정은 `next/font/local` 등으로 정의하고 Named Export를 사용한다. TypeScript/TSX 파일은 `@/app/_lib/common/fonts/<font-name>`처럼 절대 별칭으로 Import하며, `index.ts` 배럴 파일은 실제 필요할 때만 추가한다.
- **[예외]** `next/font/local`의 `src.path`는 폰트를 정의한 `.ts` 파일의 위치에 상대적인 파일 경로다. 예를 들어 `app/_lib/common/fonts/paperlogy.ts`에서 `app/_fonts/paperlogy/400.woff2`를 가리킬 때는 `../../../_fonts/paperlogy/400.woff2`를 사용한다. 변경 시 모든 굵기, `variable`, `display`, `preload` 등의 기존 설정을 유지하고 Layout의 Import 및 CSS 변수 참조를 확인한다.

### 12.2 색상 3계층 병행

1. **의미 기반 토큰:** 주요 역할에 `primary`, `surface`, `border-default` 등 사용 (`bg-primary`, `text-primary`).
2. **Tailwind 기본 팔레트:** `blue-50`~`blue-950`, `gray-200` 등 기본 제공값 직접 사용 가능. 필요 시 개별 토큰 재정의 가능.
3. **브랜드 팔레트:** `ooo-blue-500`처럼 실제 회사·브랜드 식별자를 접두사로 사용한 고유 색상 등록 가능. 여기서 `ooo`는 **예시 자리표시자**다.

```css
/* app/_styles/globals.css — Tailwind CSS v4 예시 (src/app 사용 시 src/ 접두사 추가) */
@import "tailwindcss";

@theme {
  --color-ooo-blue-500: #155e75;
  --color-ooo-blue-700: #164e63;
  /* 필요할 때만 기존 팔레트를 재정의한다. */
  /* --color-blue-500: #2563eb; */
}

@theme inline {
  --color-primary: var(--color-ooo-blue-500);
  --color-primary-strong: var(--color-ooo-blue-700);
}
```

실제 프로젝트명·색상값은 프로젝트별로 지정한다. 임의로 회사명이나 색상값을 확정하지 않는다.

## 13. SEO 중앙 관리

### 13.1 목표와 적용 범위

- **[필수]** 공개 콘텐츠는 SEO를 처음부터 고려한다. **검색 노출 순위를 보장한다는 뜻은 아니다.**
- **[필수]** 의미 있는 HTML, 대표 제목 `h1`과 논리적 `h2` 이하 구조, 고유 메타 Title/Description, 의미 있는 링크 텍스트, 이미지 `alt`, 성능과 색인 가능성을 검토한다.
- **[기본]** 중요한 콘텐츠는 서버가 렌더링 또는 사전 렌더링해 검색엔진이 읽기 쉬운 형태로 제공한다.
- **[필수]** 비공개·관리자·인증 전용 페이지의 색인 여부는 공개 페이지와 별도 정책으로 관리한다.
- **[선택]** 적절한 Canonical, Open Graph, Sitemap, Robots, 구조화 데이터는 실제 페이지 특성에 맞춰 사용한다.

### 13.2 SEO는 `_lib/common/seo`에서 중앙 관리, 페이지는 적용 책임

```text
_lib/common/seo/
├── config.ts                  # 사이트 URL, 이름, 대표 이미지 등
├── metadata.ts                # 공통 Metadata 생성 함수
├── pages.ts                   # 정적 페이지별 SEO 설정
└── structured-data/          # 실제 여러 종류가 필요해진 경우에만
    ├── organization.ts
    └── product.ts

(page)/products/page.tsx      # 자신에게 해당하는 설정 적용
app/layout.tsx               # 사이트 공통 메타데이터
app/sitemap.ts               # 프레임워크 진입점 (필요 시)
app/robots.ts                # 프레임워크 진입점 (필요 시)
```

- **[필수]** 공통 메타데이터 설정·생성 로직은 `_lib/common/seo`에 중앙 관리한다.
- **[필수]** 각 페이지에서 해당 SEO 설정을 **import·적용**한다. Next.js의 `metadata` 또는 `generateMetadata`를 내보내는 진입점은 프레임워크가 요구하는 위치에 유지한다.
- **[기본]** 동적 상품·게시글 등은 실제 콘텐츠를 바탕으로 메타데이터를 생성한다. 모든 동적 항목을 `pages.ts`에 미리 등록하지 않는다.
- **[필수]** JSON-LD 구조화 데이터의 **생성 함수는 `_lib/common/seo`에 공통 관리**, 필요한 페이지에만 적용한다. 표시된 실제 내용과 일치하는 데이터만 넣는다.
- **[필수]** JSON-LD 출력은 안전하게 직렬화하고 사용자 입력을 스크립트에 무검증으로 삽입하지 않는다.
- **[필수]** 본문용 정적 데이터는 `_data/<페이지>/`에, 섹션 및 페이지 전용 하위 UI는 `_ui/<페이지>/`에 둔다. 여러 페이지 공통 SEO 설정·생성 로직은 `_lib/common/seo`에 둔다.

```tsx
// app/(page)/products/page.tsx — 페이지가 섹션을 직접 조립
import ProductsHero from '@/app/_ui/products/hero';
import ProductsList from '@/app/_ui/products/list';
import { createMetadata } from '@/app/_lib/common/seo/metadata';
import { SEO_PAGES } from '@/app/_lib/common/seo/pages';

export const metadata = createMetadata(SEO_PAGES.products);

export default function ProductsPage() {
  return (
    <>
      <ProductsHero />
      <ProductsList />
    </>
  );
}
```

### 13.3 [A06] 실제 라우트·공개 상태와 SEO 설정의 동기화

- **[필수]** `page.tsx`·동적 라우트 등 **실제 존재하는 페이지**를 기준으로 내비게이션·Footer·본문 링크·SEO 설정·`sitemap.ts`·`robots.ts`·Canonical·리디렉션을 함께 점검한다. 준비 중이거나 존재하지 않는 URL을 공개 Sitemap에 자동 등록하지 않는다.
- **[필수]** 각 페이지의 공개/비공개/색인 대상 여부를 확인하여 `metadata`/`generateMetadata`, `robots`, Sitemap의 노출 범위를 일관되게 관리한다. 페이지 공개 전이라면 공개된 것으로 가정해 SEO 설정을 강제로 전환하지 않는다.
- **[필수]** 리디렉션이 있는 경로는 목적지의 실제 존재 여부를 확인하고, Sitemap·Canonical에는 의도한 대표 URL을 사용한다. 링크 대상이 아직 미구현이면 적절한 실제 경로를 확인하거나 구현 전까지 노출 정책을 결정한다.
- **[기본]** `robots.txt`의 크롤링 차단과 HTML의 `noindex`는 동일한 수단이 아님을 구분하고, 공개 시점/검색 노출 정책에 따라 선택한다. Sitemap 등록만으로 색인 가능성이 보장된다고 판단하지 않는다.
- **[필수]** 라우트 신설·삭제·이름 변경·공개 상태 변경이 발생하면 관련 SEO 및 링크 설정을 함께 검토한다. **본문 사실성·요금·후기 점수의 검증 정책을 새로 확정하는 항목은 아니다.**

## 14. 입력 검증·API·인증·환경변수

### 14.1 입력 검증

- **[필수]** 신뢰할 수 없는 입력은 **서버에서 검증**한다. 클라이언트 검증만으로 통과시키지 않는다.
- **[기본]** 간단한 입력은 HTML 기본 검증과 필요한 순수 함수로 처리한다.
- **[선택]** 복잡하거나 반복되는 검증은 Zod 등 스키마 및 `_schemas`로 분리한다. 단순 검증을 위해 미리 스키마 폴더를 만들지 않는다.
- **[기본]** 범용 검증 함수는 `_utils/validation` 등에서 관리한다.
- **[기본]** 스키마로부터 타입을 추론할 수 있으면 불필요하게 동일 타입을 중복 선언하지 않는다.

### 14.2 API 요청·응답

- **[필수]** Next.js API 엔드포인트는 `(api)/api/.../route.ts`로 구분한다.
- **[필수]** API 진입점에서 입력 검증·인증 호출·응답 구성을 하되 업무 로직은 `_services`를 사용한다.
- **[필수]** **성공 JSON 형태는 목적에 따라 유연하게**, **오류 JSON 형식은 표준화**한다.

**성공 예시 — HTTP 200 OK**

```json
{
  "products": [{ "id": 1, "name": "상품 A" }],
  "total": 1
}
```

**실패 예시 — HTTP 404 Not Found**

```json
{
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "상품을 찾을 수 없습니다."
  }
}
```

- **[필수]** 성공/실패에 적절한 HTTP 상태(`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `500` 등)를 사용한다. `204`에는 JSON 본문을 강제하지 않는다.
- **[필수]** 오류 코드는 일관된 `UPPER_SNAKE_CASE`; 내부 스택·토큰·민감한 정보를 응답하지 않는다.
- **[필수]** 이 **HTTP 응답 계약을 내부 서비스 함수나 Server Action 반환값에 무조건 강제하지 않는다.**

### 14.3 인증·인가 및 서버 경계

- **[필수]** 로그인·세션·인증 SDK 연동은 `_lib/common/auth` 등 공통 기술 계층에서 관리한다.
- **[필수]** 기능·리소스별 **실제 권한 검사**는 해당 `_services`에서 수행한다. 공통 권한 함수가 실제로 필요해지면 공통화한다.
- **[필수]** UI에서 버튼을 숨겼다는 이유로 서버 인증·인가를 생략하지 않는다. API, Server Action 등 외부 호출 경계를 독립적으로 보호한다.
- **[선택]** 역할 정책이 복잡해질 때 중앙 권한 정책 모듈로 확장할 수 있으나 처음부터 강제하지 않는다.

### 14.4 환경변수

```text
.env.example               # 키 이름과 안전한 예시; 저장소 포함 가능
.env.local                 # 실제 로컬 비밀값; 저장소 제외
_lib/common/env/
├── server.ts              # 서버 전용 환경변수 접근
└── public.ts              # 공개 가능한 설정 (필요 시 분리)
```

- **[필수]** 비밀키·DB 접속정보는 서버 전용으로 보관하고 클라이언트·로그·Git에 노출하지 않는다.
- **[필수]** `NEXT_PUBLIC_`는 공개 가능한 값에만 사용한다. 클라이언트 번들에 포함될 수 있음을 고려한다.
- **[기본]** 환경변수 접근을 `_lib/common/env`에서 중앙 관리하며 필수값 누락 등을 검증한다. 프로젝트가 아주 단순할 때 불필요한 다중 파일을 강제하지 않는다.
- **[선택]** 검증할 설정이 복잡해지면 Zod 등 스키마를 도입한다. `server-only` 등 서버 전용 경계 표시를 사용해 잘못된 클라이언트 import를 예방한다.

### 14.5 [A04] 외부 서비스 연동 계층과 서버 경계

- **[필수]** API Route·Server Action 등 프레임워크 진입점은 요청 수신, 입력 검증, 적절한 응답/오류 처리와 인증 경계를 담당한다. 업무 규칙·권한 판단은 `_services/<범위>/<기능>/`에, SDK/HTTP 상세 연결과 비밀 설정은 `_lib/<범위>/<제공자 또는 기능>/`에 분리한다.
- **[필수]** 외부 제공자(Notion 등)의 API/SDK 구현과 제공자 독립적인 업무 흐름을 가능한 한 분리한다. 외부 API가 필요한 경우 서버 측 Service → Lib 순서로 호출하고, Client에서 서버 비밀키나 권한 있는 SDK를 직접 사용하지 않는다.
- **[필수]** 비밀값을 사용하는 모듈은 서버 전용으로 유지한다. Next.js 환경에서는 `server-only` 등으로 경계를 표시할 수 있으며, 실제 Import 그래프가 Client까지 전달되지 않도록 검토한다.
- **[필수]** 외부 API 오류는 내부 자격 증명·개인정보·원문 요청/응답을 사용자에게 노출하지 않고 안전한 오류 형태로 변환한다. 서버 기록 역시 꼭 필요한 진단 정보만 남긴다.
- **[기본]** 실제 서비스가 하나뿐인데 추후 제공자 교체 가능성만으로 추상 인터페이스나 다층 래퍼를 늘리지 않는다. 사용 범위에 맞춰 페이지 전용/공통 소유를 결정한다.

### 14.6 [A08] 개인정보·공개 변경 API의 최소 보호 기준

- **[필수]** 이름·연락처·예약 내용 등 개인정보를 수집/전송/저장할 때 **처리 목적과 꼭 필요한 데이터만** 사용하고 저장 위치·접근 주체·보존 및 삭제 기준을 확인한다. 구체 보존 기간을 확인하지 않은 채 임의의 일수를 확정하지 않는다.
- **[필수]** `localStorage`·`sessionStorage` 등 브라우저 저장소에 개인정보를 두는 경우 저장 필요성과 노출 범위를 검토하고, 필요 없어지면 지우거나 더 좁은 범위로 제한한다. 클라이언트 저장소를 보안 저장소로 간주하지 않는다.
- **[필수]** 공개 POST/Mutation API는 서버에서 입력 형식·크기·업무 유효성을 재검증한다. 권한이 필요한 리소스는 해당 Service에서 인가하며, 요청의 브라우저 헤더나 클라이언트에서 숨긴 버튼만으로 요청자의 신뢰를 판단하지 않는다.
- **[필수]** 공개 변경 API를 배포할 때 중복 제출·자동화 요청·남용으로 인한 피해 가능성을 검토하고, 위험에 맞는 보호 방법(예: 요청 제한, 중복 방지, 봇 방어)을 선택한다. **특정 제품, 고정 임계값, 구현 방식은 프로젝트 검토 없이 강제하지 않는다.**
- **[필수]** 요청·응답·오류 로그·외부 서비스 오류 진단에 개인정보와 비밀키가 불필요하게 포함되지 않도록 한다. 클라이언트에는 내부 오류 상세 대신 일관된 안전한 메시지를 보낸다.
- **[참고]** 이 항목은 개인정보와 공개 API의 **기본 적용 원칙**만 확정한다. 별도 위협 모델, 감사 로그 체계, 속도 제한 수치·도구 및 자동 보안 검사는 기존 **보류** 상태를 유지한다.

## 15. ChatGPT 코드 변경 계약

### 15.1 작업 전에 할 일 — 필수

1. 요청과 관련된 파일·인접 기능·실제 공통 컴포넌트를 먼저 확인한다.
2. 이 문서의 디렉터리 책임·의존성·Server/Client·Export·ID·Tailwind·SEO 규칙을 점검한다.
3. 기존 코드의 역할·동작·스타일을 보존하면서 수정 대상을 결정한다.
4. 애매한 디자인 좌표·비즈니스 정책·존재하지 않는 라우트·민감 설정을 **추측해 확정하지 않는다.** 필요한 경우 미구현 영역은 표시하고 제안한다.

### 15.2 변경 권한 — 마무리 인터뷰 1/3 확정

- **[필수]** 요청을 해결하고 **이미 확정된 규칙을 지키는 데 필요한 관련 코드**는 적극 개선할 수 있다. 예: 섹션 분리, 잘못된 참조 수정, 역할별 파일 이동, 중복 관련 코드 공통화.
- **[필수]** 기존 규칙 **밖의 새로운 설계 방법, 추가 라이브러리, 큰 구조 개편, 요청과 무관한 리팩토링**은 먼저 **제안**한다. 승인 없이 시행하지 않는다.
- **[필수]** 기존 동작·디자인·API 계약·SEO·DOM ID를 의도하지 않게 변경하지 않는다.
- **[기본]** 규칙을 준수하는 과정에서 영향을 받은 import·타입·Props·호출부는 필요한 범위에서 함께 수정한다.

### 15.3 신규 기능 — 마무리 인터뷰 2/3 확정

1. 기존 폴더 구조·재사용 컴포넌트를 먼저 확인한다.
2. 각 `page.tsx`에서 `_ui/<페이지>/<섹션명>.tsx`를 직접 Import하여 조립한다. `overview.tsx`와 `section.tsx`를 자동 생성하지 않는다.
3. 섹션이 단일 파일이면 `_ui/<페이지>/<섹션>.tsx`를 유지한다. 해당 섹션에 관련 하위 UI·상태 UI 파일이 생기면 `_ui/<페이지>/<섹션>/index.tsx`로 옮기고 관련 파일도 그 폴더에 둔다. `<섹션>.tsx`와 `<섹션>/`를 병행하지 않는다.
4. 정적 데이터·공유 타입·서비스·순수 함수 등도 역할에 맞게 `_data/<페이지>`, `_types/<페이지>`, `_services/<페이지>`, `_utils/<페이지>` 등에 배치한다.
5. 여러 페이지 또는 공통 레이아웃에서 실제로 재사용되면 해당 역할 폴더의 `common/`으로 승격하고 모든 호출부·Import를 수정한다.
6. 공통 계층이 페이지 내부 구현에 의존하거나 순환 참조하지 않도록 한다.

### 15.4 검증 및 결과 보고 — 마무리 인터뷰 3/3 **B안 확정**

**검증 순서(작업 영향 범위에 따라 수행):**

1. 아키텍처 준수 확인(책임 위치, ID, 의존성, Export, Server/Client, Tailwind 규칙, 공개 페이지 SEO).
2. TypeScript 타입 검사(프로젝트에 구성된 명령을 우선 사용).
3. ESLint 또는 프로젝트 린터 확인.
4. 관련 테스트가 이미 있으면 실행.
5. 필요하거나 영향이 큰 수정이면 Next.js 프로덕션 빌드 등 수행.

**[필수]** 실행할 수 없었거나 실제 실행하지 않은 검사는 **'미실행' 또는 '검증 불가'로 정확하게 기록**한다. 도구·환경이 없는데 통과라고 주장하지 않는다. 검증 실패 시 원인과 범위를 보고한다.

**완료 보고 형식:**

```text
[작업 요약]
- 요청한 기능과 실제 수행 내용

[변경 파일]
- 신규 / 수정 / 삭제 경로별 목록

[아키텍처 적용]
- 분리·승격·의존성·ID·스타일·SEO 등 중요 판단

[검증 결과]
- TypeScript: 통과 / 실패 / 미실행
- ESLint: 통과 / 실패 / 미실행
- 관련 테스트: 통과 / 실패 / 미실행 / 해당 없음
- Build: 통과 / 실패 / 미실행

[남은 위험·미확정 사항]
- 구현하지 않았거나 확인할 수 없는 사항

[추가 개선 제안]
- 기존 규칙을 넘어서는 개선은 시행하지 않고 제안
```

### 15.5 [A12] 코드와 문서의 최신성 관리

- **[필수]** 현재 구조를 판단할 때 **실제 소스 파일과 설정, 최신 커밋**을 우선 확인한다. 프로젝트 문서가 소스와 다르면 과거 문서의 내용만으로 파일 이동·규칙 변경을 결정하지 않는다.
- **[필수]** 경로·공용 소유권·API·라우트·빌드/실행 방법 등 문서가 설명하는 주요 계약이 바뀌면 관련 `README.md`, `docs/` 및 프로젝트 전용 지침을 함께 점검한다. 변경 이력 문서는 과거 기록으로 보존하되 **작성일·대상 커밋·현행 여부**를 알아볼 수 있게 표시한다.
- **[기본]** `docs/`에 현재 구조 가이드와 과거 감사·패치 기록이 공존한다면 제목·날짜·안내문으로 역할을 구별하거나 필요할 때 아카이브로 정리한다. 단순 정리 목적의 대량 삭제는 강제하지 않는다.
- **[필수]** 변경 결과 보고에 **실제 수정한 코드/문서 경로, 실행한 검증과 미실행 항목, 현재 코드와 다른 잔여 문서**를 구분해 기록한다. 검증하지 않은 내용을 통과했다고 쓰지 않는다.
- **[기본]** 프로젝트가 운영 단계에 이르러서도 생성 시점 기본 README가 남아 있다면, 실제 설치·실행·환경변수 이름·구조를 설명하는 내용으로 갱신한다. 민감한 값은 문서에 기재하지 않는다.

## 16. 기능 추가 표준 예시

**요구:** 상품 페이지에 FAQ 섹션과 FAQ 항목 컴포넌트 추가. 실제 FAQ 데이터는 아직 주어지지 않았다고 가정한다.

```text
app/
├── (page)/products/page.tsx       # 섹션 직접 Import·조립
├── _ui/products/
│   ├── hero.tsx                    # 단일 파일 섹션
│   ├── list.tsx                    # 단일 파일 섹션
│   └── faq/                        # FAQ 관련 UI가 여러 파일인 경우
│       ├── index.tsx               # FAQ 섹션 실제 구현 파일
│       └── item.tsx                # FAQ 전용 하위 UI
├── _data/products/faq.ts           # 데이터 제공 시에만
└── _components/common/            # 다른 페이지에서 실제 공유되는 UI만
```

```tsx
// app/(page)/products/page.tsx
import ProductsHero from '@/app/_ui/products/hero';
import ProductsList from '@/app/_ui/products/list';
import ProductsFaq from '@/app/_ui/products/faq';

export default function ProductsPage() {
  return <><ProductsHero /><ProductsList /><ProductsFaq /></>;
}
```

- FAQ 섹션을 추가할 때 `page.tsx`에서 직접 호출한다. 불필요한 `overview.tsx`·`section.tsx`는 생성하지 않는다.
- 부모 섹션은 `<section id="products-faq">`처럼 검색하기 쉬운 탐색용 ID를 갖는다. 하위 `item.tsx`에는 ID를 강제하지 않는다.
- FAQ 항목이 별도 파일로 분리되면 섹션 구현도 `_ui/products/faq.tsx`에서 `_ui/products/faq/index.tsx`로 옮겨 `_ui/products/faq/item.tsx`와 한 폴더에 둔다. `page.tsx`의 Import는 `@/app/_ui/products/faq`로 유지된다. 다른 페이지에서 재사용하면 `_components/common/`으로 승격한다.
- `_data`, `_types`, `_utils`, `_lib`, `_hooks`, `_services`, `_schemas`의 파일도 동일한 페이지별 / common 기준으로 배치한다.
- Import는 `@/` 절대 별칭을 사용한다. 콘텐츠가 주어지지 않은 경우 임의로 만들지 않고, 검증·SEO·보안 기존 규칙을 준수한다.

## 17. 완료 체크리스트

### 구조·코드

- [ ] `(page)` 등을 `_ui`, `_data`에 불필요하게 반복하지 않았는가?
- [ ] `page.tsx`가 `_ui/<페이지>/<섹션명>.tsx`를 직접 조립하며, 불필요한 `overview.tsx`·`section.tsx`를 만들지 않았는가?
- [ ] `_ui/<페이지>/`에는 페이지 전용 섹션과 하위 UI를 두며, 연관 파일이 여러 개이면 `<섹션>/index.tsx`와 형제 파일로 묶고 `<섹션>.tsx`와 폴더를 동시에 두지 않았는가? 여러 페이지 공용 UI는 `_components/common/`에만 두었는가?
- [ ] `_data`, `_types`, `_utils`, `_lib`, `_hooks`, `_services`, `_schemas`의 책임을 유지하며 각 역할 내부에서 페이지별 / common 범위를 구분했는가?
- [ ] 불필요한 파일·폴더·배럴·라이브러리를 만들지 않았는가?
- [ ] `common/`이 페이지 전용 모듈을 역참조하거나 서로 다른 페이지 전용 영역을 직접 참조하지 않고, 순환 참조도 없는가?
- [ ] TS/TSX 내부 Import에 `@/` 절대 별칭을 사용하고 `import type` 및 Default/Named Export 규칙을 지켰는가?
- [ ] 파일명, 타입명, 핸들러 등 네이밍이 일관적인가?

### UI·스타일·검색

- [ ] 페이지 섹션·Header·Footer 등 주요 부모 영역에 검색하기 쉬운 고유 `id`가 있으며, 불필요한 자식 DOM ID를 강제하지 않았는가?
- [ ] 시맨틱 HTML과 기본 접근성이 적절한가?
- [ ] 서버 우선·최소 Client 경계를 지켰는가?
- [ ] Tailwind **12개 그룹 내부 정렬 및 Typography 최신 순서**를 지켰는가?
- [ ] 기본 모바일 한 줄, `before`/`after`/상태/브레이크포인트별 개행을 지켰는가?
- [ ] ``className={`...`}`` 우선 규칙과 기존 디자인 유지 원칙을 지켰는가?
- [ ] `app/_styles/globals.css`와 Root Layout의 Import를 확인하고, shadcn 사용 시 `components.json` CSS 경로를 갱신했는가?
- [ ] shadcn은 사용 프로젝트에서만 `_shadcn`에 두고, 생성 UI의 Export·Variant 호환성을 보존했는가?
- [ ] 디자인 토큰은 필요한 만큼만 도입했는가?
- [ ] 공개 페이지의 Metadata·본문 계층·SEO·이미지·링크를 확인했는가?

### 데이터·보안·AI 작업

- [ ] 서버 입력 검증·기능별 권한 검사·환경변수 비공개 경계를 지켰는가?
- [ ] 성공 API 응답은 목적에 맞게, 오류 응답은 표준 형식으로 반환하는가?
- [ ] 변경 후 데이터 캐시를 필요한 부분만 갱신하는가?
- [ ] 요청 범위 안의 적극 개선과 규칙 밖의 제안을 구분했는가?
- [ ] 검증 도구의 **실제 실행/미실행/실패** 결과를 구분해 보고했는가?

### v1.3 선택 확정 항목 점검 (A01·A02·A03·A04·A05·A06·A08·A11·A12)

- [ ] 공통 UI의 연관 파일이 같은 기능 폴더에 묶이고 단일 파일·기존 Header/Footer 예외를 지켰는가? (A01)
- [ ] 실제 사용처와 전이 의존성으로 페이지 소유권/common 승격을 판단했는가? (A02)
- [ ] UI·Hook·Service·Utils·Lib 책임과 클라이언트/서버 경계가 분리되는가? (A03·A04)
- [ ] 접근성 참조(`aria-controls`, `aria-labelledby`, `htmlFor` 등)와 대상 ID가 일치하는가? (A05)
- [ ] 실제 라우트·링크·SEO 설정·Sitemap·Robots·Canonical·공개 상태가 일치하는가? (A06)
- [ ] 개인정보 저장·전송·로그와 공개 변경 API의 기본 보호를 점검했는가? (A08)
- [ ] 상호작용 영역에 필요한 만큼만 Client 경계를 설정했는가? (A11)
- [ ] README·현행 문서·과거 기록의 기준 시점을 구분했는가? (A12)

## 18. 미확정·후속 업데이트

**v1.0 범위에 포함되지 않는 상세 정책:**

| 주제 | 추후 정할 항목 | 상태 |
|---|---|---|
| 테스트 | 단위·통합·E2E 범위, 도구, 테스트 파일 배치, CI 통과 기준 | **[보류]** |
| 로깅·모니터링 | 미응답 **인터뷰 32번**: `console`/Logger, 로그 수준, 외부 모니터링 도입 | **[보류]** |
| 배포·CI/CD | 환경별 배포·롤백·브랜치·릴리스 정책 | **[보류]** |
| 보안 심화 | 위협 모델, 레이트 리밋, 감사 로그, 보안 자동 검사 (기본 인증·인가·환경변수 보안은 확정) | **[보류]** |
| 성능 | Web Vitals, 번들·이미지·폰트 성능 예산, 측정·최적화 | **[보류]** |

**업데이트 시 원칙:** 새 정책은 기존 v1.0 원칙을 무조건 덮어쓰지 않고, 확정·권장·예외·보류 여부를 표시한다. 변경 이유, 영향 범위, 이전 규칙과의 관계를 남긴다. 기술 버전이나 프로젝트 특수 조건에 따른 구현 사항은 범용 개인 규칙과 구분한다.

---

## v1.3 변경 기록 — 2026-12-01 (선택된 9개만)

- **A01:** 관련 파일이 여러 개인 공통 UI는 `_components/common/<기능>/index.tsx`와 내부 자식 파일로 묶는다. Header/Footer의 기존 경로와 단일 파일 예외를 유지한다.
- **A02:** 페이지 전용과 `common`은 실제 소비 범위·전이 의존성으로 판별하고 다른 페이지의 내부 구현을 직접 참조하지 않는다.
- **A03·A04:** UI/Hook/Service/Utils/Lib의 책임과 API/외부 서비스 연동 경계 및 서버 전용 비밀값의 위치를 명확히 한다.
- **A05:** 탐색용 DOM ID 최소화는 유지하면서 ARIA/Label/앵커의 참조 대상 ID 일치와 중복을 검사한다.
- **A06:** 실제 라우트·링크·리디렉션·SEO/공개 상태·Sitemap·Robots·Canonical의 연동을 점검한다.
- **A08:** 개인정보와 공개 변경 API의 최소 보호·저장·로그 기준을 확정한다. 고급 보안 심화 방법은 계속 보류한다.
- **A11:** Server Component 기본을 유지하고 상호작용 Client 경계의 최소 범위를 구체화한다.
- **A12:** 실제 코드 우선, 현행 문서·과거 감사 기록 구별 및 주요 구조 변경 시 문서 갱신 원칙을 구체화한다.
- **제외·보류 유지:** A07 콘텐츠 사실성, A09 테스트/CI 최소 표준, A10 대량 데이터 성능 정책은 이번 개정에서 다루지 않는다. 기존 보류 규칙은 그대로 유지한다.
- **범위:** `guna-rentcar-web`의 실제 소스는 변경하지 않는다. 이전 v1.2 전문은 `versions/v1.2.md`에 보존한다.

## v1.2 변경 기록 — 2026-11-30

- **페이지 전용 UI 소유·섹션 묶음 정정(2026-11-30):** 섹션과 페이지 전용 하위 UI를 `_ui/<페이지>/`에 배치. 관련 파일이 여러 개인 섹션은 `<섹션>/index.tsx` 및 형제 UI 파일로 구성하고, 단일 파일 섹션만 `<섹션>.tsx`를 사용한다. `_components/common/`은 여러 페이지에서 재사용하는 UI만 관리한다.

- **확정:** 역할별 폴더에서 페이지/기능 소유 범위(`<역할>/home/`, `<역할>/about/` 등)와 실제 공유 범위(`<역할>/common/`)를 구분한다.
- **확정:** Header·Footer는 `_components/common/header/index.tsx`, `_components/common/footer/index.tsx`. Header 내부 `nav-item.tsx`는 `common/header/`에 유지한다.
- **정정:** `_ui/<페이지>/`는 최상위 섹션뿐 아니라 그 페이지에서만 사용하는 하위 컴포넌트까지 관리한다. `_components/common/`은 여러 페이지·레이아웃에서 실제로 재사용하는 UI에만 사용한다.
- **확정:** `_data`, `_types`, `_utils`, `_lib`, `_hooks`, `_services`, `_schemas`에도 페이지별 / common 승격 규칙을 동일하게 적용한다. 공용 SEO·Fonts·Auth·Env는 `_lib/common/seo`, `_lib/common/fonts`, `_lib/common/auth`, `_lib/common/env` 등의 하위 기능 폴더로 관리한다.
- **유지:** `_shadcn` CLI 경로, `_styles/globals.css`, `_fonts` 바이너리 파일 위치와 Next.js 특수 라우트 파일 경로는 예외로 유지한다. `next/font/local` 상대 파일 경로는 설정 파일 이동 깊이에 따라 변경한다.
- **유지:** 페이지 직접 조립, 주요 부모 DOM ID, Tailwind 12단계, SEO·접근성·인증 규칙 및 TS/TSX 절대 Import 정책.
- **제약:** 기존 애플리케이션 코드를 자동 변경하지 않는다. 각 실제 프로젝트에서 대상 파일과 Import·CSS·SEO·폰트·관련 설정을 확인한 후 안전하게 마이그레이션한다.

## v1.1 변경 기록 — 2026-11-27

- **정정:** 페이지 Route Group은 `(page)`를 기본으로 하며, `page.tsx`에서 섹션을 직접 조립. `overview.tsx`·`section.tsx`는 더 이상 기본 생성 파일이 아니다.
- **확정:** `_ui/<페이지>/<섹션명>.tsx`, 공통 Header·Footer의 `_components/<이름>/index.tsx` 구현 파일 사용.
- **선택:** shadcn을 사용하는 프로젝트에만 `_shadcn/components/ui`, `_shadcn/lib`와 `components.json` 매핑을 둔다. 생성 도구 고유 Export·스타일 예외를 명시.
- **확정:** 내부 TS/TSX Import는 `@/` 절대 별칭으로 통일. 루트 `app`과 `src/app`의 `paths` 매핑을 구분하며 기술적으로 필요한 파일 경로는 예외.
- **확정:** 글로벌 CSS는 `app/_styles/globals.css`를 기본으로 사용하고 Root Layout에서 가져온다. shadcn CLI CSS 설정도 동기화한다.
- **보완:** ReactNode 타입 import, `index.tsx` 구현 파일, 선택적 로컬 폰트의 예외를 명시한다.
- **DOM ID 기준 보완(2026-11-27):** 개발자 도구에서 찾기 쉬운 주요 부모 섹션·Header·Footer에만 기본 탐색용 ID를 부여한다. 분리된 자식 컴포넌트의 최상위 DOM에는 ID를 강제하지 않으며, 접근성·앵커 등 실제 참조가 있을 때만 예외적으로 사용한다.
- **유지:** Tailwind 12개 정렬 그룹·Typography 최신 순서, 디자인 토큰, SEO, 인증·보안 기본 원칙은 변경하지 않는다.

## 결정 출처 요약

이 문서는 **청맥이라는 특정 프로젝트의 구조 규정이 아니라, 해당 코드를 참고자료로 삼아 대화 인터뷰에서 개발자가 직접 결정한 개인 표준**이다. 주요 결정의 추적표는 다음과 같다.

| 인터뷰/결정 | 최종 선택 |
|---|---|
| 1~5 | 최소 단위 컴포넌트 분리, 주요 부모 섹션 중심 DOM ID(v1.1 보완), `_ui`/`_components` 분리, 기능별 폴더 (v1.1에서 섹션 단일 파일 우선으로 정정), `_data`/`_types` 역할별 분리 |
| 6~8 | `_utils`·`_lib`·`_hooks`·`_services` 역할 구분, 필요할 때 하위 폴더, 엄격한 의존성 방향 |
| 9~14 | v1.0 당시 가까운 내부는 상대 import, 역할 경계는 절대 import (v1.1에서 전부 절대 별칭으로 개정), Server 우선, 경로 중심 네이밍 (v1.1에서 섹션명 파일 사용으로 정정), 역할별 네이밍, UI Default·그 외 Named Export, 선택적 배럴 |
| 15~19 | Props 기본, 최소 범위 상태, UI·URL·서버 Source of Truth 구분, 선택적 캐싱·명시적 실패 처리, 라우트/섹션 상태 UI 분리 |
| 20~24 | Tailwind 중심, 개인 클래스 순서·줄바꿈, `globals.css`부터 토큰 관리, 의미·기본·브랜드 색상 병행, 기본 간격·타이포그래피·반경 우선, 조건부 스타일 필요시 도구화 |
| 25~27 | 시맨틱 HTML·접근성 및 SEO 우선, SEO `_lib/seo` 중앙 관리, JSON-LD 생성 로직 중앙 관리 |
| 28~31 | 선택적 `_schemas`, API 성공 유연·오류 표준, 인증 공통·기능별 인가, `_lib/env` 환경변수 중앙 관리 |
| 마무리 1/3 | 규칙 내 관련 코드 적극 개선, 규칙 밖 개선은 제안 |
| 마무리 2/3 | 기존 구조 활용 + 책임에 따른 신규 파일 분리 |
| 마무리 3/3 | 단계별 검증 + 구조화된 변경 결과 보고(B) |
| 인터뷰 32 | 로깅·모니터링 **미확정**, v1.0 이후로 보류 |

**문서 종료 — v1.3**
