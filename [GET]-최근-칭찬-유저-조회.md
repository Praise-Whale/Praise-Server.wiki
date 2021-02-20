
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /praise/target | 최근 칭찬 유저 조회  |

<br>

![스크린샷 2020-12-11 오전 12 22 26](https://user-images.githubusercontent.com/45676906/101791517-f50dbd80-3b46-11eb-8279-8734648ca529.png)

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InRlc3QzIiwibmFtZSI6Iu2FjOyKpO2KuCIsImlhdCI6MTU3NzczNTQwNSwiZXhwIjoxNTgwMzI3NDA1LCJpc3MiOiJPdW5jZV9TZXJ2ZXIifQ.V4hcw4bxwICn4p7nz15ToUw63ok-QmbIbWx7gvDMouI"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "최근 칭찬 유저 조회 성공입니다",
    "data": [
        {
            "praisedName": "희빈"
        },
        {
            "praisedName": "윤소"
        },
        {
            "praisedName": "나영"
        }
    ]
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

