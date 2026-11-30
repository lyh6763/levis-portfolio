# WARP & WEFT | Levi's와 블루진의 150년

Levi's와 블루진의 역사를 각주 달린 아홉 개의 짧은 장으로 읽는 포트폴리오입니다. 타이포그래피와 도식으로 이야기를 전하고, 사실 서술에 각주로 출처를 답니다. Levi Strauss & Co.와 관계없는 비공식 콘셉트 작업입니다.

AI 코딩 도구 Claude Code와 함께 만들었습니다. 역할 분담과 AI 결과물을 점검한 방식은 [CASE_STUDY.md](CASE_STUDY.md)의 "만든 방식"에 있습니다.

> 기획 배경과 구현 과정은 [CASE_STUDY.md](CASE_STUDY.md), 우선순위와 진행 상태는 [docs/REDESIGN_PLAN.md](docs/REDESIGN_PLAN.md)에 있습니다.

## Tech Stack

- React 19 + Vite + TypeScript
- React Router (챕터별 라우트)
- GSAP ScrollTrigger + Lenis
- CSS Custom Properties 기반 디자인 토큰
- GitHub Pages(Actions) 배포, 빌드 때 라우트별 HTML과 본문 미리 그리기(React `prerenderToNodeStream`) + 브라우저에서 hydrate

## Structure

| 경로 | 내용 |
| --- | --- |
| `/` | 표지 + 목차 |
| `/chapters/:slug` | 01 Gold & Canvas … 09 Worn |
| `/sources` | 각주가 가리키는 출처 |
| `/colophon` | 작업 소개, 비공식 고지 |
| `/inside-out` | 숨은 층: 빈티지 501 연대 감정 도구 (풀린 실밥 5개, 09장 끝, 푸터 버튼으로 진입) |
| `/shop`, `/shop/:slug` | Heritage Line: 시대별 복각 모델 콘셉트 커머스 (사이즈 추천기, 장바구니 데모, 결제 없음) |

## Architecture

