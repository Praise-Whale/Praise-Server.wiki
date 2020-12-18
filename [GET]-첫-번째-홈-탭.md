
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /home | 유저 첫 번째 탭  |

<br>

![스크린샷 2020-12-17 오후 5 00 44](https://user-images.githubusercontent.com/45676906/102459788-68548980-4089-11eb-9a4e-4e6f08467935.png)



### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoyMCwiaWF0IjoxNjA4MTk4MTEzLCJleHAiOjE2MTA3OTAxMTMsImlzcyI6InByYWlzZSJ9.fzeBLLwK_TyzUskovaBujiFF_I4cEm5OlmzWFv_da_4"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "유저 홈 조회 성공입니다",
    "data": {
       "homePraise" : {
           "today_praise" : "오늘의 칭찬 내용",
           "praise_description" : "칭찬 미션 설명"
       },
       "nickName" : "닉네임",
       "praiseCount" : 4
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

