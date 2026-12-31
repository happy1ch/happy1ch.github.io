# 문경 행복한교회 홈페이지 변경 이력 (CHANGELOG)

`happy1ch/happy1ch.github.io` 저장소의 **모든 수정 기록을 한 파일에 모은 단일 이력표**입니다.
누가 · 어디를 · 무엇 때문에 고쳤는지 이 표 하나로 확인합니다.

- 공개 주소: <https://happych.org/> (옛 주소 <https://happy1ch.github.io/>는 301로 자동 연결)
- 저장소: <https://github.com/happy1ch/happy1ch.github.io>
- 이 파일을 관리하는 주체: **피클(Happy Choi)** — 목사님의 AI 비서

---

## 1. 누가 수정했는가 (수정자 표기)

| 표기 | 뜻 |
|---|---|
| `피클(Happy Choi)` | 목사님의 AI 비서 피클이 작업한 수정 (커밋 작성자가 `happy1ch`로 남는 경우 포함) |
| `최성광 목사님` | 목사님이 직접 수정한 건 |
| `외부 AI(Cursor·Grok·ChatGPT 등)` | 다른 AI 도구가 만든 코드를 목사님이 반영한 건 — **어떤 AI인지 괄호에 적습니다** |
| `자동화(GitHub Actions)` | 예배 영상 자동 반영 등 스크립트가 자동으로 커밋한 건 |

> 외부 AI가 홈페이지를 고칠 때는 이 파일의 표에도 한 줄 남겨 주세요. 나중에 "이 문구를 누가 왜 바꿨지?"를 되짚을 때 이 표만 보면 됩니다.

---

## 2. 기록 규칙

1. **수정할 때마다 표 맨 위에 한 줄**을 추가합니다. (최신이 위)
2. 커밋 메시지는 `종류(영역): 내용` 형식 — 예: `feat(gospel): 5번 카드 회개·의탁 문구 다듬기`, `fix(sp6): 음색 번호 오타 수정`.
3. **공개 저장소입니다.** 실명·전화번호·주소·비밀번호·API 키를 이 파일에 적지 않습니다. (교회 대표 정보는 이미 공개된 범위만)
4. 페이지를 새로 만들거나 지운 경우 **3번 '현재 구조' 표도 함께 고칩니다.**
5. 큰 개편은 커밋 해시 옆에 `상세` 칸에 한 줄 설명을 덧붙입니다.
6. 검토만 하고 반영하지 않은 초안은 '변경 이력'이 아니라 **5번 '진행 중·대기'** 에 적습니다. (라이브 반영과 초안을 섞지 않습니다)

---

## 3. 현재 구조 (2026-12-11 기준)

| 경로 | 페이지 | 성격 |
|---|---|---|
| `/index.html` | 교회 메인(허브) | 공개 · 예배 영상·주보·바로가기 |
| `/about.html` | 교회 소개 | 공개 |
| `/pastor.html` | 담임목사 소개 | 공개 |
| `/gallery.html` | 교회 사진 | 공개 |
| `/gospel/` | 디지털 복음 전도지(길거리용) | 공개 · QR 배포용 |
| `/gospel/newcomer.html` | 새가족·방문자용 심층 복음 안내 | 공개 |
| `/christmas/` | 성탄 복음 카드 8장 | 공개 · 글자 카드, 한 장씩 보기 |
| `/guide/` | 목회자 AI 따라하기 가이드 허브 | 공개 |
| `/54th/` | 고려신학대학원 54회 동기회 가이드북 | 공개 |
| `/sp6.html` | 커즈와일 SP6 반주 사운드 가이드 | 공개 |
| `/shorts.html` | 1분 설교 쇼츠 | 공개 |
| `/obs-overlay.html` | OBS 자막 오버레이 | 공개 |
| `/30years-pastors.html` | 30년 장기목회 30인 연구 | 공개 |
| `/voice-lab/` | 바른소리 목회연구소 음성 진단 | 공개 |
| `/passport/` | 여권사진 스튜디오 | 공개(도구) |
| `/privacy.html` | 개인정보 처리방침 | 공개 |
| `/images/` | 이미지·OG 카드·QR | 자산 |
| `/sitemap.xml` | 검색엔진용 페이지 목록 | 자산 (2026-12-16 신규) |
| `/robots.txt` | 검색 로봇 수집 규칙 | 자산 (2026-12-16 신규) |
| `/86704d1e59ad70c89986dec15762a2e4.txt` | IndexNow 소유 확인 키 파일(네이버·빙 즉시 통보용) | 자산 (2026-12-16 신규) |

