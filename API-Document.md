## 사용자/관리자

### 회원가입

사용자 `POST /users`

관리자는 회원가입 API가 존재하지 않는다.

|column| type | description | 
|------| ---- | ------------|
| email | String | 회원가입과 로그인에 사용할 이메일 주소. `문자/숫자 조합@도메인` 형식을 따라야 한다. |
| name | String | 회원의 실명. 최소 2자 이상 16자 이하 |
| password | String | 영문 숫자 특수문자 조합으로 8자 이상 16자 이하 |
| password-check | String | 재입력한 비밀번호. password와 같은 값이어야 한다. |
| phone | String | 000-0000-0000 형식의 문자열 |

### 로그인

사용자`POST /users/login`

관리자 `POST /admin/login`

|column| type | description | 
|------| ---- | ------------|
| email | String | 로그인에 사용할 회원의 이메일 주소. `문자/숫자 조합@도메인` 형식을 따라야 한다. |
| password | String | 영문 숫자 특수문자 조합으로 8자 이상 16자 이하 |

### 로그아웃

사용자 `GET /users/logout`

관리자 `GET /admin/logout`