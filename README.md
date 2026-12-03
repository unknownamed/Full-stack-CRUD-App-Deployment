# Focus Todos

**할 일 추가·완료 처리·삭제를 구현한 개인 풀스택 CRUD 및 배포 실습입니다.**

React 화면에서 Express API를 호출하고, MongoDB에 할 일을 저장합니다. Antigravity AI 에이전트를 활용해 요구사항 작성부터 구현·배포까지 진행한 프로젝트입니다.

[배포 앱 열기](https://full-stack-crud-app-deployment.vercel.app/) · [초기 요구사항](LEARNING-NOTES.md) · [구조와 구현 정리](result.md)

## 동작 미리보기

<img src="docs/images/todo-desktop-demo.gif" width="720" alt="할 일 추가, 완료 처리, 삭제를 보여주는 데스크톱 데모">

[시연 영상 재생](https://cdn.jsdelivr.net/gh/unknownamed/Full-stack-CRUD-App-Deployment@8081b818ddddcb7ab25f1dde6f8a58135cddf226/docs/demo/playback.mp4)

> 로컬에서 저장소의 프론트엔드·백엔드와 임시 MongoDB를 실행해 캡처했습니다. 할 일 추가 → 완료 처리 → 삭제 흐름이며, 배포 앱과 같은 소스입니다.

`React 18` · `Vite 5` · `Tailwind CSS 3` · `Express 4` · `MongoDB / Mongoose`

## 완료 체크가 새로고침 뒤에도 남는 과정

할 일에 ‘발표 자료 확인’을 입력하면 브라우저가 제목을 서버로 보내고, 서버가 저장한 항목을 응답합니다. 이후 완료 버튼을 누를 때는 새 할 일을 만들지 않고 기존 항목의 ID와 `completed` 값으로 수정합니다. 목록을 다시 열면 서버가 생성 시각의 역순으로 돌려준 항목에서 저장된 상태를 읽습니다.

| 요청 | 저장소에서 바뀌는 것 | 확인할 응답 |
| --- | --- | --- |
| 제목을 넣어 생성 | 제목을 가진 문서 한 건 생성 | `201`과 생성한 항목 |
| 기존 ID의 완료 상태 수정 | 해당 문서의 `completed` 값 | `200`과 변경 후 항목 |
| 제목 없이 생성하거나 없는 ID 수정 | 저장할 제목 또는 수정할 문서가 없음 | 각각 `400`, `404` |

동작을 추적할 때는 화면의 버튼 이벤트에서 시작해 라우트, 컨트롤러, MongoDB 모델 순으로 읽으면 됩니다. 새로고침 직후의 목록과 버튼을 누른 직후의 목록이 어디에서 오는지 연결해 볼 수 있습니다. [React 화면](frontend/src/App.jsx) · [요청 처리](backend/controllers/todoController.js) · [저장 모델](backend/models/Todo.js)

## 주요 기능

| 기능 | 구현 내용 |
| --- | --- |
| 할 일 추가 | 제목을 입력하면 새 항목을 저장하고 목록 상단에 표시 |
| 목록 조회 | 저장된 할 일을 생성 시각 역순으로 조회 |
| 완료 처리 | 항목을 눌러 완료 상태 전환, 체크 표시·취소선 반영 |
| 삭제 | 삭제 버튼으로 해당 항목 제거 |
| 배포 | Vercel에서 정적 프론트엔드와 `/api/*` 백엔드 라우팅 |

## 요청 흐름

```mermaid
flowchart LR
    UI[React 화면] -->|Axios /api/todos| API[Express 라우터]
    API --> Controller[Todo Controller]
    Controller --> Model[Mongoose Todo 모델]
    Model --> DB[(MongoDB)]
```

## 로컬 실행

Node.js와 접근 가능한 MongoDB가 필요합니다. 두 터미널에서 백엔드와 프론트엔드를 각각 실행합니다.

### 1. 백엔드

```bash
git clone https://github.com/unknownamed/Full-stack-CRUD-App-Deployment.git
cd Full-stack-CRUD-App-Deployment/backend
npm ci
```

`backend/.env`를 만들고 **자신의 DB 연결 주소**를 설정합니다.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/focus_todos
PORT=5000
```

```bash
npm run dev
```

### 2. 프론트엔드

```bash
cd Full-stack-CRUD-App-Deployment/frontend
npm ci
npm run dev
```

표시된 개발 서버 주소를 엽니다. 기본 주소는 `http://localhost:5173`이며, 로컬 프론트엔드는 `http://localhost:5000/api/todos`를 호출합니다.

## API

| 메서드 | 경로 | 내용 |
| --- | --- | --- |
| GET | `/api/todos` | 전체 목록 |
| POST | `/api/todos` | `{ "title": "할 일" }`로 생성, 성공 시 201 |
| PUT | `/api/todos/:id` | `{ "completed": true }`로 완료 상태 변경 |
| DELETE | `/api/todos/:id` | 항목 삭제 |

현재 수정 API는 **완료 상태만 변경**합니다. 제목 수정·사용자별 목록·로그인 기능은 구현되어 있지 않습니다.

## 코드 살펴보기

- [화면과 상태 관리](frontend/src/App.jsx): 조회·추가·완료·삭제 요청과 UI
- [API 진입점](backend/index.js): Express 설정과 라우팅
- [Todo 라우터](backend/routes/todoRoutes.js) / [컨트롤러](backend/controllers/todoController.js)
- [데이터 모델](backend/models/Todo.js): 제목, 완료 여부, 생성·수정 시각
- [배포 설정](vercel.json): 프론트엔드와 API 경로 연결
