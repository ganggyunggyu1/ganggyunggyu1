<h1 align="center">강경규</h1>

<p align="center">
웹과 자동화를 만드는 사람<br>
매일 하던 귀찮은 일, 버튼 하나로 줄여요.
</p>

<p align="center">
<a href="https://my-blog-ivory-nine.vercel.app">블로그</a>　　<a href="https://velog.io/@qwzx16">velog</a>　　<a href="https://www.linkedin.com/in/gyunggyugang">LinkedIn</a>
</p>

<br>

안녕하세요, 강경규예요. 화면부터 서버까지 웹을 만들고, 사람이 손으로 되풀이하던 일을 자동화로 바꿔요. 필요하면 ESP32 보드에 선도 직접 이어요.

<br>

## 其ノ壹　마케팅팀을 돕는 도구

마케팅팀은 키워드마다 참고할 글을 찾아 복사해 두고, 원고를 쓰고, 하나씩 올렸어요. 올린 다음에는 네이버에 키워드를 다시 쳐 보고 결과를 시트에 옮겨 적었고요.

그 순서를 따라가면서 원고와 이미지를 만드는 도구, 정한 시간에 올리는 도구, 검색에 몇 번째로 나오는지 시트에 적는 도구를 차례로 만들었어요.

### 다붓

업체마다 다른 말투와 참고 자료를 저장해 두고 원고와 이미지를 만들어요. 원고를 쓸 모델은 AI 회사 8곳의 20개 가운데서 골라요.

'원고만'을 골라도 이미지까지 만들어지던 때가 있었어요. 화면이 고른 값을 서버에 보내지 않고 있었거든요. 고친 뒤 같은 요청을 보내니 이미지를 만드는 횟수가 다섯 번에서 0번이 됐어요.

`Vue 3` `Python` `FastAPI` `MongoDB`

### 바이로

정한 시간에 글을 올리고, 접수만 된 글과 정말 올라간 글을 나눠 보여 줘요.

예전에는 글 번호를 못 받으면 실패로 보고 다시 올렸어요. 그러면 같은 글이 여러 번 올라갈 수 있었어요. 그래서 올리기 전에 기록부터 남기게 고쳤어요. 번호가 안 오면 최신 글에서 게시판과 제목, 시각이 맞는 글을 찾고, 못 찾으면 다시 올리지 않고 '확인 필요'로 남겨요. 올리는 부분만 가짜로 바꿔 같은 상황을 돌려 보니, 다섯 번 올리려던 것이 한 번이 됐어요.

`Next.js` `BullMQ` `Redis` `MongoDB` `Playwright`

### [노출지기](https://blog-cron-bot-production.up.railway.app/landing)

올린 글이 네이버 검색에 나오는지 확인해요. 쓰던 구글 시트는 그대로 두고, 거기 적힌 키워드로 검색해서 노출 여부와 순위, 글 주소를 채워요. 다 끝나면 메신저로 알려 줘요.

적은 값은 시트에서 다시 읽어 칸마다 맞춰 봐요. 하나가 실패해도 끝난 것은 남기고, 못 한 것만 따로 알려요.

`Next.js` `MongoDB` `Playwright` `Google Sheets` `Docker` `Railway`

### [Ply](https://ply-browser.vercel.app)

채팅으로 일을 맡기는 업무용 브라우저예요. 열어 둔 페이지를 요약하고, 위의 세 도구를 한 창에서 써요. macOS와 Windows에서 돌아가요.

목록을 불러오는 사이에 계정을 바꾸면 앞 계정의 목록이 뒤늦게 뜰 수 있었어요. 그래서 답이 왔을 때 계정이 바뀌어 있으면 그 답은 버려요.

`Electron` `TypeScript` `GitHub Actions`

<br>

## 其ノ貳　행사장과 일상에서 쓰는 웹

### 포토카드 키오스크

쿠폰 바코드를 태블릿에 비추면 옆 기계에서 포토카드가 나와요. 제주의 행사장에서 썼어요. 보드와 릴레이 배선, 펌웨어, 태블릿 화면, 쿠폰을 확인하는 서버까지 혼자 만들었어요.

같은 쿠폰으로 요청이 몰려도 한 번만 통과해요. 블루투스가 끊기면 1초 간격으로 세 번까지 다시 이어요. 카드가 나온 직후에 쿠폰을 계속 비추고 있으면 "이미 사용된 바코드"가 떴어요. 읽자마자 멈추고 완료 안내를 더 길게 보여 주도록 하루에 세 번 고쳤어요.

