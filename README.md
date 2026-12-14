# 🎄 크리스마스 익명 편지 | 프론트엔드

로그인 없이 내 냥트리를 만들고, 친구가 달아준 물고기 편지를 **12월 25일 00시(KST)**에 열어보는 모바일 중심 웹 서비스입니다. 작성자는 별칭을 사용할 수 있고, 입력한 이름은 공개 트리에 바로 표시됩니다. 편지 본문은 공개 시각 이후에 트리 주인만 읽을 수 있습니다.

[배포 사이트](https://christmas-letter-web.vercel.app/) · [백엔드 저장소](https://github.com/yeon0131/christmas-letter-api)

## 📱 서비스 화면

| 냥트리 만들기 | 친구의 공개 트리 | 트리 주인 관리 화면 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/mobile-home.png" alt="모바일 홈의 냥트리 만들기 화면" width="225"> | <img src="docs/screenshots/mobile-public-tree.png" alt="친구의 공개 트리와 선물 편지 보내기 버튼" width="225"> | <img src="docs/screenshots/mobile-owner-tree.png" alt="도착한 물고기 편지와 공개 링크 복사 버튼이 보이는 관리 화면" width="225"> |

배포와 동일한 프론트엔드 코드의 모바일 화면입니다. 공개 트리와 관리 화면에는 예시 이름과 편지 데이터를 사용했습니다.

## ✉️ 사용자 흐름

1. **트리 만들기** · 내 이름을 입력하면 공개 링크와 비밀 관리 링크를 받습니다.
2. **링크 공유하기** · 친구에게는 공개 링크를 보냅니다. 카카오톡 등에서는 서비스 미리보기가 표시됩니다.
3. **편지 남기기** · 친구가 표시 이름, 물고기 장식, 편지 내용을 입력하면 트리에 장식과 이름이 달립니다.
4. **편지 열기** · 공개 시각이 지난 뒤 관리 화면에서 물고기 장식을 눌러 본문을 읽습니다.

## 🛠️ 구현 포인트

- **모바일 레이아웃** · 크레파스풍 이미지와 CSS 반응형 레이아웃을 적용했습니다. [공용 트리 컴포넌트](src/components/ChristmasTree.jsx)를 공개·관리 화면에서 재사용하며, 장식이 많아지면 화면에는 최근 10개와 나머지 개수를 표시합니다.
- **카운트다운** · 서버의 `revealAt`을 받아 일·시·분·초를 브라우저에서 매초 갱신합니다. 실제 열람 권한은 서버의 잠금 상태와 관리 키로 결정됩니다. [Countdown.jsx](src/components/Countdown.jsx)
- **로그인 없는 관리** · 관리 키는 브라우저 `localStorage`에 보관합니다. 다른 기기에서 관리 링크를 열면 URL의 `#key`를 읽어 저장한 뒤 주소창에서 제거하고, 관리 API에는 `X-Tree-Admin-Key`로 전달합니다. [OwnerTreePage.jsx](src/pages/OwnerTreePage.jsx) · [storage.js](src/storage.js)
- **외부 링크 공유** · 최초 HTML에 Open Graph 제목·설명·이미지를 넣어 공유 서비스가 읽을 수 있도록 했습니다. 공개 링크에는 미리보기 갱신을 위한 버전 값을 붙입니다. [index.html](index.html)
- **직접 접속과 오류 처리** · Vercel에서 SPA 경로를 `index.html`로 연결해 공유 링크로 바로 접근할 수 있게 했습니다. API 요청부에는 제한 시간과 오류 메시지 처리를 두고, 조회에 실패하면 다시 시도할 수 있습니다. [vercel.json](vercel.json) · [api.js](src/api.js)

## 🧰 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| UI | ![React 19](https://img.shields.io/badge/React%2019-149ECA?style=flat-square&logo=react&logoColor=white) ![React Router 7](https://img.shields.io/badge/React%20Router%207-CA4245?style=flat-square&logo=reactrouter&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white) |
| 빌드 및 배포 | ![Vite 8](https://img.shields.io/badge/Vite%208-5B45D0?style=flat-square&logo=vite&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-222222?style=flat-square&logo=vercel&logoColor=white) |
| API 연동 | Fetch API → ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-417613?style=flat-square&logo=springboot&logoColor=white) REST API |

## ▶️ 로컬 실행

Node.js 22.12 이상을 권장합니다. 설치 후 아래 명령을 실행합니다.

```bash
npm ci
npm run dev
```

기본 개발 주소는 `http://localhost:5173`입니다. 로컬 백엔드는 [백엔드 README](https://github.com/yeon0131/christmas-letter-api#readme)의 `demo` 프로필로 실행할 수 있습니다.

### 환경변수

| 환경변수 | 용도 |
| --- | --- |
| `VITE_API_BASE_URL` | API 서버 주소. 기본값은 `http://localhost:8080`이며, 변경할 때는 [.env.example](.env.example)을 참고해 `.env.local`에 설정합니다. |

### 주요 경로

| 경로 | 화면 |
| --- | --- |
| `/` | 서비스 소개 및 트리 생성 |
| `/tree/:slug` | 공개 트리 조회 및 편지 작성 |
| `/my-tree/:slug` | 트리 관리 및 공개 이후 편지 열람 |

### 검증 명령

```bash
npm run build   # 프로덕션 번들 생성
npm run lint    # ESLint 검사
```
