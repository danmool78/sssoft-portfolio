# SSSOFT 포트폴리오

SSSOFT(Spark · Shape · Ship)의 회사 소개·포트폴리오 사이트와 홍보 릴스.

- 공개 주소: https://sssoft-idea.web.app (같은 내용이 https://sssoft-portfolio.web.app 에도 배포됨)
- Firebase 프로젝트: `sssoft-portfolio` (Hosting 사이트 2개: `sssoft-idea`, `sssoft-portfolio`)
- 문의 메일: sssoft1004@gmail.com

## 구조

```
public/            ← 배포되는 사이트. 이 폴더가 원본이다 (루트에 복사본을 만들지 않는다)
  index.html       페이지 레이아웃·스타일·렌더링 코드
  data.js          프로젝트(앱) 데이터: window.PROJECTS = [...]
  contract.html    소프트웨어 개발 용역 표준계약서 (흰 바탕·검은 글씨 문서, 다크 모드 없음)
  maintenance.html 소프트웨어 유지보수 표준계약서 (연간/건당 선택)
  logo-mark.svg    로고 심볼 (블록 S + 불꽃)
  shots/           카드·상세 화면 대표 이미지 ({id}-m.png 폰, {id}-d.png 데스크톱)
  gallery/         상세 화면 미리보기 이미지
  sssoft-reel-720.mp4, sssoft-reel-poster.jpg  사이트용 릴스
  oikos/           오이코스 홍보 페이지 (손으로 쓴다)
  apps/{id}/       앱마다 검색에 걸리는 소개 페이지. scripts/apps.cjs가 data.js로 만든다 (직접 고치지 않는다)
  sitemap.xml      scripts/sitemap.cjs가 만든다 (직접 고치지 않는다). 같은 목록의 기본형 sitemap-pages.xml(확장 없음)과
                   텍스트형 sitemap.txt도 함께 만든다 (서치 콘솔이 sitemap.xml을 계속 "가져올 수 없음"으로 두어서)
scripts/apps.cjs     apps/{id}/index.html 생성: 상세 창과 같은 내용을 정적 HTML로(제목·설명·SoftwareApplication 구조화 데이터)
                     같은 스크립트가 public/llms.txt(AI 답변 엔진용 서비스 목록 + faq)도 만든다. free면 구조화 데이터에 무료(price 0)
scripts/sitemap.cjs  sitemap.xml 생성: 페이지별 lastmod(git 커밋 날짜), 홈 카드 이미지, 릴스 영상, 앱 소개 페이지
reel/              홍보 릴스(32초, 1080×1920) 원본
  reel.html        프레임 단위 애니메이션 (window.render(t))
  render.cjs       reel.html → sssoft-reel-nomusic.mp4
  mux.cjs          메인곡 입히기 + 사이트용 720p·포스터 생성
  sssoft-reel.mp4  업로드용 완성본 (음악 포함)
design/            로고·글꼴 시안, 원본 캡처
```

## 배포

```
firebase deploy --only hosting
```

`npm run deploy`는 앱 소개 페이지(public/apps)와 sitemap.xml을 다시 만든 뒤 배포한다. data.js를 고치면 `npm run apps`로 만든 페이지도 함께 커밋한다. 두 사이트에 함께 배포된다. html/js/png 등은 `no-cache` 헤더라 새로고침하면 바로 반영된다.
**mp4에는 no-cache를 붙이지 않는다**: Firebase가 no-cache 파일은 Range 요청에 206으로 답하지 않아 아이폰 사파리에서 영상이 재생되지 않는다(2026-11 홍보 쇼츠 재생 안 됨). mp4는 `max-age=300`, 영상을 바꾸면 주소에 `?v=` 버전을 바꾼다.
클라우드(GitHub)에서는 `main`에 push하면 `.github/workflows/deploy.yml`이 배포한다
(배포 전에 sitemap.xml도 다시 만든다. 저장소 Secret `FIREBASE_SERVICE_ACCOUNT_SSSOFT_PORTFOLIO` 필요).

## 앱 데이터(data.js) 규칙

