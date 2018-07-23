## User

### 회원가입

사용자(관리자는 회원가입 API가 존재하지 않는다)

```
POST /users
```

#### Request

Parameter | Type | Required | Default | Description
--------- | ---- | -------- | ------- | -----------
email | String | true | | 회원가입에 사용할 이메일 주소. `문자/숫자 조합@도메인` 형식을 따라야 한다
name | String | true | | 최소 2자 이상 16자 이하의 숫자와 특수문자를 제외한 문자열
password | String | true | | 영문/숫자/특수문자 조합으로 8자 이상 16자 이하의 문자열
password-check | String | true | | 비밀번호 확인을 위한 값으로 password와 같아야 한다
phone | String | true | | 000-0000-0000 형식의 문자열

#### Response

Name | Type | Description
---- | ---- | -----------
todo | todo | todo

### 로그인

사용자

```
POST /users/login
```

관리자

```
POST /admin/login
```

#### Request

Parameter | Type | Required | Default | Description
--------- | ---- | -------- | ------- | -----------
email | String | true | | 회원가입에 사용할 이메일 주소. `문자/숫자 조합@도메인` 형식을 따라야 한다
password | String | true | | 영문/숫자/특수문자 조합으로 8자 이상 16자 이하의 문자열

#### Response

Name | Type | Description
---- | ---- | -----------
todo | todo | todo

### 로그아웃

사용자

```
GET /users/logout
```

관리자

```
GET /admin/logout
```

### Example - curl

#### Request

```
curl -X "GET" "https://www.example.com/products" \
     -H "Content-Type: application/json"
```

#### Response

```
HTTP/1.1 200 OK

{
  "result": [
    {
      "id": "sMcLuK5eV8",
      "name": "kimchi",
      ... more columns
    },
    ... more items
  ],
  "message": "OK"
}
```