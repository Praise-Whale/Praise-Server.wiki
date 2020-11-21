| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /users/target | 칭찬한 사람 추가 |


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
	"id" : "test",
	"userName" : "홍길동"
}
```
* id : 칭찬인덱스
* userName : 칭찬한 사람 이름 


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "칭찬 유저 추가 성공입니다",
}
ㅤ
```

#### ㅤ
### < Fail >

- 데이터 누락
```json
{
    "status": 400,
    "message": "필요한 값이 없습니다."
}
```
### ㅤ
### ㅤ
