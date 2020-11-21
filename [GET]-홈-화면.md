

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /home | 홈 화면 |

<br>

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
```
<br>

## Response

### < Success >
```json
{
    "status": 200,
    "message": "홈 화면 조회 성공입니다",
    "data": [
        {
            "id": 1,
            "daily_praise" : "칭찬문구 문장",
            "mission_praise": "칭찬 미션"
        },
    ]
}
```
* id : 칭찬인덱스
* daily_praise: "칭찬 해야할 것"
* mission_praise: "칭찬 미션"


#### ㅤ
### < Fail >


- 데이터 반환 에러

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
## ㅤ
### ㅤ

