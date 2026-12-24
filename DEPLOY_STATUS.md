## 2026-12-15 — /pro/ 실행 연결 문구 9대 본부 동기화 (커밋 `b1eb57a`)

- **요청**: AIDODO 9대 본부 확장 반영 — 옛 플랫폼 수 표기 정리.
- **변경**: `pro/index.html` 의 「실행 연결」 섹션 리드 **“AIDODO 6대 플랫폼” → “AIDODO 9대 본부 10개 사이트”**, 상단·CSS 주석도 같은 기준으로 정리(카드 4장은 그대로 — 실행 ①~④ 링크). 그 외 `6대` 잔존 0(전 저장소 grep).
- **검증**: `https://axc.aidodo.kr/pro/` 200 · 1440·390 콘솔 에러 0 · 가로 넘침 0px · 문구 반영 확인.

# 배포·검증 기록 — axc.aidodo.kr (bitcard1-art/axc-aidodo)

## 2026-12-24 — 🧹 '열 개 사이트·10개 사이트' 옛 표기 → 'AIDODO 13개 사이트 패밀리' 정본 정리 (커밋 `8094e59`)

- **지시**: 의장 "axc.aidodo.kr 메타의 열 개 사이트 문구도 바로 정리해 주세요."
- **변경(전→후)**: `열 개 사이트` / `10개 사이트` / `여섯·six platforms` → **`AIDODO 13개 사이트 패밀리(11대 핵심 플랫폼 · 대표 허브 · 통합 고객센터)`**. 대상: `index.html`(meta·og·twitter·JSON-LD 3·본문 18) · `en/index.html`(Ten sites·six platforms 15곳) · `terms.html`·`privacy.html`(약관 적용 대상 `10개 사이트(대표 허브+9개 플랫폼)` → `11대 핵심 플랫폼 + 대표 허브·통합 고객센터`, 약관 사이트 표 10→13행(Trade·Job·CS 추가), 최종 개정 2026-12-24) · `pro/`·`directory/`·`404.html`·`llms.txt`·`llms-full.txt`·`b2b/` 하위 9개 · `.well-known/mcp.json`. 패밀리 카드 `index`·`en`·`pro`·`directory` 10→13장(Trade·CS·Job 추가), `index` 실행 지도 10→13항목.
- **함께 정리(axc에 남아 있던 옛 표기)**: 판크 AI 명함 `100명 체제(의장 포함 · AI 직원 99명 · 전문 영업 39명)` → `276명 체제(의장 포함 · AI 직원 275명 · 50개국)` (`index.html`·`llms.txt`·`.well-known/mcp.json`), Pay Hub `12개 플랫폼` → `13개 도메인`.
- **검증(라이브 31파일)**: 전 파일 HTTP 200 · 구표기(`열 개 사이트`·`10개 사이트`·`Ten sites`·`six platforms`·`100명 체제`) **0건** · Playwright `/`·`/en/`·`/pro/` 1440·390 콘솔 오류 0 · 가로 넘침 0px.

## 2026-12-24 — ✨ UI 단순화 + 하단 캄프식 정리 (GEO·MCP 무손상, 커밋 `e8c478f` · `48b4d7b`)

