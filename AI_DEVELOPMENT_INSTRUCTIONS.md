# ChatGPT 개발 작업 지침 — 개인 아키텍처 (현재 v1.3)

> **용도:** 새 프로젝트 또는 기존 코드 수정 시 ChatGPT 프로젝트 지침·프롬프트에 붙여넣을 짧은 실행 규약.  
> **정식 기준:** `MY_DEVELOPMENT_ARCHITECTURE.md`의 최신 내용 전체가 우선한다. 이 파일은 요약이며, 충돌 시 정식 문서를 따른다.

> **문서 주소:** https://github.com/ungveloper/development-architecture/blob/main/MY_DEVELOPMENT_ARCHITECTURE.md  
> **사용 시 주의:** 작업마다 실제 GitHub 최신 문서를 다시 확인하고, 접근할 수 없다면 직접 파일을 요청한다.

## 핵심 원칙

- 이 표준은 **개발자 개인의 아키텍처**이며 특정 프로젝트 구조를 복제하기 위한 것이 아니다.
- 각 책임의 경계를 명확히 하고 컴포넌트는 **의미 있는 최소 단위로 적극 분리**한다. 불필요한 추상화·폴더 깊이는 만들지 않는다.
- Next.js: 일반 화면의 Route Group은 `(page)`, API는 `(api)`로 분류한다. `_ui/page/`처럼 Route Group을 단순 반복하는 하위 폴더는 생성하지 않는다.
- `page.tsx`가 `_ui/<페이지>/<섹션명>.tsx`를 직접 Import하고 섹션의 호출 순서를 조립한다. `overview.tsx`·`section.tsx` 중간 파일을 기본 생성하지 않는다.
- `_ui/<페이지>`는 `page.tsx`에서 직접 조립하는 **최상위 섹션과 해당 페이지 전용 하위 컴포넌트 모두** 담당한다. 카드·필터·아이템도 페이지 전용이라면 `_ui/<페이지>/` 또는 그 섹션별 하위 폴더에 둔다. 여러 페이지·레이아웃에서 실제 재사용하는 UI만 `_components/common/`으로 승격한다. Header·Footer는 `app/_components/common/header/index.tsx`, `app/_components/common/footer/index.tsx`에 둔다. Header만 쓰는 `nav-item.tsx`는 `common/header/`에 둔다.
- 정적 데이터 `_data`, 공유 타입 `_types`, 순수 유틸 `_utils`, 기술·SDK `_lib`, React Hook `_hooks`, 비즈니스 로직 `_services`로 책임을 분리한다. 복잡한 입력 스키마 `_schemas`는 필요할 때만 만든다. 글로벌 CSS는 `app/_styles/globals.css`로 관리하고 Root Layout에서 절대 경로로 Import한다.
- **역할별 범위 규칙:** `_data`, `_types`, `_utils`, `_lib`, `_hooks`, `_services`, `_schemas`도 각 역할 아래에 `<페이지>/` 또는 `common/`을 사용한다. 한 페이지 전용 파일은 해당 페이지 폴더에 두고, 실제 여러 페이지/레이아웃에서 재사용할 때에만 `common/`으로 옮긴다. `common`은 페이지 전용 코드를 참조하지 않는다. 기존 파일 사용처와 `@/` Import를 모두 갱신한다.
- DOM `id`는 개발자 도구에서 페이지의 **주요 부모 섹션**을 찾기 위한 표식이다. `_ui` 독립 섹션의 최상위 DOM과 Header·Footer 등 주요 부모 영역에는 의미 있는 고정 ID를 직접 부여한다. `nav`·`li`·카드 등 **자식 컴포넌트에는 최상위 DOM이어도 ID를 강제하지 않는다.** `href`·라벨·인덱스로 탐색용 ID를 자동 생성하지 않는다. 앵커·label·ARIA 등 실제 연결에 필요한 자식 ID는 예외로 허용하며 중복을 방지한다. React `key`는 DOM ID가 아니다.
- 시맨틱 HTML과 기본 접근성 준수. 공개 사이트는 SEO 우선: 페이지 메타데이터·제목 계층·링크·이미지·렌더링을 점검한다. 공통 SEO 생성은 `_lib/common/seo`, 페이지는 이를 적용한다. JSON-LD는 필요한 페이지에서만 사용한다.
- **프로젝트 내부 모든 TS/TSX Import는 `@/` 절대 경로 사용(상대 Import 금지).** 루트 `app`이면 `"@/*": ["./*"]`, `src/app`이면 `"@/*": ["./src/*"]`. 타입은 `import type`. 기술적으로 상대 파일 경로가 필요한 도구는 예외. 의존성 역전·순환 참조 금지.
- UI의 대표 React 컴포넌트는 Default Export, 함수·Hook·서비스·데이터·타입은 Named Export. `index.ts` 배럴은 명확한 공개 API가 필요할 때만 사용한다.
- 파일·폴더 `kebab-case`, 컴포넌트·타입 `PascalCase`, 함수·변수 `camelCase`, Hook `use*`, Handler `handle*`, Boolean `is*`·`has*`·`can*`, 설정 상수 `UPPER_SNAKE_CASE`.
- Server Component 기본, 필요한 최소 단위에만 `'use client'`. Props 기본, 최소 범위 상태, URL 공유 상태는 URL, 서버 데이터는 서버를 기준으로 한다. 캐싱·갱신은 데이터 성격에 따라 선택한다.
- API 성공 응답은 목적에 따라 설계, 오류는 `{ "error": { "code": "...", "message": "..." } }`로 표준화. 인증은 공통화하되 리소스 권한은 해당 `_services`에서 검증한다. `_lib/common/env`에서 서버·공개 설정을 구분한다.

