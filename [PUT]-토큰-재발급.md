
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| PUT    | /users/refreshtoken | 토큰 재발급  |


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "refreshtoken" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoyMCwiaWF0IjoxNjA4MTk4MTEzLCJleHAiOjE2MTA3OTAxMTMsImlzcyI6InByYWlzZSJ9.fzeBLLwK_TyzUskovaBujiFF_I4cEm5OlmzWFv_da_4"
}
```



#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "토큰 재발급 했습니다",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoyMSwiaWF0IjoxNjA4NDgzOTg2LCJleHAiOjE2MTEwNzU5ODYsImlzcyI6InByYWlzZSJ9.cgHlC9Afejik58-TVkBIXgiI_bi096FFQWEy9B-uOW8",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoyMSwiaWF0IjoxNjA4NDgzOTg2LCJleHAiOjE2MTEwNzU5ODYsImlzcyI6InByYWlzZSJ9.cgHlC9Afejik58-TVkBIXgiI_bi096FFQWEy9B-uOW8"
    }
}
```

#### ㅤ
### < Fail >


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

