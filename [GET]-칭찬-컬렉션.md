

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /praise/collection | 칭찬 컬렉션 조회  |


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```
<br>

## Response

### < Success >
```json
{
    "status": 200,
    "message": "칭찬 컬렉션 조회 성공입니다",
    "data": {
        "praisResult": [
            {
                "createdAt": "2020-11-22T00:00:00.000Z",
                "daily_praise": "너가 내 친구라서 참 좋아",
                "praiseTarget": {
                    "name": "Gyunny"
                }
            }
        ],
        "praiseCount": [
            {
                "likeCount": 1
            }
        ]
    }
}
```
* createdAt: "칭찬 문구가 온 날짜"
* daily_praise: "칭찬 문장"
* name: "칭찬을 한 대상"
* praiseCount: "유저가 칭찬을 한 총 수"


#### ㅤ
### < Fail >


- 서버 에러
 
```json
{
    "status": 500,
    "message": "서버에러"
```
## ㅤ
### ㅤ

