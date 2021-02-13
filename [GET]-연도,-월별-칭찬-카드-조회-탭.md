
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /praise/:year/:month | 연도, 월별 칭찬 카드 조회  |


<br>

![년,월별 카드조회](https://user-images.githubusercontent.com/68318945/106566273-7300aa80-6573-11eb-8f21-3ded656f430d.png)

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjozNywiaWF0IjoxNjEyMzY1MTIwLCJleHAiOjE2MTQ5NTcxMjAsImlzcyI6InByYWlzZSJ9.x8dQd__KtOnM5T_uGr1w5ayq8KVpchhTlFQE21WBISM"
}
```

### ㅤ

## Request Params

| 이름 | 타입            | 설명 |
| ------ | -------------------- |  ----|
year | Integer  | 조회할 연도 |
month | Integer  | 조회할 월 |


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "칭찬 컬렉션 년,월별 조회 성공입니다",
    "data": {
        "praiseCount": 10,
        "collectionPraise": [
            {
                "praisedName": "규니1",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "규니2",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "규니3",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "규니",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "규니",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "규니",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "규니",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "희빈",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "정은",
                "created_at": "2020-12-21T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
            },
            {
                "praisedName": "정은",
                "created_at": "2020-12-27T00:00:00.000Z",
                "today_praise": "너가 내 친구라서 참 좋아"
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