배포: `main` 브랜치에 푸시하면 GitHub Actions(`.github/workflows/deploy.yml`)가 GitHub Pages로 자동 배포합니다. 설교 영상은 같은 워크플로가 주일·수요 스케줄에 맞춰 자동으로 최신화합니다. (2026-12-20: 설교 선별 개선본 업로드가 `.github/workflows/deploy-2.yml`로 들어와 구 `deploy.yml`은 수동 비활성화 상태이고, 현재는 `deploy-2.yml`이 배포·스케줄을 담당 — 파일명 정리 대기)

---

## 4. 변경 이력

| 날짜 | 수정자 | 위치 | 무엇을 했나 | 커밋 |
|---|---|---|---|---|
| 2026-12-31 | 피클(Happy Choi) | `gospel/index.html` | **초대 CTA에서 ‘전화하기’ 버튼 제거** — 목사님 지시 "홈페이지 전화하기는 빼줘"·"이번 전도지에"대로 초대 섹션 `.cta-row`의 전화하기 버튼(`tel:` 링크)만 삭제. 남은 두 버튼(💛 카카오톡 채널로 문의하기·교회 홈페이지 열기)이 모바일 390px에서는 전체 폭 세로 1열, 760px 이상에서는 같은 폭 2열(균등)로 서도록 `.cta-row` 기본을 `minmax(0,1fr)` 1열·`@media(min-width:760px)`를 `repeat(2,minmax(0,1fr))`로 정리하고 홈페이지 버튼의 `wide`(전체 폭)와 미사용 `.cta.call` 스타일·빈 `tel:` 클릭 추적 리스너를 제거(JS 오류 없음). QR·검토 메모 제거, 이미지 3장, `gospel-stats`·`?ref=` 추적(카카오·기도문 복사), 푸터 `newcomer.html` 링크, 줄바꿈·읽기 호흡 유지. `gospel/newcomer.html`의 전화·문자 버튼은 지시 범위 밖이라 그대로 둠 | 이 커밋 |
| 2026-12-31 | 피클(Happy Choi) | `gospel/index.html` | **디지털 복음 전도지 줄바꿈·읽기 호흡 다듬기(본문·성경 인용 문구는 그대로)** — 목사님 피드백 "자연스럽게 읽히도록, 끊어짐이 느껴지지 않도록 배열하고, 간단한 구절은 붙이고 의미가 구분되는 지점에서 줄을 바꾸거나 다른 효과"대로 모바일 390px에서 문장을 토막내던 수동 `<br />`를 정리. ① 제목(h1·h2)은 의미 단위 두 줄로 정리(「하나님이 먼저 / 오셨습니다」·「복음은 기쁨으로 / 들어 올립니다」·「그것이 믿음입니다」·「함께 걷겠습니다」는 한 줄), 크기를 유동(vw)으로 맞춰 360~430px에서도 고아 단어 없이 같은 흐름 ② 짧은 문장은 한 줄로 붙이고(`하나님이 먼저 손을 내미셨습니다.`·`빚이 사라진 자리에서 끝나지 않습니다.`) 문단은 뜻이 바뀌는 곳(주장→적용, 율법→복음, 십자가→부활)에서만 분리 ③ 성경 구절 14곳은 개역개정 문구를 한 글자도 바꾸지 않고 대구·전환 지점에만 호흡을 나눔 — 롬 6:23·엡 2:8·롬 5:1·벧전 1:3·빌 3:12(우리말 풀이)·요 1:12는 두 절 사이 `.vbreak` 숨 고르기 간격, 나머지는 절 경계에서만 줄바꿈 ④ 기도문 4문단(죄인 고백·은혜 감사·십자가 의탁·자녀·소망·아멘)을 소리 내어 읽는 호흡으로 재배열(③ 안에 `.pbreak`, 아멘은 골드 별도 줄), 복사 버튼 텍스트는 그대로 ⑤ `details` 안의 성경 인용은 세리프 인용 문단 + 작은 출처(`.ref`)로 구분 ⑥ 핵심 문장 한 곳씩에만 절제된 골드 밑줄 강조(`.mark`) — 「하나님이 계셔야 할 자리」·「곧 죄입니다」·「거저 건네시는 선물」·「가장 기쁜 맡김」, 4번 화면 「지금 이대로 오셔도 됩니다.」는 골드 ⑦ 하단 바 `#nextbar` 높이 76→62px(버튼 터치 영역 46px 유지), 문단 여백·`text-wrap: balance/pretty` 정리. QR·검토 메모 제거 상태, 이미지 3장, OG/Twitter, `gospel-stats`·`?ref=` 추적, 카카오·전화·홈페이지·푸터 링크 모두 그대로. 본문 텍스트 DOM 대조 결과 공백 제외 100% 동일 | 이 커밋 |
| 2026-12-31 | 피클(Happy Choi) | `gospel/index.html` · `images/gospel-rope-*.jpg` · `images/og-gospel.jpg` | **디지털 복음 전도지 v3 전면 교체 (목사님 새 디자인)** — 큰 문장 한 화면씩 읽는 「당신에게 던져진 구원의 밧줄」(시작·빈자리·스스로는·먼저 오신 하나님·기쁨과 소망·밧줄을 쥐게 하시는 분·맡기는 믿음·기도·초대)으로 교체. 목사님 지시대로 마지막 초대 섹션의 QR 블록(`.qr`)과 검토용 메모(`details.review`) 삭제. base64 이미지 5개(1.8MB) → 고유 JPEG 3장(`gospel-rope-hero.jpg`·`gospel-rope-sunrise.jpg`·`gospel-rope-hands.jpg`, 합 0.93MB)만 `../images/` 상대경로로 분리(중복 1장·QR PNG 제거). 초대 CTA: 전화 + 카카오톡 채널 문의(`pf.kakao.com/_xlJrxmX`, `data-track="kakao_channel"`) + 교회 홈페이지(`https://happych.org/`)로 정리, 푸터에 `교회 공식 홈페이지`(`../index.html`)·`새가족·교회 방문자용 안내`(`newcomer.html`)·개역개정 출처 링크. 헤드에 `canonical`·`og:*`·`twitter:*`(제목 「당신에게 던져진 구원의 밧줄 \| 문경 행복한교회」, `og-gospel.jpg`) 복원하고 OG 카드를 새 제목·`happych.org/gospel`로 재생성. `gospel-stats` 집계 연결(`?src=` 우선 `?ref=` 호환, `#prayerText` 기도 카드가 보일 때 완독 1회, `tel`·`kakao_channel`·`copy_prayer` 클릭 share 집계). 성경 인용 14곳 개역개정 대조 완료(수정 없음) | 이 커밋 |
| 2026-12-23 | 피클(Happy Choi) | `index.html` | **실시간 예배 라이브 직결 카드 + 최근 설교 공개 편집본 갱신** — 「말씀을 다시 듣기」 맨 위에 `실시간 예배 라이브 보기` 카드 추가. 주 버튼은 유튜브 공식 채널 라이브(`https://www.youtube.com/@happy1ch/live`) 새 탭 직결(자동화·예약 불필요, 공개 라이브가 켜지는 순간 바로 연결), 안내 1줄 `예배 시간에 공개 라이브가 시작되면 바로 연결됩니다 · 평소에는 아래 최신 설교를 들으실 수 있어요.` 함께 추가. 사이트 안 `live_stream` 임베드는 라이브가 없을 때 「이 동영상은 볼 수 없습니다」가 뜨는 것을 확인해 넣지 않고, 링크 하나만 두어 깨지지 않게 함. 이어서 `workflow_dispatch` 1회로 최근 설교 카드를 그동안 `일부 공개`로 바뀌어 재생되지 않던 라이브 원본 3편에서 현재 공개된 편집본 3편(`7yWaIwk1dxk` 12-20 주일오전 · `rShIoecPODg` 12-20 주일오후 · `wf7ifeK1Gyw` 12-16 수요기도회)으로 교체, 대표 영상(`#sermon-iframe`)도 `7yWaIwk1dxk`로 변경 | 이 커밋 · 실행 `51329548634` |
| 2026-12-20 | 피클(Happy Choi) · 최성광 목사님 | `index.html` · `.github/workflows/deploy-2.yml` | **설교 영상 선별 개선 — 라이브·요약본 중복 시 요약본 우선** — 제목 키(`korean_key`)에서 `[라이브]` 등 대괄호 태그를 빼고 한글 앞 5글자로 묶으며, 같은 설교(제목 키가 같거나 · 같은 날 같은 예배 시간대이거나 · 같은 날 같은 성경 본문(책·장)이고 한쪽이 라이브·한쪽이 편집본)에 요약(편집)본이 있으면 `[라이브]`는 내리고 요약본만 남김(라이브만 있으면 라이브 유지). 최종 목록은 날짜 내림차순 정렬, 1번째를 `#sermon-iframe` 대표 영상으로. 현재 `index.html` 카드에서 12-16 수요 `[라이브]`(`-fuov8ePXSM`)를 빼고 요약본(`wf7ifeK1Gyw`)만 남긴 뒤 12-13 주일오전(`dRC7Y9FEKTM`)을 채워 반영. 개선본(`downloads/deploy.yml`)은 목사님 GitHub 업로드로 `.github/workflows/deploy-2.yml`에 반영됨(구 `deploy.yml`과 별개 파일). 18:20 수동 실행(`workflow_dispatch`, 실행 `50606842916`) success — 로그에서 `merge` 4건(12-16 수요 `wf7ifeK1Gyw` 유지·`-fuov8ePXSM` 제외, 12-06 오후 `4B4F6YZy_b4` 유지·`EC2AXSLqTDo` 제외, 12-06 오전 `leBw--JoTmw` 유지·`2GJ3xTP1KxI` 제외, 12-02 수요 `s-tJJf3eK7Y` 유지·`vBCvEkEtmsI` 제외)과 카드 4장(`nucsBtDGhcQ`·`8c18cCKJkVg`·`wf7ifeK1Gyw`·`dRC7Y9FEKTM`) 확인, `index.html` 변경 없음. 이름이 같은 구 `deploy.yml`은 피클이 수동 비활성화(`disabled_manually`), 현재 `deploy-2.yml`만 `active` | 이 커밋 · `2659bd4` (목사님 업로드) |
| 2026-12-20 | 피클(Happy Choi) | `.github/workflows/deploy.yml` | **유튜브 RSS 503 대비 폴백 추가** — RSS(`videos.xml`)에 `<yt:videoId>`가 없으면 `@happy1ch/streams`·`/videos` 페이지의 `ytInitialData`에서 최근 설교를 수집(제목 날짜 → 상대 시간 → `publishDate` 순으로 날짜 판정, 라이브 우선, 한글 5글자 중복 제거). 목사님 GitHub 업로드로 반영 후 수동 실행(`workflow_dispatch`, 실행 50598308847)에서 `Update sermon video`·`Deploy to GitHub Pages` 모두 success 확인 | `3513cf8` (목사님 업로드) |
| 2026-12-20 | 피클(Happy Choi) | `index.html` | **유튜브 RSS 503 장애로 누락된 주일 라이브 반영** — RSS가 503을 내 05:42Z 스케줄 실행이 건너뛴 뒤, `@happy1ch/streams`·`/videos`에서 최신 설교를 추려 오늘 주일 라이브 2편(`nucsBtDGhcQ`「참된 믿음」·`8c18cCKJkVg`「종의 형제로 오신 하나님」)과 직전 설교 2편으로 `#sermon-iframe`·최근 설교 카드 4장을 갱신 | 이 커밋 |
| 2026-12-18 | 외부 AI(Cursor·Grok) | `christmas/` | 글자 카드 v2를 `main`과 합침. 링크·OG·공유 주소를 `happych.org`로 맞춤(`?src=christmas-web` 유지). 누가복음 2:11을 개역개정 그대로 「곧 그리스도 주시니라」로 고침 | 이 커밋 |
| 2026-12-16 | 피클(Happy Choi) | `sitemap.xml`·`robots.txt` 신규, 나머지 HTML | **검색엔진 등록 기반 마련** — ① 공개 14쪽을 담은 `sitemap.xml` 신규(대표 주소 `happych.org` 기준, `lastmod`·`changefreq`·`priority` 포함) ② `robots.txt` 신규 — 전체 허용 + `Sitemap:` 한 줄, `/54th/`(동기회 회의록·회비 장부·회원 주소록)·`/passport/`·`/my homepage/`(개인 사진)만 검색 차단 ③ `sp6.html`·`30years-pastors.html`·`voice-lab/`·`obs-overlay.html`·`shorts.html`·`privacy.html`에 `canonical`·`og:url` 추가 ④ `index.html`에 교회 구조화 데이터(JSON-LD, `Church`) 추가 | 이 커밋 |
| 2026-12-16 | 피클(Happy Choi) | 전체 11개 HTML | **대표 주소를 `happych.org`로 통일** — `index.html`·`about.html`·`pastor.html`·`gallery.html`·`gospel/`·`gospel/newcomer.html`·`christmas/`·`guide/`·`sp6.html`·`30years-pastors.html`·`voice-lab/`의 `canonical`·`og:url`·`og:image`·`og:image:secure_url`·`twitter:image`를 `https://happych.org/...`로 변경. 페이지 안의 교회 홈·내부 링크, 공유 링크(`SHARE_URL`·복사용 주소)·음성 진단 공유 문구도 같은 주소로 맞춤. QR 이미지에 인쇄된 옛 주소 안내 문구(alt)와 옛 이력 기록은 그대로 둠 | 이 커밋 |
| 2026-12-11 | 외부 AI(Cursor·Grok) | `christmas/` | 성탄 카드 v2 — 그림 대신 HTML 글자 카드. 너비에 맞춰 다시 흐르고, 넘길 때 방향에 맞춰 슬라이드. 위 안내 문구를 빼고 화살표와 1/8만 둠. 8번은 QR 대신 복음 버튼(`?src=christmas-web`), 넓은 화면에서만 작은 QR. WebP 카드 그림 삭제(OG jpg는 유지) | 이 커밋 |
| 2026-12-11 | 외부 AI(Cursor·Grok) | `christmas/` | 성탄 복음 카드 8장 웹 페이지 추가. 휴대폰은 한 장씩 넘기기(스와이프·이전/다음·1/8·키보드 화살표), 넓은 화면은 가운데 보기, 전체 카드 보기. 아래 1분 복음(`?src=christmas-web`)·성탄 예배·카카오톡 채널·공유. 카드는 무손실 WebP. 기존 페이지는 수정하지 않음 | 이 커밋 |
| 2026-12-11 | 피클(Happy Choi) | `gospel/index.html` | **전도지 v2 라이브 승격** — `draft.html` v2 본문을 `index.html`에 반영, 검색 차단(`noindex`) 태그 제거, OG·canonical을 `https://happy1ch.github.io/gospel/`로 정합, 카카오톡 채널 버튼·방문 추적(`gospelTrack`, ?src= 유입) 적용. 승격 후 중복 초안 파일 `draft.html` 삭제(이력은 커밋에 보존) | 이 커밋 |
| 2026-12-10 | 피클(Happy Choi) | `gospel/draft.html`·`gospel/newcomer.html` | 교회 연결 영역에 카카오톡 채널 버튼·안내 문구 추가(모바일 390px·인쇄 7쪽 유지 확인) | 이 커밋 |
| 2026-12-10 | 피클(Happy Choi) | `CHANGELOG.md` | 이 이력 파일 신설 (규칙·구조·최근 이력 정리) | `0bcfbe0` |
| 2026-12-10 | 피클(Happy Choi) | `images/og-gospel.jpg`·`images/favicon.png` | 전도지 공유 카드(1200×630)·홈 아이콘(512) 신규 | 이 커밋 |
| 2026-12-10 | 피클(Happy Choi) | `gospel/draft.html` | 전도지 v2 개선 초안(검토용·색인 제외) | 이 커밋 |
| 2026-12-10 | 최성광 목사님 | `gospel/index.html` | 전도지 성경 인용 32건 개역개정 전문 복원, 카드뉴스 문구 개선 | `3bc09fd` |
| 2026-12-10 | 자동화(GitHub Actions) | `index.html` | 최신 설교 영상 반영 (주일·수요 스케줄 자동) | `46692e6` 등 |
| 2026-12-10 | 최성광 목사님 | `index.html` | 허브 푸터 문구 다듬기 | `882c943` |
| 2026-12-10 | 최성광 목사님 | `guide/` | 목회자 AI 따라하기 가이드 허브 1호 시안 공개 | `33b82a6` |
| 2026-12-06 | 피클(Happy Choi) | `gospel/index.html` | 모바일 세로형 5장 복음 카드뉴스 첫 화면 추가 | `c7f72c1` |
| 2026-11-30 | 최성광 목사님 | `gospel/index.html` | 밧줄 이미지 하단 페이드를 종이색으로 마감 | `daae8eb` |
| 2026-11-30 | 최성광 목사님 | `gospel/index.html` | 상단 바 불투명도 보정 — 스크롤 시 본문 비침 제거 | `c05dc7b` |
| 2026-11-30 | 최성광 목사님 | `gospel/index.html` | 길거리 전도지 첫 화면·내용 전면 개편 | `15b6d68` |
| 2026-11-30 | 최성광 목사님 | `gospel/newcomer.html` | 새가족 전도지 절 제목 대비 보정 | `3a2425d` |
| 2026-11-30 | 최성광 목사님 | `gospel/index.html` | 성경구절 인용 박스 모서리·역본 표기 색상 정돈 | `5844de1` |
| 2026-11-30 | 최성광 목사님 | `gospel/` 2종 | 개역개정 성경구절 본문·장절 보강 | `6aaa339` |
| 2026-11-13 | 피클(Happy Choi) | `voice-lab/` | 목회자 음성 종합 정밀 진단표·원클릭 검사 UI 전면 고도화 | `535983b` |
| 2026-11-12 | 피클(Happy Choi) | `passport/` | 여권 사진 마스터 스튜디오 구축, 사모님 여권사진 완성본 | `367a045` |
| 2026-11-12 | 피클(Happy Choi) | `images/insta-editorial/` | 2026 에디토리얼 감성 카드뉴스 6장 세트 | `8698940` |
| 2026-11-12 | 피클(Happy Choi) | `images/insta/` | 인스타그램 카드뉴스 전도지 6장 완본 | `0aa9cb8` |
| 2026-11-12 | 피클(Happy Choi) | `gospel/`, `images/` | 복음 일러스트 2종 및 QR코드 탑재 | `7b1c05b` |
| 2026-11-12 | 피클(Happy Choi) | `gospel/newcomer.html` | 새가족·교회 방문자용 심층 복음 페이지 추가 | `f268081` |
| 2026-11-12 | 피클(Happy Choi) | `gospel/index.html` | 개혁주의 디지털 복음 전도지 신규 배포 | `bab4894` |
| 2026-11-11 | 피클(Happy Choi) | `voice-lab/` | 바른소리 목회연구소 음성 진단 앱 출시 (기준 음성 047) | `abe3071` |
| 2026-11-10 | 최성광 목사님·피클 | `54th/` | 제27차 총회 회의록 초안·수정 회계 결산 반영 | `44c0a0b` |
| 2026-11-10 | 최성광 목사님·피클 | `54th/` | 주소록 노회 이동·노회별 회원 수 정정 | `b69c070` `adcfb9a` `cfe1c51` |
| 2026-11-10 | 최성광 목사님·피클 | `54th/` | 회비 납부 통계·4년 연속 납부자·명예의 전당 추가 | `1b191d2` |
| 2026-11-10 | 최성광 목사님·피클 | `54th/` | 공개 가이드북·헌법·29쪽 공식 표지 PDF 배포 | `a7ae605` |
| 2026-11-02 | 피클(Happy Choi) | `sp6.html` | SP6 공식 실측 음색 번호 전수 최신화 | `c6ba504` |
| 2026-11-02 | 피클(Happy Choi) | `shorts.html` | 1분 설교 쇼츠 프로토타입, 목사님 프레임 중앙 정렬 | `edc7b97` `0538886` |
| 2026-11-02 | 피클(Happy Choi) | `30years-pastors.html` | 30년 장기목회 30인 설교·목회 디자인 전수조사 공개 | `53b727d` |
| 2026-11-02 | 피클(Happy Choi) | `obs-overlay.html` | OBS 실시간 자막 오버레이 프로토타입 | `f039766` |
| 2026-11-02 | 피클(Happy Choi) | `sp6.html` | SP6 노하우 2탄(프로 비기 6선)·반주용 사운드 가이드 | `c653125` `ddbceea` |
| 2026-10-24~ | 자동화(GitHub Actions) | `index.html` | 설교 영상 자동 반영 (주일 5회·수요 2회 스케줄) | 다수 |

