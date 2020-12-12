
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /praise/collection | 칭찬 컬렉션 전체 조회  |

<br>

![스크린샷 2020-12-12 오전 12 55 44](https://user-images.githubusercontent.com/45676906/101925049-c65e1880-3c14-11eb-83b7-dddab86aac62.png)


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
    "message": "칭찬 컬렉션 전체 조회 성공입니다",
    "data": {
        "collectionPraise": [
            {
                "praisedName": "희빈",
                "praise": {
                    "today_praise": "너가 내 친구라서 참 좋아"
                }
            },
            {
                "praisedName": "윤소",
                "praise": {
                    "today_praise": "엄마 아빠 사랑해요"
                }
            },
            {
                "praisedName": "나영",
                "praise": {
                    "today_praise": "넌 참 사랑스러워"
                }
            },
            {
                "praisedName": "영민",
                "praise": {
                    "today_praise": "너가 내 친구라서 참 좋아"
                }
            }
        ],
        "nickName": "Gyunny",
        "praiseCount": 4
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

