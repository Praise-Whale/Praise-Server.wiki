
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| PUT    | /users/nickname | 닉네임 변경  |

![사진삽입](https://user-images.githubusercontent.com/68318945/102718386-34988e80-432b-11eb-849e-fac20c2c2cd4.png)

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoyMCwiaWF0IjoxNjA4MTk4MTEzLCJleHAiOjE2MTA3OTAxMTMsImlzcyI6InByYWlzZSJ9.fzeBLLwK_TyzUskovaBujiFF_I4cEm5OlmzWFv_da_4"
}
```

### ㅤ
## Request Body

```json
{
    "nickName" : "Gyunny",
    "newNickName" : "DAIN"	
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "닉네임 변경 성공입니다",
}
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

- 닉네임 중복 
```json
{
    "status": 400,
    "message": "닉네임이 존재합니다."
}
```

- 유효하지 않은 토큰
```json
{
    "status": 401,
    "message": "유효하지 않은 토큰값입니다"
}
```
- 토큰이 없을 때
```json
{
    "status": 400,
    "message": "토큰 값이 없습니다"
}
```
- 토큰이 만료되었을 때
```json
{
    "status": 400,
    "message": "토큰 값이 만료되었습니다"
}
```

- 서버 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러입니다"
}
```
### ㅤ
### ㅤ