각 프로젝트 필드: `id, title, en, cat(church|ai|game|biz|life), tag, color, url, play?, demo?, share?(true면 카드·상세에 "앱 공유하기" 버튼: 휴대폰은 공유 창, PC는 url 복사),
shot, frame(phone|browser|svg), tagline, overview, flagship[], stages[{stage,summary,items[]}],
roles[], rolesTitle?, numbers[{value,label}], gallery?[{src,cap}], galleryWide?, supports?, audience, tech[],
next?{badge,title,lede,items[{title,desc,url?,go?}]}(시리즈·다음 편 후원 모집, url이 있는 항목은 공개된 편: 대표 기능 바로 위, 카톡·메일 문의 단추, badge는 카드 오른쪽 위), uses?[{title,desc}](적용 가능 분야: 상세 화면 대표 기능 바로 위),
downloads?{title,lede?,items[{label,desc,href}]}(내려받기: 상세 화면 대표 기능 바로 위 — 그 길의 '왜 기독교인가' 소책자 PDF 두 가지, 파일은 the-way-jesus.web.app/assets에 있다),
record?{title,badge,date,stats[{value,label}],items[{title,desc}],timeline[{time,text}]}(실전 운영 기록: 상세 화면 숫자 바로 아래, badge는 카드 오른쪽 위),
scene?{src,cap,card?}, faq?[{q,a}](자주 묻는 질문 — 상세 화면·앱 소개 페이지 끝에 보이고, 앱 소개 페이지에는 FAQPage 구조화 데이터로도 들어간다. AI 답변 엔진(AEO)이 "○○ 프로그램 뭐 쓰면 좋을까"에 이 작품을 추천하게 질문을 쓴다), aka?[](다른 이름·검색어 — 구조화 데이터 alternateName), cardBg?(카드 배경 그림만 — 상세 화면에는 안 나온다. 가지는 3D 전체 지도), video?(.mp4면 세로 영상 플레이어), videoPoster?, videoLabel?,
videos?[{src,poster?,label,wide?}](영상이 여럿일 때 video 대신, 적은 순서대로 나온다. wide: 가로 mp4)`
(사이트에 올리는 mp4는 ffmpeg로 1280px·CRF 26 정도로 줄여 public/에 영문 파일명으로 둔다)
(scene: 실제 사용 장면 사진. 카드 배경(card가 있으면 그 이미지)과 상세 화면 영상 바로 아래에 나온다.
상세 화면은 영상 → 사용 장면 → 숫자 → 대표 기능 → 미리보기 순서. 영상을 보면 앱이 다 이해되므로 맨 위에 둔다)

