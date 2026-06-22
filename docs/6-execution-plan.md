# TodoList 앱 개발 실행계획

## 전제

- 제품 요구사항은 [1-prd.md](/Users/smartsub_playground/projects/todo-app/docs/1-prd.md)를 따른다.
- 데이터 구조는 [2-erd.md](/Users/smartsub_playground/projects/todo-app/docs/2-erd.md)를 따른다.
- API 계약은 [3-api-spec.yaml](/Users/smartsub_playground/projects/todo-app/docs/3-api-spec.yaml)를 따른다.
- 화면 구성과 사용자 흐름은 [5-wireframe.md](/Users/smartsub_playground/projects/todo-app/docs/5-wireframe.md)를 따른다.
- 기술 스택은 `frontend: React + Vite + TypeScript + TailwindCSS`, `backend: Node.js + Express + JavaScript + pg`, `db: Supabase PostgreSQL`, `auth: JWT + refresh token`이다.

## Task 0: 환경 세팅

### 세부 작업 목록

- [ ] 저장소 기본 구조를 점검하고 `frontend`, `backend`, `docs`의 역할을 확정한다.
- [ ] 프론트엔드 Vite 앱을 생성하고 TypeScript 템플릿을 적용한다.
- [ ] 백엔드 Node 프로젝트를 생성하고 기본 `package.json`을 작성한다.
- [ ] 프론트엔드 의존성을 설치한다.
- [ ] `react`, `react-dom` 설치를 확인한다.
- [ ] `typescript`, `vite` 설치를 확인한다.
- [ ] `tailwindcss`, `postcss`, `autoprefixer` 설치를 확인한다.
- [ ] `react-router-dom` 설치를 확인한다.
- [ ] 필요 시 `axios` 또는 `fetch wrapper` 도입 여부를 결정한다.
- [ ] 백엔드 의존성을 설치한다.
- [ ] `express` 설치를 확인한다.
- [ ] `pg` 설치를 확인한다.
- [ ] `cors` 설치를 확인한다.
- [ ] `dotenv` 설치를 확인한다.
- [ ] `jsonwebtoken` 설치를 확인한다.
- [ ] `bcrypt` 또는 `bcryptjs` 중 하나를 선택해 설치한다.
- [ ] `nodemon`을 개발 의존성으로 추가한다.
- [ ] 프론트엔드 폴더 구조를 생성한다.
- [ ] `frontend/src/pages`
- [ ] `frontend/src/components`
- [ ] `frontend/src/services`
- [ ] `frontend/src/hooks`
- [ ] `frontend/src/layouts`
- [ ] `frontend/src/types`
- [ ] 백엔드 폴더 구조를 생성한다.
- [ ] `backend/src/routes`
- [ ] `backend/src/controllers`
- [ ] `backend/src/services`
- [ ] `backend/src/db`
- [ ] `backend/src/middlewares`
- [ ] `backend/src/utils`
- [ ] `backend/src/config`
- [ ] TailwindCSS 초기 설정 파일을 생성한다.
- [ ] 글로벌 CSS와 Tailwind 지시문이 적용된 엔트리 스타일 파일을 만든다.
- [ ] 프론트엔드 라우터 엔트리 파일을 만든다.
- [ ] 백엔드 서버 엔트리 파일과 앱 분리 파일을 만든다.
- [ ] `.env.example` 파일을 프론트/백엔드 각각 작성한다.
- [ ] 프론트엔드 환경변수 키 `VITE_API_BASE_URL`을 정의한다.
- [ ] 백엔드 환경변수 키 `PORT`, `DATABASE_URL`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `ACCESS_TOKEN_EXPIRES_IN`, `REFRESH_TOKEN_EXPIRES_IN`, `FRONTEND_URL`를 정의한다.
- [ ] 프론트엔드 `package.json` 스크립트 `dev`, `build`, `preview`를 정리한다.
- [ ] 백엔드 `package.json` 스크립트 `dev`, `start`를 정리한다.
- [ ] 로컬 실행 순서를 문서화한다.
- [ ] 프론트엔드 개발 서버 실행을 확인한다.
- [ ] 백엔드 개발 서버 실행을 확인한다.

### 예상 소요 시간

- 3~5시간

### 완료 기준(Definition of Done)