---

## 5. 진행 중 · 대기 (라이브 미반영)

| 날짜 | 상태 | 내용 |
|---|---|---|
| 2026-12-20 | **파일 정리 대기** | 설교 선별 개선 워크플로가 `.github/workflows/deploy-2.yml`로 업로드되어 수동 실행(`50606842916`) 검증 완료. 이름이 같은 구 `deploy.yml`은 피클이 수동 비활성화(`disabled_manually`)해 현재 `deploy-2.yml`만 active. GitHub 앱 토큰에 `workflows` 권한이 없어 피클은 워크플로 파일 수정 불가 → 목사님이 `downloads/deploy.yml`을 `.github/workflows/deploy.yml`에 덮어쓰기로 다시 올리거나 `deploy-2.yml`을 `deploy.yml`로 저장하고 `deploy-2.yml`을 삭제한 뒤, `deploy.yml`을 다시 활성화(`gh workflow enable deploy.yml`)하면 됨 |
| 2026-12-10 | **개통 대기** | 전도지 방문 통계 수집 엔드포인트(`GOSPEL_STATS_ENDPOINT`). 대시보드는 비공개 서재 `do-happy1ch.vercel.app/gospel-stats.html` |

---

## 6. 되돌리기

잘못된 수정은 커밋 단위로 되돌립니다.

```bash
git revert <커밋해시>     # 그 수정만 취소하는 새 커밋 (공개 저장소에 안전)
git log --oneline -n 20   # 최근 이력 확인
```
