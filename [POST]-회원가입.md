| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /users/signup | 로그인 |


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
    "loginId" : "Gyunny",
    "password" : "1234"
    "userName" "유저이름"
}
```
* loginId : 로그인 아이디
* password: 비밀번호
* userName" 유저 이름  


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "회원가입 성공"
}
ㅤ
```

#### ㅤ
### < Fail >

- 데이터 누락
```json
{
    "status": 400,
    "message": "필요한 값이 없습니다."
}
```

- 서버에러
```json
{
    "status": 500,
    "message": "서버 에러"
}
```

### ㅤ
### ㅤ