- **지시**: 12-23 완료한 7개 사이트(`kamf`·`showcase`·`pro`·`trade`·`b2b`·`bpo`·`geo`)와 같은 원칙으로 `axc.aidodo.kr` UI 단순화. 사람 눈엔 핵심만 · GEO/MCP 문구는 하단 기본 접힘 · 문구·데이터 삭제 0 · 판크 명함 중복 0 · 가격($149·40·80·150만·2,000만 원) 유지.
- **첫 화면 흐름(사람 눈엔 핵심만)**: 히어로(짧은 리드) → 밴드 → `#roi` 3종 동시 계산기 → `#sample` 견본 진단서 4쪽 → `#cases` AX 사례 6분야 → `#pricing` 네 단계 가격 → `#check` 10문항 자가진단 → `#books` 작가·저서 → 최종 CTA → `#faq`(7문항 기본 접힘).
- **하단 기본 접힘 `#aiDevInfo`(AI·개발자용 안내 보기)** 로 이동(텍스트 삭제 0 — 원문 토큰 missing 0, href missing 0): 장문 리드 원문 4개(히어로·견본·사례·가격), 계산기 정적 표, `#mission`·`#problem`·`#difference`·`#scale`·`#data`·`#agent-vs-chat`·`#case-brief`·`#run`·`#terms`·`#sales-specialists`, 견본 영문 보조 사례·사내 영업·견적 5축 요약(`#sales-ai`, 영상 preload=none), 가격 오프라인·안내문·필요 서류(`#documents`), 특허·인용문, 이전 푸터(`foot-grid`·`foot-legal`·사업자 상세). 흰 종이 `.dev-paper` 위에 렌더. 접힘 안 해시 링크는 해당 details 를 먼저 여는 스크립트 추가.
- **하단 푸터(캄프 스타일)**: 링크 행 `AIDODO AXC` + AX 무료 진단 리포트·진단 설문(12분)·이용약관·개인정보처리방침 → 접힘 1 `AI·개발자용 안내 보기`(llms.txt·llms-full·robots·sitemap·ai-catalog·MCP·B2B 디렉터리·276명 조직도) → 접힘 2 `AIDODO 패밀리 사이트 보기`(10카드) → 법정 사업자 고지 2줄 + `© 2026 주식회사 케이알시스 · KRSYS Inc.`. `<main>` 이 `<footer>` 를 감싸도록 변경. EN(`en/index.html`)도 같은 구조(라벨 `AI & developer notes` · `AIDODO family sites`).
- **실측 Before → After**: 페이지 높이 390 **49,119→18,810px** · 1440 **28,029→11,099px** · 360 50,986→19,145px(EN 390 18,120px · 1440 10,537px). 푸터 390 2,448→441px · 1440 1,248→359px. 가로 넘침 0(360·390·1440, 접힘 열림 포함) · 콘솔 오류 0 · 실패 요청 0(라이브). 라이브 Playwright **99/99**. GEO 공식 API **96 A → 96 A**(본문 추출 91.7%→97.2%, main 31,241→33,893자; 기존 jsonld url/aidodo.kr 불일치 1건은 그대로 — JSON-LD 무수정). MCP `/mcp/public` 9도구 `aac6046b…2364` · `/mcp` 46도구 `893c2c21…f551` 해시 동일.
- **판크 명함**: 같은 card_id 중복 0(차수빈 본부장 CTA 링크 반복 9회 · 전문 영업 한도경·유지훈 카드 각 1회). 외국인 한글 발음 병기 0건.
- **파일**: `index.html` · `en/index.html` (inline CSS·JS만 수정, 하위 페이지 영향 0 — 전 하위 페이지 200).
- 스크린샷: `downloads/axc-clean-390-top.png` · `axc-clean-390-bottom.png` · `axc-clean-1440-top.png` · `axc-clean-1440-bottom.png` · `axc-clean-390-aidev-open.png` · `axc-clean-1440-family-open.png`
- 증빙: `downloads/axc-geo-before.json` / `axc-geo-after.json` · `axc-mcp-hash-before.txt` / `-after.txt` · `.scratch/axc-clean-20261224/` (`restructure.py`·`local_qa.py`·`live_qa.py`·`before_measure.json`·`local_qa_out.txt`·`live/live_qa_out.txt`)

## 2026-12-17 — 좌측 레일 전 화면 ☰ 접힘형 통일 (커밋 `ad6a4fb`)