- 프론트엔드와 백엔드 프로젝트가 각각 로컬에서 실행된다.
- TailwindCSS가 프론트엔드에서 정상 동작한다.
- 백엔드에서 `.env`를 읽어 기본 서버가 뜬다.
- 필요한 환경변수 목록이 문서화되어 있다.
- 폴더 구조와 실행 스크립트가 이후 작업을 시작할 수 있을 정도로 정리되어 있다.

### 다음 Task로 넘어가기 전 확인사항

- 프론트엔드 `npm run dev`와 백엔드 `npm run dev`가 각각 오류 없이 실행되는가
- `.env.example`이 실제 필요한 키를 빠뜨리지 않았는가
- 프론트/백엔드 포트 충돌이 없는가
- TailwindCSS 기본 스타일 적용 여부를 브라우저에서 확인했는가

---

## Task 1: DB & 백엔드

### 세부 작업 목록

- [ ] Supabase 프로젝트를 생성하고 연결 문자열을 확보한다.
- [ ] DB 마이그레이션 전략을 정한다.
- [ ] 초기 SQL 파일 또는 수동 실행용 SQL 스크립트를 작성한다.
- [ ] `users` 테이블 생성 SQL을 작성한다.
- [ ] `todos` 테이블 생성 SQL을 작성한다.
- [ ] `refresh_tokens` 테이블 생성 SQL을 작성한다.
- [ ] `users.email UNIQUE` 제약을 추가한다.
- [ ] `todos.user_id INDEX`를 추가한다.
- [ ] `refresh_tokens.user_id INDEX`를 추가한다.
- [ ] `refresh_tokens.token_hash UNIQUE` 제약을 추가한다.
- [ ] 외래키 삭제 정책을 정한다.
- [ ] `todos.completed_at`와 `todos.is_completed`의 일관성 규칙을 문서화한다.
- [ ] 샘플 데이터 없이 빈 초기 스키마로 시작할지 결정한다.
- [ ] 백엔드 DB 연결 모듈을 구현한다.
- [ ] 연결 실패 시 로그와 종료 정책을 정한다.
- [ ] Express 앱 초기 설정을 구현한다.
- [ ] JSON body parser 설정
- [ ] CORS 허용 origin 설정
- [ ] health check 엔드포인트 추가
- [ ] 404 핸들러 추가
- [ ] 전역 에러 핸들러 추가
- [ ] 인증 유틸을 구현한다.
- [ ] 비밀번호 해시 함수 구현
- [ ] 비밀번호 비교 함수 구현
- [ ] access token 발급 함수 구현
- [ ] refresh token 발급 함수 구현
- [ ] refresh token 해시 함수 구현
- [ ] JWT 인증 미들웨어 구현
- [ ] 현재 사용자 추출 로직 구현
- [ ] 저장소 또는 서비스 계층을 구현한다.
- [ ] user 조회/생성 로직 구현
- [ ] todo 조회/생성/수정/삭제 로직 구현
- [ ] refresh token 생성/조회/폐기 로직 구현
- [ ] `POST /auth/signup` 구현
- [ ] 이메일 중복 체크 로직 추가
- [ ] 비밀번호 해싱 후 사용자 생성 처리
- [ ] `POST /auth/login` 구현
- [ ] 자격 증명 검증 처리
- [ ] refresh token 저장 처리
- [ ] `POST /auth/refresh` 구현
- [ ] 저장된 refresh token 조회 및 폐기 여부 검증
- [ ] 새 access token, refresh token 재발급 처리
- [ ] 기존 refresh token 회전 전략 적용 여부 결정
- [ ] `POST /auth/logout` 구현
- [ ] 대상 refresh token 폐기 처리
- [ ] `GET /auth/me` 구현
- [ ] `GET /todos` 구현
- [ ] 현재 사용자 기준 목록 조회
- [ ] `POST /todos` 구현
- [ ] 제목 검증과 생성 처리
- [ ] `GET /todos/{todoId}` 구현
- [ ] 소유권 검증 추가
- [ ] `PATCH /todos/{todoId}` 구현
- [ ] 제목 수정 처리
- [ ] 완료 토글 시 `completed_at` 반영
- [ ] `DELETE /todos/{todoId}` 구현
- [ ] 요청 유효성 검사를 구현한다.
- [ ] 이메일 형식 검증
- [ ] 비밀번호 길이 검증
- [ ] todo 제목 필수값 검증
- [ ] todo 제목 최대 길이 검증
- [ ] path parameter 정수 변환 검증
- [ ] 응답 스키마를 OpenAPI 명세와 맞춘다.
- [ ] 공통 에러 응답 포맷을 맞춘다.
- [ ] `curl` 또는 Postman 컬렉션으로 API 수동 테스트를 작성한다.
- [ ] 인증 성공/실패 케이스를 검증한다.
- [ ] todo CRUD 전체 흐름을 검증한다.