- `src/data/chapterMeta.ts`: 챕터 메타데이터(제목, 소개, 읽는 시간)와 본문 블록 타입
- `src/content/chapters/<slug>.ts`: 챕터별 본문 블록(문단, 소제목, 인용, 수치, 박스, 시각화). 본문의 `[^sourceId]`가 각주가 된다
- `src/data/chapters.ts`: 메타데이터 재수출과 챕터 본문 지연 로더(`loadChapterBlocks`)
- `src/data/sources.ts`: 출처 목록
- `src/data/citations.ts`: 본문의 출처·각주를 모으고 검증하는 공통 로직
- `src/editorial/`: 레이아웃, 마스트헤드, 목차 다이얼로그, 읽기 진행 바, 각주, 링크 미리 불러오기, 청크 로딩 오류 경계
- `src/editorial/ChapterPlate.tsx`: 장 첫 화면의 도판 9개. 02장은 1873년 미국 특허 제139,121호 [원본 도면](https://patentimages.storage.googleapis.com/36/44/79/5c0abae625daba/US139121.pdf)의 주머니 부분을 보여 줍니다.
- `src/pages/`: 라우트별 페이지. 표지 외에는 `loaders.ts`를 거쳐 지연 로딩
- `src/viz/`: 챕터별 SVG 시각화와 지연 로딩 레지스트리. `JeanBack`은 연도별 501 뒷면 도식으로 03장과 상점이 함께 쓴다
- `src/insideOut/`, `src/data/insideOut.ts`: 숨은 층(실밥 수집, 뒤집기 전환, 감정 단서와 추정 로직)
- `src/shop/`, `src/data/shop.ts`: Heritage Line(상품 카드, 사이즈 추천기, 장바구니)
- `src/hooks/`, `src/lib/scrollTrigger.ts`: Lenis 스무스 스크롤, GSAP 스크롤 스크럽(지연 로딩), reveal, 문서 제목
- `src/styles/`: `@layer reset, tokens, base, components, utilities;` 다섯 계층으로 구성(`reset.css`→`reset`, `tokens.css` `:root`→`tokens`·`@font-face`는 계층 밖, `editorial.css`→`base`·`components`·`utilities`, `viz.css`·`inside-out.css`·`shop.css`→`components`)

색은 모두 `tokens.css`의 토큰을 거칩니다(2026-11-18, 스타일 파일에 직접 쓴 색 25곳과 TSX 1곳 → 0곳). 투명도를 붙여 쓰는 색은 채널 토큰(`--color-indigo-950-rgb` 등)으로 `rgb(var(--color-indigo-950-rgb) / 0.6)`처럼, 원래 값(`rgb(13 24 48 / 0.6)`)과 같은 공백 표기로 씁니다. 쉼표 표기 `rgba(…, 0.6)`는 레거시 색이라 그러데이션에서 다른 색과 섞일 때 보간 방식이 달라집니다. 2026-11-19에 쉼표 표기로 바꿔 비교해 보니 색 계산값은 18쪽 모두 같은데도, 뒤집기 화면을 뺀 54장(장 첫 화면, 감정 도구 등)에서 채널 합 8 이하의 픽셀 차이가 나서 되돌렸습니다. 가죽·종이 패치, 녹청, 감정 도구 지면 색도 토큰으로 옮겼고, 염색 단계 색 배열(`IndigoViz`의 `DIP_COLORS`)만 시각화 데이터로 남겼습니다. 바꾸기 전후 네 너비의 18쪽 전체 화면과 상태 화면(목차·장바구니 대화상자, 각주, 실밥 알림, 출처 포커스, 녹청 애니메이션) 94장이 픽셀까지 같았습니다. 1440px 18쪽에서 모든 요소와 `::before`·`::after`의 색 계산값도 같았습니다. 뒤집기 애니메이션 화면은 멈추는 시점이 실행마다 달라, 앞·뒤 면의 계산값으로 비교했습니다.

스타일 규칙은 `reset.css` 첫머리에 선언한 `@layer reset, tokens, base, components, utilities;` 다섯 계층에 배치했습니다(2026-11-30). `Fraunces Fallback` `@font-face` 3건은 계층 밖에 두었습니다. 적용 전후 4개 너비(1920·1440·768·375px) 18쪽과 상태 화면 8장(목차·각주 팝오버·사이즈 추천·장바구니·출처 포커스·`prefers-reduced-motion`) 총 60장 가운데 정적 화면 50장이 0픽셀 일치했고, GSAP 스크롤 스크럽·녹청 애니메이션이 포함된 4개 챕터(10장)를 포함한 1440·375px 전 18쪽·상태 화면 8장의 정적 CSS 계산값과 `:root` 커스텀 속성, Tab 포커스 4경로가 일치하며 브라우저 스타일시트에 다섯 계층 외 일반 규칙이 0건임을 확인했습니다. CSS `@layer`를 지원하지 않는 구형 브라우저(Chrome 99·Firefox 97·Safari 15.4 이전)에서는 `@layer` 블록 안의 스타일이 무시되어 기본 브라우저 스타일로 표시됩니다.

키보드 포커스 링은 셀비지 레드(`--color-focus-ring`)입니다. 남색·먹색 바탕(`.cover`·`.toc`·`.opener`·`.fn__pop`·`.toast`)에서는 이 색이 3:1에 못 미쳐(#12213d 위 2.95:1) 같은 변수를 `--color-focus-ring-on-dark`(에크루)로 바꿔 씁니다(2026-11-23). 13개 경로와 목차·각주·알림의 포커스 요소에서 링과 그 뒤 바탕의 대비는 가장 낮은 곳이 3.25:1(푸터, 레드 그대로), 어두운 면 안은 13.4:1입니다.

## Code Splitting

아래 크기는 2026-10-21 당시 빌드의 대략값이며, 현재 빌드 크기는 Vite 출력으로 확인합니다.

| 청크 | gzip | 언제 받나 |
| --- | --- | --- |
| `vendor` (React, React Router, Lenis) | 약 79 KB | 처음. 앱 코드가 바뀌어도 해시가 유지돼 캐시가 산다 |
| `index` (레이아웃, 표지, 메타데이터) | 약 12 KB | 처음 |
| 페이지 (`ChapterPage`, `InsideOutPage` 등) | 1–5 KB | 해당 라우트에 들어갈 때 |
| 챕터 본문 (`content/chapters/*`) | 0.4–1.5 KB | 그 챕터에 들어갈 때 |
| 시각화 (`viz/*`) | 0.8–1.7 KB | 그 시각화가 있는 챕터에서 |
| `gsap` | 약 45 KB | 스크롤 스크럽 시각화가 처음 필요할 때 |

- 링크에 포인터를 올리거나 포커스하면 그 챕터의 페이지·본문·시각화를 미리 받고, 챕터를 다 그린 뒤 한가할 때 다음 챕터를 미리 받는다(데이터 절약 모드에서는 받지 않음).
- 빌드 때 라우트별 HTML에 그 라우트가 쓸 청크를 `modulepreload`로 적어, 딥 링크로 바로 들어와도 차례로 기다리지 않는다.

## Accessibility

- `prefers-reduced-motion`이면 Lenis와 스크롤 스크럽을 끄고 시각화를 최종 상태로 렌더링합니다.
- skip link, `main` landmark, `focus-visible`. 라우트가 바뀌면 본문(`main`)으로 포커스를 옮깁니다. 다만 목차 대화상자에서 챕터를 고르면 대화상자가 닫히면서 포커스가 "목차" 버튼으로 돌아갑니다.
- 목차는 네이티브 `<dialog>`(포커스 트랩, Escape), 각주는 `aria-expanded` 버튼 + 팝오버, 챕터 끝에 주 목록 제공.
- 사이즈 추천은 `<details>`·`<summary>`가 여닫기와 펼침 상태를 처리합니다. 읽기 진행 막대는 지원 브라우저에서 CSS `animation-timeline: scroll(root block)`, 미지원 환경에서 기존 스크립트를 사용합니다.
- 슬라이더 시각화는 네이티브 range input과 `aria-live` 요약을 함께 제공합니다.
- 한국형 웹 콘텐츠 접근성 지침 2.2(KWCAG 2.2) 33개 검사항목 점검 결과와 고친 내용: [docs/ACCESSIBILITY.md](docs/ACCESSIBILITY.md)

## Scripts

```bash
npm install
npm run dev
npm run lint
npm run typecheck
npm test
npm run build
npm run preview
```

`npm test`(Vitest, 162개)는 감정 도구의 구간 계산, 사이즈·복각 모델 추천, 저장 데이터 검증, 장별 도판과 출처 정합성을 확인합니다. 본문의 모든 `[^sourceId]`가 출처 목록에 있는지와 각주로 바뀌지 않는 위치·형식의 마커도 검사합니다. `npm run build`에도 포함돼 있어 검사가 실패하면 배포되지 않습니다. `npm run lint`는 ESLint·Stylelint를 실행하며 경고도 실패로 처리합니다. 별도 포매터는 도입하지 않았습니다.

공유 미리보기 이미지(`public/images/og-image.png`)는 표지 디자인을 옮겨 생성합니다. Python 3와 Pillow가 필요하고, Windows 기본 폰트(Georgia, Malgun Gothic, Consolas)를 씁니다.

```bash
npm run assets:og
```

## Deployment

배포 주소: https://lyh6763.github.io/levis-portfolio/

[.github/workflows/deploy.yml](.github/workflows/deploy.yml)은 lint → 타입 검사·테스트·프로덕션 빌드 후 main에서만 GitHub Pages에 배포합니다. PR에서는 같은 검사와 빌드만 수행합니다(Actions 탭에서 main 수동 실행도 가능).

빌드 마지막에 [scripts/prerenderRoutes.ts](scripts/prerenderRoutes.ts)(Vite 플러그인)가 라우트마다 `<path>/index.html`을 씁니다. 그래서 `/chapters/lot-501/` 같은 딥 링크도 200으로 응답하고, 각 파일의 `<head>`에는 그 페이지의 제목·설명·canonical·OG와 미리 받을 청크(`modulepreload`)가 들어갑니다. 본문도 빌드 때 React로 미리 그려 넣습니다([src/entry-server.tsx](src/entry-server.tsx), `react-dom/static`의 `prerenderToNodeStream`가 지연 로딩과 챕터 본문까지 기다림). JS를 받기 전에 글이 보이고, 브라우저에서는 [src/main.tsx](src/main.tsx)가 그 HTML에 hydrate합니다. 함께 `404.html`(noindex)과 `sitemap.xml`을 만들며, 라우트 목록은 `src/data/chapterMeta.ts`, `src/content/chapters/buildIndex.ts`, `src/data/shop.ts`에서 읽습니다. GitHub Pages는 이 파일들을 끝에 `/`가 붙은 주소로 서빙하고, 앱은 들어오면서 `/` 없는 주소로 정리합니다.

경로 설정은 두 곳입니다.

- `vite.config.ts`의 `base`: 기본값 `/levis-portfolio/`
- `.env`의 `VITE_SITE_URL`: canonical과 공유 미리보기(OG) 태그가 쓰는 절대 주소

저장소 이름을 바꾸거나 커스텀 도메인 root에 배포한다면 둘을 함께 바꿉니다. 예:

```bash
VITE_BASE_PATH=/ VITE_SITE_URL=https://example.com/ npm run build
```

## Docs Map

| 문서 | 내용 |
| --- | --- |
| [CASE_STUDY.md](CASE_STUDY.md) | 케이스 스터디: 문제 정의, 콘셉트, 주요 기능, 사실 검증, 문제 해결 |
| [docs/REDESIGN_PLAN.md](docs/REDESIGN_PLAN.md) | v3 리디자인 기획, 우선순위, 진행 상태 |
| [docs/ACCESSIBILITY.md](docs/ACCESSIBILITY.md) | KWCAG 2.2 접근성 점검: 33개 검사항목 결과, 근거, 수정 기록 |
| `docs/legacy/` | v1 정적 사이트와 v2 wear-in 시기의 기획·리뷰·이미지 운용 기록 |