브라우저로 보드를 움직인 방법은 [블로그에 적어 뒀어요](https://my-blog-ivory-nine.vercel.app/posts/web-bluetooth-hardware-control).

`Next.js` `MongoDB` `ESP32` `Web Bluetooth`

### 사라도령

제주 설화 속 사라도령과 글이나 목소리로 이야기하는 웹이에요. 외주로 만들어 행사에서 쓰였어요. 시작 버튼을 한 번 누르면 말로 대화가 이어지고, 답을 읽어 주는 동안에는 마이크가 꺼져요.

AI가 답 대신 안전 검사 문구를 보낼 때가 있었어요. 그런 답이나 빈 답은 버리고 다음 모델에게 같은 질문을 해요. 하루에 쓸 요청 수와 예산도 정해 뒀어요. 코드를 올릴 때마다 E2E 테스트 140개가 돌아요.

`React` `TypeScript` `Express` `Playwright` `Railway`

### [LifeArchiveCalendar](https://life-calendar-theta.vercel.app)

몇 년 전 어느 주를 보려고 달력을 한 달씩 넘기지 않아도 돼요. 10년을 한눈에 펼쳐 놓고 연, 월, 주로 점점 가까이 들여다봐요. 하루의 기분과 한 줄 일기를 적을 수 있고, 기록은 쓰는 사람의 브라우저에만 남아요. 링크를 누르면 바로 써 볼 수 있어요.

`Next.js` `Jotai` `Framer Motion` `PWA`

### 전시 AR 도슨트

2024년에 [광주비엔날레](https://playar.syrup.co.kr/culture/index.html#/ready)와 [파주 임진각](https://playar.syrup.co.kr/culture/index.html#/paju)에서 쓴 휴대폰 전시 안내예요. 파주 쪽에는 Three.js를 썼어요. 지금도 휴대폰을 세로로 들고 열면 볼 수 있어요.

`Vue` `Three.js`

### 그 밖에

**빈집 찾기.** 지도에서 빈집과 빈 땅을 찾는 서비스예요. 서버를 혼자 만들고 웹과 앱이 같은 서버를 쓰게 했어요.<br>
`NestJS` `MongoDB` `React` `React Native`

**마감 상품 예약.** 손님 웹과 사장님 웹의 화면을 만들었어요. 앱에서는 뒤로 가기와 로그인, 위치 권한이 웹과 이어지게 했어요.<br>
`React` `TanStack Query` `Expo`

**[Image Transform](https://image-transform-six.vercel.app).** 브라우저에서 사진 모서리를 끌어 모양을 바꾸고, 여러 장을 한꺼번에 내려받아요.<br>
`React` `OpenCV` `Konva`

<br>

## 其ノ參　쓰는 기술

<table>
<tr><td nowrap><b>화면</b></td><td>TypeScript, React, Next.js, Vue 3, React Native, Expo, Electron, Tailwind CSS, Jotai, TanStack Query</td></tr>
<tr><td nowrap><b>서버</b></td><td>Node.js, NestJS, Express, Python, FastAPI</td></tr>
<tr><td nowrap><b>데이터</b></td><td>MongoDB, Redis, PostgreSQL, Prisma</td></tr>
<tr><td nowrap><b>자동화</b></td><td>Playwright, BullMQ, Google Sheets</td></tr>
<tr><td nowrap><b>배포</b></td><td>Docker, Railway, Vercel, GitHub Actions, AWS S3, CloudFront</td></tr>
<tr><td nowrap><b>기기</b></td><td>ESP32, Web Bluetooth</td></tr>
</table>

요즘은 Claude Code와 Codex에게 일을 나눠 맡겨요. 한쪽이 만들면 다른 쪽이 검토하고, 마지막에는 제가 화면을 직접 열어 확인해요.

<br>

## 其ノ肆　만들면서 쓴 글

- [Web Bluetooth API로 브라우저에서 하드웨어 제어하기](https://my-blog-ivory-nine.vercel.app/posts/web-bluetooth-hardware-control)　2025.12
- [SSE 스트리밍으로 AI 채팅 구현하기](https://my-blog-ivory-nine.vercel.app/posts/sse-streaming-ai-chat)　2025.12
- [하이브리드 앱, 지금 시작한다면 React Native + Expo가 편하더라](https://my-blog-ivory-nine.vercel.app/posts/react-native-expo)　2025.10
- [Tailwind를 이용한 효율적인 React Component 관리](https://my-blog-ivory-nine.vercel.app/posts/tailwind-merge-cva-clsx)　2025.10
- [프론트엔드 아키텍처, 기존 폴더 구조에서 FSD로](https://my-blog-ivory-nine.vercel.app/posts/fsd-posting)　2024.05

2023년부터 공부하며 적은 글은 [velog](https://velog.io/@qwzx16)에 있어요.

<br>

<p align="center">🍩</p>