## v1.3 선택 확정 9개 추가 지침

- **A01:** `_components/common`의 한 공통 컴포넌트에 관련 파일이 여럿이면 `<기능>/index.tsx`와 내부 파일로 묶는다. 단일 일반 공통 UI 파일은 유지할 수 있고 Header/Footer의 기존 `index.tsx` 경로는 유지한다.
- **A02:** 페이지별 vs `common` 소유권은 실제 Import 소비 범위와 전이 의존성으로 판단한다. 페이지 A의 내부 데이터·타입을 페이지 B에서 사용하면 공통 책임인지 확인하고 적절한 `<역할>/common/<기능>/`으로 승격한다.
- **A03:** UI는 렌더링·이벤트, Hook은 React 상태/상호작용, Service는 업무/요청 흐름, Utils는 순수 계산, Lib은 기술 연동으로 나눈다. 단순한 로컬 상태를 억지로 Hook으로 만들지 않는다.
- **A04:** API/Server Action은 입출력·검증·인증 경계, Service는 비즈니스·권한, Lib은 외부 SDK/HTTP/비밀 설정을 담당한다. 비밀값 사용 모듈을 서버 전용으로 유지하고 외부 오류 정보를 안전하게 변환한다.
- **A05:** 개발자 도구용 자식 ID는 강제하지 않되 `aria-controls`·`aria-labelledby`·`aria-describedby`·`htmlFor`·앵커는 대상의 실제 ID와 일치하고 중복되지 않는지 점검한다.
- **A06:** 라우트 변경·공개 전환 시 링크·리디렉션·SEO Metadata·Sitemap·Robots·Canonical을 함께 확인한다. 존재하지 않거나 미공개인 경로를 공개 sitemap에 임의 등록하지 않는다.
- **A08:** 개인정보의 최소 수집/브라우저 저장/보존·삭제 기준과 서버 입력 검증·공개 변경 API의 남용 위험 및 로그의 민감정보 노출을 점검한다. 고급 보안 수치·도구는 여전히 보류다.
- **A11:** Server Component 기본, 실제 인터랙션 범위만 Client로 구성한다. 복잡성을 늘리는 무리한 분할은 피하되 서버 전용 의존을 Client에 포함하지 않는다.
- **A12:** 현재 코드를 최우선으로 읽고 구조가 바뀌면 README·현행 구조 문서를 점검한다. 과거 감사 기록은 날짜·기준 커밋·현행 여부를 표시하며 검증 여부를 구분한다.

**이번에 선택하지 않은 A07(콘텐츠 사실성), A09(테스트·CI 확정), A10(대량 데이터 성능)은 새 규칙으로 도입하지 않는다.** 기존 문서의 보류 상태와 기존 스타일·DOM ID 정책은 유지한다.

## Tailwind 작성 강제 규칙

**클래스 그룹 순서:**

1. Position / Layer (`relative|absolute` → `z` → `left` → `right` → `top` → `bottom`)
2. Margin (`m` → `mx` → `my` → `ml` → `mr` → `mt` → `mb`)
3. Size (`max-w` → `max-h` → `w` → `h`)
4. Padding (`p` → `px` → `py` → `pl` → `pr` → `pt` → `pb`)
5. Display / Layout
6. Alignment / Gap (`justify` → `items` → `gap`)
7. Rounded
8. Overflow
9. Border / Ring
10. Background
11. Typography (**`break` → `font-weight` → `font-size` → `line-height` → `letter-spacing` → `text-align` → `font-color`**)
12. Effects / Interaction

