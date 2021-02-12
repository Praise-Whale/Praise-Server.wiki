
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /praise/ranking | 칭찬 랭킹 조회하기  |


<br>

![칭찬 랭킹](https://user-images.githubusercontent.com/68318945/107383231-23eae480-6b34-11eb-9684-0e8bb73aea59.png)

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjozNywiaWF0IjoxNjEyMzY1MTIwLCJleHAiOjE2MTQ5NTcxMjAsImlzcyI6InByYWlzZSJ9.x8dQd__KtOnM5T_uGr1w5ayq8KVpchhTlFQE21WBISM"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "칭찬 랭킹 조회 성공입니다",
    "data": {
        "totalPraiserCount": 12,
        "rankingCountResult": [
            {
                "praisedName": "ffff",
                "praiserCount": 8
            },
            {
                "praisedName": "정은",
                "praiserCount": 6
            },
            {
                "praisedName": "bbb",
                "praiserCount": 4
            },
            {
                "praisedName": "규니",
                "praiserCount": 4
            },
            {
                "praisedName": "vv",
                "praiserCount": 3
            }
        ]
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