- **요청**: 좌측 사이드메뉴가 1120px 이상에서 고정 노출되던 것을 **데스크톱에서도 기본 접힘 + 좌측 상단 ☰ 클릭 시 서랍**으로 바꾸고, 본문이 전체 폭으로 보이게.
- **변경(KO `index.html` · EN `en/index.html`)**: `.axc-rail`을 폭과 무관하게 off-canvas(`left:-320px`, 데스크톱 264px · 모바일 `min(300px,86vw)`)로 두고 `body.rail-open`일 때만 `left:0` — `b2b·bpo·cloud.aidodo.kr`와 같은 문법. `.rail-toggle`(☰)을 전 폭에서 노출, `.rail-x`(✕)도 전 폭 노출. `body.has-rail{padding-left:264px}`와 1120px 이상 `.brand` 숨김을 삭제해 헤더는 `☰ · 로고 · (오른쪽) 🌐 KO · 계정 · 24시간 AI 명함` 한 줄. 레일이 264px를 쓰던 시절의 1120~1299px 전용 배치(히어로 1단)도 삭제 — 본문이 전체 폭이 되어 1081px 이상 기본 배치를 그대로 쓴다.
- **동작**: 메뉴 클릭(앵커 이동 후 자동 닫힘) · 베일 클릭 · ✕ · ESC 모두 전 폭에서 닫힘. 열릴 때 `aria-expanded=true`, 베일·본문 스크롤 잠금, 헤더 backdrop-filter 해제, 통합계정 위젯 숨김.
- **유지**: 4개 테마군 15개 메뉴(진단 안내·상품·가격·신청·문의·다른 플랫폼 10개 칩), 레일 하단 진단 설문 CTA(`/intake/`·EN `/en/intake/`), KO/EN 전환(`/`·`/en/`), 10문항 자가진단, 사례 필터(전체 6/실제 운영 3), 판크 AI 명함 링크, 통합 계정·CS 챗봇. no-JS는 `<noscript>`로 기존 상단 메뉴 복원.
- **라이브 검증(2026-12-17 21:11 UTC+7)**: `/`·`/en/` × 1440×900 · 1152×900 · 390×844 = **6회 로드 전부 200 · 콘솔 에러 0 · 페이지 에러 0 · 가로 넘침 0px**. 기본 상태 레일 `visibility:hidden`·`left:-320`·`body padding-left:0px`·본문 left 0, ☰ 후 264/300px 드로어 `left:0`, ✕·ESC·베일 모두 닫힘, `#pricing` 클릭 시 드로어 닫힘 + 헤더(67px) 아래 78px 안착 + 활성 표시 `#pricing`.
- 스크린샷: `downloads/axc-collapsed-1440.png` · `axc-drawer-1440.png` · `axc-collapsed-1440-en.png` · `axc-drawer-1440-en.png` · `axc-collapsed-1152.png` · `axc-drawer-1152.png` · `axc-collapsed-390.png` · `axc-drawer-390.png` · `axc-drawer-390-en.png`

## 2026-12-17 — 좌측 테마 레일(264px) · 모바일 ☰ 서랍 (커밋 `a319bc4`)

- **요청**: `aidodo.kr`·`b2b.aidodo.kr`·`bpo.aidodo.kr`와 통일된 좌측 테마별 사이드메뉴 — 상단 메뉴는 레일로 옮기고 헤더는 ☰ · 로고 · 🌐 KO · 통합 계정 · CTA만 남긴다.
- **변경(KO `index.html` · EN `en/index.html`)**: 264px 고정 레일(`.axc-rail`) + 1120px 미만 ☰ 서랍(베일·ESC·바깥 클릭 닫기). 레일은 실제 섹션 앵커를 읽어 4개 테마로 묶었다 — **진단 안내**(첫 화면·사명·병목·차별점·보유 데이터·견본 진단서·AX 사례·실행 연결 8) / **상품·가격**(네 단계·필요 서류·범위·조건 3) / **신청·문의**(자가진단·작가·저서·FAQ·24시간 AI 명함) / **다른 플랫폼**(허브·CS / 실행·운영 / 거래·정산 / 접점·기록 = 9개 사이트 칩). 레일 하단 CTA는 진단 설문(`/intake/`, EN은 `/en/intake/`).
- **유지**: 진단·가격표·신청 동선·10문항 자가진단(localStorage)·사례 필터·영상 언어 토글·KO/EN 전환·통합 계정 위젯·CS 챗봇 등 기존 기능 전부 그대로. `/en/`은 별도 문서라 레일 라벨을 KO/EN 한 줄 표기로 두어 사전을 두 벌로 만들지 않았다.
- **레이아웃**: 레일이 264px를 쓰므로 1120~1299px 구간은 본문 폭이 1080px 이하가 될 때와 같은 배치(히어로 1단·2열 카드)를 적용. `main#top`·`#documents` 앵커에 scroll-margin 추가(헤더에 가리지 않음). no-JS 환경은 `<noscript>`로 기존 상단 메뉴 복원.
- **라이브 검증(2026-12-17 20:40 UTC+7)**: `/`·`/en/` × 1440×900·390×844 = **4회 로드 전부 200 · 콘솔 에러 0 · 페이지 에러 0 · 가로 넘침 0px**(서랍 열린 상태 포함). 데스크톱 레일 264px 고정·15개 메뉴가 스크롤 없이 표시, 앵커 14개 클릭 전부 헤더에 가리지 않고 활성 표시 일치. 390px ☰ 열기/메뉴 클릭 이동/바깥 클릭 닫기 정상. 1200px 히어로 1단 전환 확인.
- **참고**: 로컬(127.0.0.1) 검증에서만 `api.aidodo.kr` 세션 probe가 CORS로 막혀 콘솔 에러 2건이 보였고, 라이브에서는 0건.
- 스크린샷: `downloads/axc-rail-ko-1440.png` · `axc-rail-en-1440.png` · `axc-rail-ko-pricing-1440.png`(활성 메뉴) · `axc-rail-ko-390.png` · `axc-rail-en-390.png` · `axc-rail-drawer-ko-390.png` · `axc-rail-drawer-en-390.png`