### 예상 소요 시간

- 1.5~2.5일

### 완료 기준(Definition of Done)

- ERD의 3개 테이블이 Supabase에 생성되어 있다.
- OpenAPI 명세에 정의된 핵심 인증/할 일 API가 모두 구현되어 있다.
- 인증이 필요한 엔드포인트에서 JWT 검증이 동작한다.
- refresh token 저장과 로그아웃 시 무효화가 동작한다.
- 잘못된 입력과 인증 실패에 대해 명세에 맞는 에러 응답이 반환된다.

### 다음 Task로 넘어가기 전 확인사항

- 회원가입 → 로그인 → 목록 조회 → 할 일 추가 → 완료 토글 → 삭제 → 로그아웃 흐름이 API 레벨에서 모두 검증되었는가
- 다른 사용자의 todo를 조회/수정/삭제하지 못하도록 소유권 체크가 구현되었는가
- `refresh_tokens` 폐기 후 재사용이 차단되는가
- CORS와 환경변수가 프론트엔드 연동을 막지 않는가

---

## Task 2: 프론트엔드

### 세부 작업 목록

- [ ] 앱 라우팅 구조를 정의한다.
- [ ] 세션 확인/부트스트랩 화면 라우트 추가
- [ ] 회원가입 라우트 추가
- [ ] 로그인 라우트 추가
- [ ] 메인 todo 대시보드 라우트 추가
- [ ] 인증 레이아웃을 구현한다.
- [ ] 앱 공통 레이아웃을 구현한다.
- [ ] 상단 바 컴포넌트를 구현한다.
- [ ] 상태 배너 컴포넌트를 구현한다.
- [ ] 공통 로딩 인디케이터를 구현한다.
- [ ] 인증 상태 저장 방식을 결정한다.
- [ ] access token 저장 위치 구현
- [ ] refresh token 저장 위치 구현
- [ ] 앱 시작 시 저장값 복원 로직 구현
- [ ] 로그아웃 시 저장값 삭제 로직 구현
- [ ] API 클라이언트 기반 코드를 만든다.
- [ ] base URL 설정
- [ ] 공통 headers 설정
- [ ] bearer token 주입 처리
- [ ] 401 인터셉트 또는 재시도 처리
- [ ] auth API 함수 구현
- [ ] signup 호출 함수
- [ ] login 호출 함수
- [ ] logout 호출 함수
- [ ] refresh 호출 함수
- [ ] me 호출 함수
- [ ] todo API 함수 구현
- [ ] listTodos 호출 함수
- [ ] createTodo 호출 함수
- [ ] getTodo 호출 함수
- [ ] updateTodo 호출 함수
- [ ] deleteTodo 호출 함수
- [ ] 세션 확인/초기 진입 화면을 구현한다.
- [ ] refresh token 존재 시 복구 로직 연결
- [ ] 복구 실패 시 로그인 이동 처리
- [ ] 회원가입 화면을 구현한다.
- [ ] 이메일 입력 필드 구현
- [ ] 비밀번호 입력 필드 구현
- [ ] 이름 입력 필드 구현
- [ ] 폼 제출 상태 구현
- [ ] 성공 후 로그인 화면 이동 처리
- [ ] 로그인 화면을 구현한다.
- [ ] flash message 영역 구현
- [ ] 인증 실패 메시지 표시 구현
- [ ] 로그인 성공 후 메인 이동 처리
- [ ] Todo 메인 화면 기본 골격을 구현한다.
- [ ] 현재 사용자 정보 표시 구현
- [ ] 새 todo 입력 영역 구현
- [ ] 진행 중 목록 섹션 구현
- [ ] 완료 목록 섹션 구현
- [ ] 빈 상태 메시지 구현
- [ ] 생성 중/조회 중 상태 구현
- [ ] Todo 아이템 컴포넌트를 구현한다.
- [ ] 체크박스 구현
- [ ] 제목 표시 구현
- [ ] 삭제 버튼 구현
- [ ] 완료 상태 스타일 분기 구현
- [ ] 삭제 확인 모달을 구현한다.
- [ ] 취소 버튼 처리
- [ ] 삭제 확정 처리
- [ ] 생성/수정/삭제 후 목록 동기화 전략을 구현한다.
- [ ] 낙관적 업데이트 적용 여부를 결정한다.
- [ ] 폼 검증과 에러 매핑을 구현한다.
- [ ] TailwindCSS 반응형 UI를 적용한다.
- [ ] 모바일 `360px+` 기본 배치 적용
- [ ] `sm` 브레이크포인트 조정
- [ ] `md` 브레이크포인트 조정
- [ ] `lg` 브레이크포인트 조정
- [ ] 접근성 기본사항을 반영한다.
- [ ] label과 input 연결
- [ ] 포커스 링 스타일 추가
- [ ] 오류 메시지의 읽기 순서 점검
- [ ] 키보드 탭 이동 순서 점검

