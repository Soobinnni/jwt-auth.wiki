## 에러 코드

| 코드                            | 설명           |
|-------------------------------|--------------|
| `USER_ALREADY_EXISTS`         | 이미 가입된 사용자   |
| `UNSUCCESSFUL_AUTHENTICATION` | 로그인 실패       |
| `INVALID_TOKEN`               | 유효하지 않은 토큰   |
| `TOKEN_EXPIRED`               | 토큰 만료        |
| `ACCESS_DENIED`               | 접근 권한 없음     |
| `NOT_FOUND_USER`              | 사용자를 찾을 수 없음 |
| `INVALID_INPUT`               | 입력 데이터 오류    |


### 인증 관련 API

#### 1. 사용자 로그인

- **URL**: `POST /login`
- **설명**: 사용자명과 비밀번호로 로그인하여 JWT 토큰 발급
- **Request Body**:

```json
{
  "username": "admin",
  "password": "admin123"
}
```

- **Response (성공)**:

```json
{
  "accessToken": "eyJhbGciOiJIUzM4NCJ9...",
  "refreshToken": "eyJhbGciOiJIUzM4NCJ9..."
}
```

- **Response (실패)**:

```json
{
  "error": {
    "code": "UNSUCCESSFUL_AUTHENTICATION",
    "message": "아이디 또는 비밀번호가 올바르지 않습니다."
  }
}
```

#### 2. 토큰 갱신

- **URL**: `POST /refresh-token`
- **설명**: Refresh Token을 사용하여 새로운 토큰 쌍 발급
- **Request Body**:

```json
{
  "accessToken": "eyJhbGciOiJIUzM4NCJ9...",
  "refreshToken": "eyJhbGciOiJIUzM4NCJ9..."
}
```

- **Response (성공)**:

```json
{
  "accessToken": "eyJhbGciOiJIUzM4NCJ9...",
  "refreshToken": "eyJhbGciOiJIUzM4NCJ9..."
}
```

### 사용자 관리 API


#### 3. 사용자 회원가입

- **아이디**: 2-50자, 필수
- **비밀번호**: 8-20자, 영문자+숫자 조합, 필수
- **닉네임**: 1-30자, 필수

- **URL**: `POST /users`
- **설명**: 새로운 사용자 계정 생성
- **인증**: 불필요
- **Request Body**:

```json
{
  "username": "testuser",
  "password": "password123",
  "nickname": "테스트유저"
}
```

- **Response (성공)**:

```json
{
  "userId": 1,
  "username": "testuser",
  "nickname": "테스트유저",
  "role": "일반 사용자"
}
```

#### 4. 관리자 권한 부여

- **URL**: `PATCH /admin/users/{userId}/roles`
- **설명**: 특정 사용자에게 관리자 권한 부여
- **인증**: 관리자 권한 필요
- **Headers**: `Authorization: Bearer <access_token>`
- **Response (성공)**:

```json
{
  "userId": 2,
  "username": "targetuser",
  "nickname": "대상유저",
  "role": "관리자"
}
```

- **Response (권한 없음)**:

```json
{
  "error": {
    "code": "ACCESS_DENIED",
    "message": "관리자 권한이 필요한 요청입니다. 접근 권한이 없습니다."
  }
}
```