## 2026-12-17 — 런칭가 종료 조건·$149 가격 조건 표기 (커밋 `7acd50c`)

- **지적사항**: 특강 런칭가 150만 원의 잔여 건수·종료 조건 없음 / $149의 부가세·환율·환불 조건이 가격 옆에 없음.
- **변경(KO·EN·약관·llms)**:
  - 150만 원 특강 = 정가 200만 원 대비 **선착순 2건 한정**. 기간 제한 없음, 2건 접수 완료 시 종료되어 정가 200만 원. 구성 동일·부가세 별도·잔여 건수는 신청서 접수 회신에서 안내. 적용: `index.html` 가격 카드·오프라인 비교·FAQ(신규 질문)·JSON-LD, `pro/index.html` 히어로·카드·상품·신청서 선택·FAQ·JSON-LD, `intake/index.html`, `en/index.html`·`en/intake/index.html`·`llms.txt`·`llms-full.txt`.
  - `$149` 가격 바로 옆(카드) — **부가세**: 해외 결제, Gumroad 결제 화면에 표시되는 세금 기준 · **환율**: 결제 시점 카드사·Gumroad 기준(원화 약 20만 원대는 참고) · **환불**: 납품(열람·다운로드) 전 전액, 납품 후 디지털 콘텐츠로 보아 제한(같은 내용 수정 1회). 가격 안내문·FAQ·JSON-LD·`terms.html` 제7조·`llms` 동일 반영.
  - 가격 안내에 "금액은 진단·제안 기준이며 성과를 보장하지 않습니다" 문구 추가. 실제 사례와 설계 모델 구분은 유지.
- **라이브 검증(2026-12-17 06:30 UTC)**: `/`·`/pro/`·`/intake/`·`/en/`·`/en/intake/` × 1440×900·390×844 = **10회 로드 전부 200 · 콘솔 에러 0 · 가로 넘침 0px**. 신규 문구 노출 확인(선착순 2건 한정·Gumroad 결제 화면 기준·환율·환불).
- 스크린샷: `downloads/axc_geo_20261217/axc-home-pricing-cards-1440.png` · `-390.png` · `axc-home-pricing-note-1440.png` · `axc-pro-products-1440.png` · `axc-pro-products-390.png`

## 2026-12-15 — 운영 담당·문의 창구를 차수빈 본부장으로 (커밋 `7ee7234`)

- **담당**: 차수빈 · **AX 경영진단·클라우드 본부장 (24년 차)** · 판크 명함 https://panc.krsys.net/c/cmxof678i00azds6zze3tceve · godori@aidodo.kr
- **교체 범위**: 문의 메일 `ydlee@krsys.net` → `godori@aidodo.kr` 13개 파일(index·pro·intake·en·en/intake·mcp·directory·admin·404·terms·privacy·llms.txt·llms-full), 판크 명함 링크 9곳(Lino 카드 → 차수빈 카드, 라벨 「차수빈 본부장 AI 명함」), 푸터 「운영 책임 차수빈 — AX 경영진단·클라우드 본부장 (24년 차) · 판크 명함 · godori@aidodo.kr」(KO 5쪽·EN 2쪽), 개인정보 보호책임자(privacy·terms), llms.txt 운영 주체, `/en/`·`/en/intake/` 영문 운영 문구.
- **유지**: 작가 리노(Lino) 저자·방법론·저서 소개, 「케이알시스 창업자이자 의장 이영도」 신뢰 표기, 대표 승인선 문구, 법적 사업자 정보(주식회사 케이알시스 · 대표이사 이영도 · 사업자등록번호 · 주소 · 대표전화).
- **범위 제외**: `axc-aidodo/b2b/` 사본 18쪽 — 1조 담당 `b2b-aidodo` 데스크 콘텐츠의 복제본이라 이번 교체에서 제외(9쪽에 `ydlee@krsys.net`·이영도 운영 표기 잔존). B2B 본부(유진서 본부장) 교체가 `b2b-aidodo`에 반영된 뒤 재동기화하거나 `/b2b/` → `https://b2b.aidodo.kr/` 로 정리 필요.
- **라이브 검증(2026-12-15)**: `/`·`/pro/`·`/intake/`·`/en/`·`/mcp/`·`/directory/`·`/privacy.html`·`/terms.html` × 1440×900·390×844 = **16회 로드 전부 200 · 콘솔 에러 0 · 페이지 가로 넘침 0px**. 본부장 이름·판크 링크 노출 확인, `ydlee@krsys.net` 잔존 0건(위 b2b 사본 제외), `godori@aidodo.kr` 전 페이지 노출.