### 예상 소요 시간

- 1.5~2.5일

### 완료 기준(Definition of Done)

- 와이어프레임에 정의된 핵심 화면이 모두 구현되어 있다.
- 로그인 전후 라우팅과 세션 복원 흐름이 동작한다.
- Todo 생성, 완료 토글, 삭제가 UI에서 동작한다.
- 모바일부터 데스크톱까지 레이아웃이 깨지지 않는다.
- 오류 상태와 로딩 상태가 사용자에게 명확히 표시된다.

### 다음 Task로 넘어가기 전 확인사항

- 모바일 뷰포트 `360px`에서 인증 화면과 메인 화면이 사용 가능한가
- `401` 발생 시 refresh → 재시도 흐름이 UI에서 자연스럽게 처리되는가
- 폼 검증 메시지가 API 에러와 중복 충돌하지 않는가
- 체크박스 토글과 삭제 모달이 키보드로도 조작 가능한가

---

## Task 3: 연동 & 테스트

### 세부 작업 목록

- [ ] 프론트엔드 API base URL을 실제 백엔드 서버로 연결한다.
- [ ] `.env` 값과 실제 실행 URL이 일치하는지 점검한다.
- [ ] 회원가입 흐름을 실제 서버와 검증한다.
- [ ] 로그인 흐름을 실제 서버와 검증한다.
- [ ] 로그인 직후 목록 자동 조회를 검증한다.
- [ ] 로그아웃 후 로그인 화면 복귀를 검증한다.
- [ ] 인증 실패 시나리오를 검증한다.
- [ ] 잘못된 이메일 로그인
- [ ] 잘못된 비밀번호 로그인
- [ ] 가입되지 않은 이메일 로그인
- [ ] 만료된 access token 시나리오를 검증한다.
- [ ] 폐기된 refresh token 시나리오를 검증한다.
- [ ] todo 기능 시나리오를 검증한다.
- [ ] 빈 목록 진입
- [ ] 첫 todo 생성
- [ ] 여러 todo 생성
- [ ] 완료 토글
- [ ] 완료 해제 토글
- [ ] 삭제 모달 취소
- [ ] 삭제 모달 확정 후 삭제
- [ ] 새로고침 후 상태 유지
- [ ] 다른 사용자 계정으로 로그인 시 데이터 분리 확인
- [ ] 에러 처리 UX를 다듬는다.
- [ ] 네트워크 실패 메시지 점검
- [ ] 서버 오류 메시지 점검
- [ ] 중복 제출 방지 점검
- [ ] 버튼 로딩 상태 점검
- [ ] 데이터 정합성을 확인한다.
- [ ] 완료 토글 시 `is_completed`, `completed_at` 일관성 확인
- [ ] 사용자별 데이터 격리 확인
- [ ] 삭제 후 DB 반영 확인
- [ ] 로그아웃 후 refresh token 폐기 확인
- [ ] 테스트 체크리스트를 문서화한다.
- [ ] 백엔드 핵심 API 체크리스트 작성
- [ ] 프론트엔드 주요 흐름 체크리스트 작성
- [ ] 가능하면 간단한 자동 테스트를 추가한다.
- [ ] 최소 1개 인증 관련 테스트
- [ ] 최소 1개 todo 흐름 관련 테스트
- [ ] 성능과 사용성을 점검한다.
- [ ] 초기 로딩 체감 확인
- [ ] 불필요한 중복 API 호출 여부 확인
- [ ] 모바일 입력 UX 확인
- [ ] 긴 목록 스크롤 UX 확인
- [ ] 콘솔 에러와 서버 로그를 정리한다.

### 예상 소요 시간

- 1~1.5일

### 완료 기준(Definition of Done)

