## 2026-12-15 — /pro/ 실행 연결 문구 9대 본부 동기화 (커밋 `b1eb57a`)

- **요청**: AIDODO 9대 본부 확장 반영 — 옛 플랫폼 수 표기 정리.
- **변경**: `pro/index.html` 의 「실행 연결」 섹션 리드 **“AIDODO 6대 플랫폼” → “AIDODO 9대 본부 10개 사이트”**, 상단·CSS 주석도 같은 기준으로 정리(카드 4장은 그대로 — 실행 ①~④ 링크). 그 외 `6대` 잔존 0(전 저장소 grep).
- **검증**: `https://axc.aidodo.kr/pro/` 200 · 1440·390 콘솔 에러 0 · 가로 넘침 0px · 문구 반영 확인.

# 배포·검증 기록 — axc.aidodo.kr (bitcard1-art/axc-aidodo)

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