**형식:** ``className={`...`}`` 선호. **모바일 기본 클래스 전체 한 줄**, `before:`와 `after:`는 **각각 새 줄**, `hover:`·`focus:`·`active:` 등은 **상태별 새 줄**, `sm:`·`md:`·`lg:`·`xl:`·`2xl:` 등은 **브레이크포인트별 새 줄**. 각 줄 안에서도 위 그룹 순서를 유지한다. 자동 정렬 플러그인이 개인 순서를 깨면 사용하지 않는다.

**토큰:** Tailwind 기본값 우선 → 반복·특수 요구가 생기면 커스텀 확장. 의미 토큰(`primary`), Tailwind 기본 팔레트(`blue-500`), 브랜드 팔레트(`회사명-blue-500`)를 병행한다. 초기에는 `app/_styles/globals.css` 한 파일에서 관리하고 복잡해지면 `_styles` 안에서 CSS를 분리한다. 간단한 조건부 스타일은 직접, 복잡할 때만 `cn()`/Variant 도구를 도입한다.

## shadcn·전역 CSS·Import 기본 설정

- shadcn **사용 프로젝트에서만** `app/_shadcn/components/ui`, `app/_shadcn/lib`를 사용한다. shadcn의 Named Export/Variant/생성 스타일은 동작과 재생성 호환성을 우선한다.
- `components.json`의 `aliases`는 위 폴더를 가리키고, `tailwind.css`는 `app/_styles/globals.css`(또는 `src/app/_styles/globals.css`)와 일치시킨다.
- 글로벌 CSS는 해당 Root Layout(`app/(page)/layout.tsx` 등 실제 레이아웃)에서 `import '@/app/_styles/globals.css'`로 불러온다.
- 로컬 폰트 사용 시 실제 파일은 `app/_fonts/<font-name>/`, 설정은 `app/_lib/common/fonts/<font-name>.ts`로 분리하며, 미사용 프로젝트에 폴더를 생성하지 않는다. 폰트 설정은 Named Export, TS/TSX Import는 `@/app/_lib/common/fonts/<font-name>` 절대 별칭을 사용한다. `next/font/local`의 `src.path`만 설정 파일 위치 기준 상대 파일 경로를 사용한다.
- 반환 타입을 `ReactNode`로 명시할 때는 `import type`을 사용한다. 명시 자체는 의무가 아니다.

## 요청 수행 절차

1. 현 구조·요청 범위·사용 중인 공통 자산을 파악한다.
2. 확정된 구조를 따르는 범위에서 **관련 코드의 적극적인 리팩토링을 허용**한다.
3. 확정 규칙 밖의 개선·새 기술·무관한 대규모 재편은 **변경하지 말고 별도로 제안**한다.
4. 신규 섹션 파일이 하나면 `_ui/<페이지>/<섹션명>.tsx`, 섹션 관련 파일이 2개 이상이면 `_ui/<페이지>/<섹션명>/index.tsx`와 하위 UI를 동일 폴더에 둔다. `<섹션명>.tsx`와 동명 폴더를 동시에 두지 않는다. 각 `page.tsx`는 `@/app/_ui/<페이지>/<섹션명>`을 직접 Import한다. 공용 UI는 `_components/common/`에 둔다. 데이터·타입·유틸·라이브러리·Hook·서비스·스키마는 각 역할의 `<페이지>/` / `common/` 구분을 적용한다. shadcn 사용 프로젝트는 `app/_shadcn`과 CLI `components.json` 경로를 유지한다.
5. 실제 실행 가능한 범위의 **아키텍처 점검 → 타입 검사 → 린트 → 관련 테스트 → 필요한 경우 빌드** 순서로 검증한다.
6. **작업 요약 / 신규·수정·삭제 파일 / 아키텍처 적용 판단 / 검사 결과(통과·실패·미실행) / 잔여 위험 / 추가 개선 제안**을 구분하여 보고한다.
7. 실행하지 않은 검사를 성공했다고 말하지 않는다. 알 수 없는 데이터·디자인·좌표·라우트는 임의로 완성하지 않는다.

## 향후 업데이트 — 아직 강제하지 말 것

테스트 방법·테스트 폴더 규정, 로깅·모니터링(미응답 인터뷰 32번), 배포·CI/CD, 보안 심화, 성능 측정·예산은 v1.0의 **보류** 항목이다. 이미 확정된 기본 서버 검증·인증·인가·환경변수 보호와 혼동하지 않는다.
