# TodoList 앱 ERD

## 1. 설계 원칙

- 최소 스키마로 회원가입, 로그인, 할 일 CRUD, 로그아웃을 모두 지원한다.
- 인증은 JWT 기반으로 하되, 로그아웃과 세션 무효화를 위해 `refresh_tokens` 테이블을 둔다.
- 할 일은 반드시 소유 사용자에 종속되며, 다른 사용자와 공유하지 않는다.
- 소프트 삭제는 사용하지 않고, 삭제된 할 일은 바로 제거한다.

## 2. ERD

```mermaid
erDiagram
    USERS ||--o{ TODOS : owns
    USERS ||--o{ REFRESH_TOKENS : issues

    USERS {
        bigint id PK
        varchar email UK
        varchar password_hash
        varchar name
        timestamp created_at
        timestamp updated_at
    }

    TODOS {
        bigint id PK
        bigint user_id FK
        varchar title
        boolean is_completed
        timestamp completed_at
        timestamp created_at
        timestamp updated_at
    }

    REFRESH_TOKENS {
        bigint id PK
        bigint user_id FK
        varchar token_hash UK
        timestamp expires_at
        timestamp revoked_at
        timestamp created_at
    }
```

## 3. 테이블 정의

### `users`

사용자 계정과 인증 정보를 저장하는 테이블이다.

| 컬럼 | 타입 | 제약 | 역할 |
| --- | --- | --- | --- |
| `id` | `bigint` | `PK`, `NOT NULL`, auto increment | 사용자 식별자 |
| `email` | `varchar(255)` | `NOT NULL`, `UNIQUE` | 로그인 ID, 회원가입 중복 방지 |
| `password_hash` | `varchar(255)` | `NOT NULL` | 비밀번호 해시 저장 |
| `name` | `varchar(100)` | `NULL 허용` | 선택 프로필 값, 최소 구현에서는 비워도 됨 |
| `created_at` | `timestamp` | `NOT NULL`, default current timestamp | 생성 시각 |
| `updated_at` | `timestamp` | `NOT NULL`, auto update | 수정 시각 |

### `todos`

사용자가 생성한 할 일 항목을 저장하는 테이블이다.

| 컬럼 | 타입 | 제약 | 역할 |
| --- | --- | --- | --- |
| `id` | `bigint` | `PK`, `NOT NULL`, auto increment | 할 일 식별자 |
| `user_id` | `bigint` | `NOT NULL`, `FK -> users.id`, `INDEX` | 소유 사용자 참조 |
| `title` | `varchar(200)` | `NOT NULL` | 할 일 제목 |
| `is_completed` | `boolean` | `NOT NULL`, default `false` | 완료 여부 |
| `completed_at` | `timestamp` | `NULL 허용` | 완료 처리 시각 |
| `created_at` | `timestamp` | `NOT NULL`, default current timestamp | 생성 시각 |
| `updated_at` | `timestamp` | `NOT NULL`, auto update | 수정 시각 |

### `refresh_tokens`

로그아웃과 세션 무효화를 위해 refresh token 상태를 저장하는 테이블이다.

| 컬럼 | 타입 | 제약 | 역할 |
| --- | --- | --- | --- |
| `id` | `bigint` | `PK`, `NOT NULL`, auto increment | 토큰 레코드 식별자 |
| `user_id` | `bigint` | `NOT NULL`, `FK -> users.id`, `INDEX` | 토큰 소유 사용자 참조 |
| `token_hash` | `varchar(255)` | `NOT NULL`, `UNIQUE` | 원문 refresh token 대신 해시 저장 |
| `expires_at` | `timestamp` | `NOT NULL` | 만료 시각 |
| `revoked_at` | `timestamp` | `NULL 허용` | 로그아웃 또는 강제 폐기 시각 |
| `created_at` | `timestamp` | `NOT NULL`, default current timestamp | 발급 시각 |

## 4. 관계 설명

- `users 1 : N todos`
  - 한 사용자는 여러 할 일을 가질 수 있다.
  - 각 할 일은 정확히 한 사용자에만 속한다.
  - 로그인 후 조회되는 목록은 `user_id` 기준으로 필터링한다.

- `users 1 : N refresh_tokens`
  - 한 사용자는 여러 기기 또는 여러 세션에서 로그인할 수 있다.
  - 로그아웃 시 해당 `refresh_tokens` 레코드를 `revoked_at`으로 무효화할 수 있다.
  - JWT의 access token은 짧게 유지하고, refresh token은 서버에서 상태를 관리한다.

## 5. 구현 메모

- `email`은 대소문자 정규화를 적용해 저장하는 편이 안전하다.
- `todos.title`은 비어 있을 수 없고, UI 검증과 DB 제약을 함께 둔다.
- `completed_at`은 `is_completed = true`일 때만 값이 있고, 해제 시 `NULL`로 되돌린다.
- 로그아웃은 refresh token 폐기만으로 처리하고, access token은 만료까지 자연 종료시키는 구성이 가장 단순하다.