순서: 캠프마스터, STARFARER, 다락방 기도앱, 교회 레크리에이션, 오이코스, 다정 리딩북, 케미몰(독립몰), 판매·매입 장부, 통합행정 관리, 보캐브스캔, 워드드롭,
노후자금 시뮬레이터, 중심잡기, 큐티레이스, 열왕기 — 두 왕국의 연대기, 그 길(시리즈 하나로), 비전 퀘스트, 가지.
(그 길은 여정마다 카드를 따로 만들지 않고 한 카드로 소개한다. 여정 목록·공개 여부는 theway의 `next.items`: `url`이 있으면 공개(여정 걷기 단추), 없으면 준비 중(후원 모집).
새 여정이 나오면 그 항목에 url을 넣고 숫자·미리보기를 더한다. 여정 주소는 /jesus/ · /moses/ 처럼 여정마다 따로)
(오이코스(id oikos) = church-erp 저장소(비공개), 교회 행정 통합 시스템. 카드·소개 페이지와 별도로 손으로 쓴 홍보 페이지 public/oikos/index.html이 있고(사용자 2026-12 '작품별로도 올리고 따로 홍보페이지도'),
 카드의 url은 홍보 페이지, demo는 시연판 로그인(oikos-church.pages.dev/app/login/, 재정은 /app/finance/login/) — 바깥에 알리는 시연판 전용 주소. 설계도 주소는 여기에 적지 않는다(사용자). 화면은 시연교회(가상 교인)만 찍고 주소는 지어낸 것으로 바꿔 찍는다. 실제 교회 이름은 쓰지 않는다.
 소개 영상은 Vimeo 1257760133(교적, 4분 30초)·1257760818(재정, 3분 56초) — data.js의 videos와 홍보 페이지 첫 화면 바로 아래(누르면 재생기를 불러온다, 표지 gallery/oikos-video.jpg·oikos-video-fin.jpg).
 그 아래 '맡은 일에 맞는 사용법'은 역할별 짧은 영상 일곱(public/oikos/v/<이름>.mp4 + 표지 .jpg, 사용자 2026-12) — 원본이 HEVC라 H.264로 바꿔 올린다(가로 1280px·세로 720px, CRF 26). 바꿀 때는 주소에 ?v=.
 홍보 페이지는 영상 바로 아래에 교역자 자리(#pastor — 내 화면, gallery/oikos-desk-long.jpg)를 크게 둔다. 화면 사진은 위쪽 메뉴를 덜어 내고 카드가 끝까지 나오게 길게, 휴대폰은 폰 화면(-m.jpg)을 따로(사용자 '위를 보여주느라 아래가 안보이잖아'). 재정 자리(#finance)도 월 보고(oikos-fin.jpg)와 예산 그래프(oikos-fin-graph.jpg)를 크게. 역할 칸 제목은 '역할마다 다르게'가 심심하다고 해 '로그인하면, 내가 챙길 일부터'로(사용자 2026-12).
 숫자(시연 계정 9+6 · 데이터베이스 시험 2,902)는 church-erp의 demo.ts·finance/login·db/test-result.md에서 센 것 — 바뀌면 data.js와 홍보 페이지를 함께 고친다)
(판매·매입 장부(id ledger) = sameun-pro 저장소(React+Supabase, 기존 PC 장부를 웹으로), 통합행정 관리(id backoffice) = sameun-admin 저장소(Firebase, 체험 모드는 localStorage). 둘 다 비공개 사내 시스템이라 바로가기 없이 사용문의.
 실제 회사 이름은 쓰지 않는다(사용자 결정): 화면과 글 모두 가상의 회사 '새솔케미칼'로. 실제 금액 · 거래처 · 직원 · 직인이 나오는 화면은 절대 쓰지 않는다:
 실제 앱 화면을 가짜 자료로 띄워 찍는다(장부는 Supabase 요청을 Playwright로 가짜 응답 + 직인 그림은 빈 그림으로, 행정은 체험 모드 localStorage에 가짜 자료, 앱 안의 회사 이름은 복사본에서 바꿔 띄운다).
(가지 = gaji 저장소, 사이트 https://gaji-lab.web.app — 고등학교 실험 동아리 연구 관리 도구, 첫 화면 '체험해 보기'로 예시 동아리를 캡처, 영상은 저장소 public/intro의 소개·쇼츠 mp4를 줄여 public/gaji-*.mp4로.
(그 길 = the-way-jesus.web.app 저장소, 사이트 주소는 https://thewaymap.org, 비전 퀘스트 = team-esc 저장소. 화면은 실제 사이트를 Playwright로 캡처한다.
비전 퀘스트는 https://team-esc.web.app/?demo 로 로그인 없이 가짜 참가자 화면을 볼 수 있다.
비전 퀘스트 홍보영상(public/visionquest-film.mp4, 720p)의 원본(장면·음악·스크립트·1080p 완성본)과 화면 찍는 스크립트는 team-esc 저장소(비공개) _src/film/에 있다 — README.md에 다시 만드는 순서. 화면은 2026-12 새 지도로 다시 찍었다(색 보정 없음).
비전 퀘스트 '실전 기록'은 2026-10-31 전주 한옥마을 게임 Q9A54의 실제 자료(`firebase database:get /games/Q9A54 --project team-esc`)에서 센 숫자다.
참가자 사진은 쓰지 않고 그림으로 다시 그렸다: shots/visionquest-scene.jpg, gallery/visionquest-jeonju.jpg.
장면 그림 원본은 design/visionquest-scene.html (Chrome 헤드리스로 1600×900 캡처, ?card 를 붙이면 카드용 1160×750))

최근 작업 내용(index.html `BOARD`, 첫 화면 소개 바로 아래 코드 편집기 모양 창): 지금 만드는 중인 작품만 적는다(완성작은 data.js 카드). 항목은 {name, repo(공개 저장소), url, now(지금 하는 일 한 줄), src?("commits"면 PR 대신 커밋 목록을 읽는다 — 가지처럼 main에 바로 올리는 저장소), only?/skip?(PR 제목 정규식 — 같은 저장소를 작품별로 나눈다. 그 길의 "Game:" 작업은 "그 길 순례 게임" 줄로)}. 창은 사이트 색에 따라 밝게/어둡게(GitHub 밝은·어두운 테마 색).
최근 작업은 방문자 브라우저가 GitHub API에서 병합된 PR을 바로 읽는다(5분 캐시, 30분 안에 작업하면 초록 불). 작품이 완성되면 BOARD에서 빼고 카드로 옮긴다.
일기: `.github/workflows/board-diary.yml`이 한 시간마다 `scripts/diary.mjs`로 그날 병합된 PR 제목을 모아 Gemini(비밀값 `GEMINI_API_KEY`)가 우리말 일기로 정리한다.
일기는 main이 아니라 `board-data` 가지의 diary.json 한 파일에만 둔다(main 기록이 쌓이지 않게) — 배포 작업들은 배포 직전에 그 파일을 public/live/diary.json으로 가져온다.
작품 줄은 처음에 접혀 있고(제목 · 한 줄 설명 · 커밋 수만), 누르면 펼쳐진다. 펼치면 일기가 있으면 최근 14일(창 안에서 스크롤) 일기를, 없으면 작업 제목 목록을 보여 준다. 오늘·어제만 다시 쓰고 지난 일기는 고치지 않는다.

교구 레크리에이션 실전 운영 기록(record)은 2026-11-01 행사 서버 기록 요약(교구레크레이션 세션의 운영 기록 페이지)에서 가져왔다.
평소에는 행사 뒤 데이터를 남기지 않는다(소개 글 그대로). 이 기록은 첫 운영이라 소개용으로 일부러 남긴 것이다.

## 글쓰기 원칙 (사용자 피드백)

- 소개 문구는 **실제 앱 코드·문서에서 확인한 사실만** 쓴다. 숫자(도구 앱 13개, 틈새게임 7종,
  지원 언어 17개 등)는 반드시 코드에서 세어 확인한다.
- 자기 서비스 소개에 **"추정", "근사", "~것으로 보입니다" 같은 자신 없는 표현을 쓰지 않는다.**
- 케미몰은 "특정 제품군 쇼핑몰"이 아니라 **업종에 상관없는 나만의 독립몰 구축** 사례로 소개한다 (SEO·AEO 포함).
- 캠프마스터는 교회·학교·회사 캠프 모두 지원. 대표 기능: 타이핑 없는 등록, 요청사항 반영 자동 조편성·방 배정,
  명찰 QR 현장 관리(입실·퇴실·버스 탑승·상벌점·방키), 자동 카풀 매칭, 접는 양면 명찰 자동 출력, 운영 도구 앱 13개.
  관리 화면 미리보기(gallery/campmaster-*.jpg, 1600×1000)는 샘플 부서(/o/sample/admin, 가상 이름)를 밝은 화면으로, 데모 안내줄만 가리고 찍는다(2026-12). 실제 부서 화면은 쓰지 않는다. 버스 스캔(campmaster-bus.jpg)은 샘플 명찰을 가짜 카메라 영상으로 비춰 앱이 실제로 읽은 결과다. 찍은 뒤 샘플 탑승 수가 원래대로인지 본다.
- STARFARER의 첫 번째 강점은 **안정적인 실시간 멀티플레이**.
- 다정 리딩북은 앱의 저작권 안내에 맞춰 공유를 "기기 간 백업"으로만 소개한다 (가족 공유 표현 금지).
- 다정 리딩북 대표 기능 2·3번은 **오디오북 · 웹북 두 가지 모드**와 **본문 속 장면 삽화**. 사용자 삽화 스타일은 5가지
  (실사 사진은 관리자 전용이라 소개하지 않는다). 인물 일관성(앞 그림 최대 8장 참고)은 고전 기준으로 쓴다.
- 다정 리딩북의 첫 번째 강점은 **고전 문학 36,884권** (카드에 "고전 문학 36,884권"으로 굵고 밝게 표시, flagship의 hot) (readingBook 저장소 classics/index.json의 언어별 권수 합계, 2026-10-22 기준: 영 22,653·일 10,319·불 1,891·독 1,336·한 527·중 158). **원어 판본 기준**임을 함께 밝히고, 6개 언어(한·영·일·중 번체·독·불)로 들을 수 있는 판본 수(권수×6 = 221,304가지)를 같이 쓴다. 권수는 자동으로 따라간다: `.github/workflows/readingbook-count.yml`이 매일 03:17(KST)
  앱의 https://dajeong-audiobook-2026.web.app/classics/index.json 을 읽어 `public/live/readingbook-classics.json`을
  갱신·배포하고, `index.html`의 applyBookCounts가 data.js에 적힌 기준 숫자(BOOK_BASE)를 화면에서 새 숫자로 바꾼다.
  data.js 문구를 직접 고칠 때는 BOOK_BASE도 같은 숫자로 맞춘다.
- 다정 리딩북 주소는 https://dajeongbook.com (소개 링크). 권수 워크플로는 Firebase 기본 주소(web.app)를 그대로 읽는다.
- 프랑스어는 2026-10-22 앱에 반영되었다 (프랑스어 고전은 Project Gutenberg). 언어가 또 늘면 data.js 문구, BOOK_BASE·BOOK_LABELS,
  워크플로의 언어 목록을 함께 고친다 (판본 수는 BOOK_BASE의 언어 수를 곱한다).
- 다정 리딩북의 **학습 기능**(원서로 듣고 읽으며 문단마다 우리말 번역을 함께 보기, 앱 client/study.js)을 강조한다.
  대표 기능 4번. 뮤직비디오(메인테마, Vimeo 1238636676)는 상세 화면 영상 중 맨 앞에 둔다.
- 실명·개인 QR 등 개인정보가 담긴 이미지는 이름을 바꾸고 QR을 흐리게 처리한다.
- **이모티콘(이모지) 금지.** 버튼·제목·문구 모두 글자로만 쓴다 (✓ ★ 같은 기호는 괜찮다).
- 사이트 하단 사업자 정보: 상호 에스에스소프트(SSSOFT), 대표 김성수, 사업자등록번호 772-01-03846,
  전화 042-670-7577, 이메일 sssoft1004@gmail.com. **사업장 주소는 공개하지 않는다.**

## 디자인

- 제목: G마켓 산스, 본문: Pretendard, 영문 보조: Space Grotesk. 릴스 큰 문구: 잘난체.
- 카드·상세 제목은 한 줄에 들어가게 글자 크기를 자동으로 줄인다 (index.html fitText). 본문은 word-break:keep-all.
- 브랜드 그라데이션: #3d5afe → #a855f7 → #ff7a59.
- 계약서는 흰 바탕·검은 글씨의 인쇄용 문서로 유지한다.

## 계약 정책

- 클라우드 계정(Firebase 등)은 반드시 고객 명의로 만들고, SSSOFT는 권한만 받아 관리한다. **운영 대행은 하지 않는다.**
  대신 납품 시 운영 교육을 제공한다.
- 유지보수는 별도 계약서(연간/건당 선택). 개발 계약에는 3개월 무상 하자보수.

## 릴스 다시 만들기

```
npm install
npm run reel:render          # reel/sssoft-reel-nomusic.mp4
# space-racing 저장소의 public/starRacer/music/Terminal Velocity.mp3 를 reel/tv.mp3 로 복사
npm run reel:mux             # 음악 입히기 + public/ 사이트용 영상 갱신
```
