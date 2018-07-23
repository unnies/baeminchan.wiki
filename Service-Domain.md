# 1단계 회원가입/로그인 도메인 설계

### User 요구사항 분석

- User는 여러가지 Role을 가질 수 있다.

- 탈퇴한 User는 deleted 컬럼으로 구분한다.

### 객체 설계

```java
public class User {
    private Long id;
    private String email;
    private String name;
    private String password;
    private Map<String, Role> roles;
    private boolean deleted;
}
```

### Role 요구사항 분석

- Role은 특정 기능에 대한 이름과 CRUD를 정의한다.

```java
public class Role {
    private Long id;
    private String name;
    private boolean read;
    private boolean write;
    private boolean update;
    private boolean delete;
}

```