- PRD의 핵심 사용자 스토리 전부가 실제 브라우저와 실제 DB 연결 상태에서 동작한다.
- 인증/권한/에러 처리의 주요 엣지 케이스가 검증되었다.
- 새로고침 후에도 세션과 목록 상태가 기대대로 유지된다.
- 주요 버그가 정리되었고, 배포 가능한 수준의 안정성을 확보했다.

### 다음 Task로 넘어가기 전 확인사항

- 수동 테스트 체크리스트를 최소 1회 완주했는가
- 치명적인 버그 없이 `회원가입 -> 로그인 -> 추가 -> 완료 -> 삭제 -> 로그아웃`이 가능한가
- 브라우저 콘솔 에러와 백엔드 런타임 에러가 남아 있지 않은가
- 배포 전 필요한 환경변수 값이 모두 준비되어 있는가

---

## Task 4: 배포

### 세부 작업 목록

- [ ] 프론트엔드와 백엔드의 배포 단위를 분리해 정리한다.
- [ ] 백엔드의 Vercel 배포 전략을 확정한다.
- [ ] Express를 Vercel에서 구동할 엔트리 구조를 정리한다.
- [ ] 필요 시 `vercel.json` 작성 여부를 결정한다.
- [ ] 서버리스 환경에서 상태 없는 동작 전제를 점검한다.
- [ ] CORS 허용 도메인에 프론트 production URL을 반영한다.
- [ ] 프론트엔드의 Vercel 배포 전략을 확정한다.
- [ ] production build를 로컬에서 검증한다.
- [ ] `VITE_API_BASE_URL`을 production API URL로 설정한다.
- [ ] 프론트엔드 Vercel 프로젝트를 생성 또는 연결한다.
- [ ] 백엔드 Vercel 프로젝트를 생성 또는 연결한다.
- [ ] 프론트엔드 환경변수를 설정한다.
- [ ] 백엔드 환경변수를 설정한다.
- [ ] Supabase 연결 문자열을 production 값으로 설정한다.
- [ ] `JWT_SECRET`, `JWT_REFRESH_SECRET`을 production 값으로 설정한다.
- [ ] 배포를 실행한다.
- [ ] 백엔드 배포 성공 여부를 먼저 확인한다.
- [ ] 프론트엔드 배포 성공 여부를 확인한다.
- [ ] production DB 연결을 검증한다.
- [ ] production URL에서 회원가입을 검증한다.
- [ ] production URL에서 로그인을 검증한다.
- [ ] production URL에서 목록 조회를 검증한다.
- [ ] production URL에서 todo 추가를 검증한다.
- [ ] production URL에서 완료 토글을 검증한다.
- [ ] production URL에서 삭제를 검증한다.
- [ ] production URL에서 로그아웃을 검증한다.
- [ ] 운영 이슈 대비 항목을 점검한다.
- [ ] 잘못된 CORS 설정 여부 확인
- [ ] Vercel 환경변수 누락 여부 확인
- [ ] production 로그 확인 경로 정리
- [ ] 롤백 또는 재배포 절차를 간단히 기록한다.

### 예상 소요 시간

- 0.5~1일

### 완료 기준(Definition of Done)

- 프론트엔드와 백엔드가 각각 Vercel에 배포되어 있다.
- 프론트엔드가 프로덕션 백엔드와 정상 통신한다.
- 프로덕션 환경변수가 모두 적용되어 있다.
- 실제 배포 URL에서 핵심 사용자 흐름이 동작한다.

### 다음 Task로 넘어가기 전 확인사항

- 마지막 Task이므로 종료 전 확인사항으로 간주한다.
- 프로덕션 URL과 환경변수 키 목록이 정리되어 있는가
- 배포 후 브라우저에서 인증과 todo 기능이 모두 동작하는가
- 추후 유지보수를 위해 배포 절차와 주의사항이 문서화되어 있는가

---

## 권장 진행 순서 요약

1. Task 0에서 프로젝트 실행 기반을 먼저 만든다.
2. Task 1에서 DB 스키마와 API 계약을 코드로 확정한다.
3. Task 2에서 와이어프레임 기준 UI를 구현한다.
4. Task 3에서 실제 서버와 UI를 붙여 품질을 안정화한다.
5. Task 4에서 Vercel에 프론트/백엔드를 각각 배포한다.

## 총 예상 소요 시간

- 약 4.5일 ~ 7.5일
- 1인 개발자 기준, 문서가 이미 준비된 상태에서의 MVP 구현 일정이다.