## 2026-12-13 — AXC 전용 도메인 개설 (aidodo.kr 대표 허브 개편에 따른 분리)

- **저장소**: `bitcard1-art/axc-aidodo` (public) · GitHub Pages `main` / root · CNAME `axc.aidodo.kr`.
- **이전 원본**: 기존 `bitcard1-art/aidodo-lino`(aidodo.kr) 루트에 있던 리노 AX 진단 사이트 전체를 그대로 복제 — `index.html`(진단서·사례·가격·자가진단·저서), `/pro/`(40·80·150만 원 신청서), `/intake/`(12분 설문), `/en/`·`/en/intake/`, `video/`, `assets/`, `mcp/`, `privacy.html`, `terms.html`, `404.html`.
- **도메인 기준 정리**: `<title>`·canonical·hreflang(ko/en/x-default)·`og:url`·`og:image`·`twitter:image` 를 `https://axc.aidodo.kr` 기준으로 교체, `sitemap.xml` 7개 URL 재작성, `robots.txt` Sitemap 교체, `llms.txt`·`llms-full.txt` 머리에 AXC/허브 관계 명시.
- **허브 연결**: 상단 내비에 「대표 허브」(`https://aidodo.kr/`), 푸터 「바로가기」에 AIDODO 대표 허브 링크. 첫 화면 eyebrow는 `AXC · 작가 리노(Lino)의 AX 경영진단`, 리드는 "axc.aidodo.kr은 AIDODO 대표 허브(aidodo.kr)에서 이어지는 AX 진단·컨설팅 사이트"로 수정.
- **기존 링크 호환**: `aidodo.kr/pro/`·`/intake/`·`/en/`·`/axc/` 는 aidodo.kr 에서 이 사이트의 같은 경로로 meta refresh + JS 이동(쿼리·해시 유지). 예전 홈 해시(`#check`·`#sample`·`#pricing`·`#cases`·`#run`·`#books`·`#documents`·`#terms`·`#faq`)도 같은 절로 연결.
- **API CORS**: `b2b-aidodo-api` `ALWAYS_ALLOWED` 에 `https://axc.aidodo.kr`·`https://www.axc.aidodo.kr` 추가 후 Render 재배포 — 프리플라이트 204·세션 probe 200, `/intake/` 접수와 통합 로그인 위젯 정상.
- **헤더**: 11개 메뉴 + KR/EN + 계정 + CTA 가 1001~1160px 에서 6px 넘치던 문제 수정(좁은 데스크톱에서 「대표 허브」·「필요 서류」·「저서」 접기).
- **검증(라이브)**: 1440·1280·1180·1024·768·390 — 가로 넘침 0px, 콘솔 에러 0. `/`·`/pro/`·`/intake/`·`/en/`·`/directory/`·`/b2b/`·`/privacy.html`·`/terms.html` 200. HTTPS 인증서 발급 완료.

## 2026-12-13 — AI 고객센터 임베드 챗봇 (cs.aidodo.kr)

- `index.html` 끝에 한 줄: `<script src="https://cs.aidodo.kr/widget.js" data-site="axc" defer></script>` — 우측 하단 「AI 상담」 → AXC 상담 AI(03) 인사 → 상담 접수·전체 화면(`https://cs.aidodo.kr/?site=axc`).
- 라이브 검증(Playwright 1440×900 · 390×844): 위젯 노출·전담 에이전트 인사말·콘솔 에러 0·페이지 오류 0·가로 넘침 0px(`scrollWidth == innerWidth`).
- 스크린샷: `work/cs-aidodo/.qa/embed8/axc-*.png`
