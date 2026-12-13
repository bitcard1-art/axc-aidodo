# 배포·검증 기록 — axc.aidodo.kr (bitcard1-art/axc-aidodo)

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
