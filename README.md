# Focus Todos

할 일을 추가하고, 완료 처리하고, 삭제하는 풀스택 Todo 앱입니다. React 화면이 Express API를 호출하고 MongoDB에 할 일을 저장하며, Vercel에 배포했습니다.

<img src="docs/readme/todo-list.png" width="720" alt="Focus Todos 화면: 할 일 세 건 중 한 건이 완료 처리되어 새로고침 뒤에도 유지된 모습">

[배포 앱 열기](https://full-stack-crud-app-deployment.vercel.app/) · [시연 영상 재생](https://cdn.jsdelivr.net/gh/unknownamed/Full-stack-CRUD-App-Deployment@8081b818ddddcb7ab25f1dde6f8a58135cddf226/docs/demo/playback.mp4)

<img src="docs/images/todo-desktop-demo.gif" width="720" alt="할 일 추가, 완료 처리, 삭제 후 새로고침해도 저장 상태가 유지되는 데스크톱 시연">

`React 18` · `Vite 5` · `Tailwind CSS 3` · `Express 4` · `MongoDB / Mongoose` · `Vercel`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.03.20 |
| 형태 | 소프트웨어공학 수업 개인 과제 |
| 도구 | Antigravity AI 에이전트를 활용해 요구사항 작성부터 구현·배포까지 진행 |

## 주요 기능

| 기능 | 구현 내용 |
| --- | --- |
| 할 일 추가 | 제목을 입력하면 새 항목을 저장하고 목록 상단에 표시 |
| 목록 조회 | 저장된 할 일을 생성 시각 역순으로 조회 |
| 완료 처리 | 항목을 눌러 완료 상태 전환, 체크 표시·취소선 반영 |
| 삭제 | 삭제 버튼으로 해당 항목 제거 |
| 배포 | Vercel에서 정적 프론트엔드와 `/api/*` 백엔드 라우팅 |

완료 상태는 서버에 저장되어 새로고침 뒤에도 유지됩니다. 완료 버튼은 새 항목을 만들지 않고 기존 항목의 ID로 `completed` 값만 수정합니다. 제목 없이 생성하면 400, 없는 ID를 수정하면 404를 돌려줍니다. 제목 수정, 사용자별 목록, 로그인은 구현하지 않았습니다. [React 화면](frontend/src/App.jsx) · [컨트롤러](backend/controllers/todoController.js) · [모델](backend/models/Todo.js)

```mermaid
flowchart LR
    UI[React 화면] -->|Axios /api/todos| API[Express 라우터]
    API --> Controller[Todo Controller]
    Controller --> Model[Mongoose Todo 모델]
    Model --> DB[(MongoDB)]
```

## API

| 메서드 | 경로 | 내용 |
| --- | --- | --- |
| GET | `/api/todos` | 전체 목록 |
| POST | `/api/todos` | `{ "title": "할 일" }`로 생성, 성공 시 201 |
| PUT | `/api/todos/:id` | `{ "completed": true }`로 완료 상태 변경 |
| DELETE | `/api/todos/:id` | 항목 삭제 |

## 실행 방법

Node.js와 MongoDB가 필요합니다. 아래 순서로 백엔드와 프론트엔드를 각각 실행해, 할 일 추가·완료·새로고침 후 유지를 확인했습니다. 이때 MongoDB는 로컬 임시 인스턴스를 사용했습니다.

```bash
git clone https://github.com/unknownamed/Full-stack-CRUD-App-Deployment.git
cd Full-stack-CRUD-App-Deployment/backend
npm ci
```

`backend/.env`에 자신의 DB 연결 주소를 설정합니다.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/focus_todos
PORT=5000
```

```bash
npm run dev          # 백엔드, http://localhost:5000
```

다른 터미널에서 프론트엔드를 실행합니다.

```bash
cd Full-stack-CRUD-App-Deployment/frontend
npm ci
npm run dev          # http://localhost:5173
```

로컬 프론트엔드는 `http://localhost:5000/api/todos`를 호출하고, 배포 환경에서는 `/api/todos`를 호출합니다.

## 구조

```text
├── frontend/            React + Vite + Tailwind
│   └── src/App.jsx      조회·추가·완료·삭제 요청과 화면
├── backend/
│   ├── index.js         Express 설정, 라우팅
│   ├── routes/          todoRoutes.js
│   ├── controllers/     todoController.js
│   ├── models/          Todo.js
│   └── config/db.js     MongoDB 연결
├── vercel.json          프론트엔드와 /api 경로 연결
└── LEARNING-NOTES.md    과제 지시사항
```

## 참고

- [과제 지시사항](LEARNING-NOTES.md)
- [구조와 구현 정리](result.md)
