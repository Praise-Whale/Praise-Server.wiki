

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /level/praise/:userIdx | 프로필 전환 |

* userIdx: 유저 인덱스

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
    "message": "유저 칭찬 레벨 조회 성공입니다",
    "data": {
        "userLevel": 1,
        "needLikeCount": 19
    }
}

* userLevel: "유저 단계"
* needLikeCount: "다음 단계를 가기 위한 필요한 칭찬 수"


#### ㅤ
### < Fail >


- 필수 값 누락

```json
{
    "status": 400,
    "message": "필요한 값이 없습니다"
}
```
## ㅤ
### ㅤ

- 서버에러

```json
{
    "status": 500,
    "message": "서버 에러"
}
```
