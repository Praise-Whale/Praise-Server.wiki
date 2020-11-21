| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /users/praise | 최근 칭찬 유저 3명 조회하기 |

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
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
            "name": "Gyunny"
        },
        {
            "name": "dain"
        }
    ]
}
```
* name: "최근 칭찬 유저"


#### ㅤ
### < Fail >


- 서버 에러

```json
{
    "status": 500,
    "message": "서버 에러입니다"
}
```
### ㅤ
### ㅤ
