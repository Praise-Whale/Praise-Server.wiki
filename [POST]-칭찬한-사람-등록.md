
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /| 칭찬한 사람 등록  |


<br>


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
    "praisedName" : "Name",
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "회원가입 성공입니다",
    "data": {
        levelCheck: true,
        userLevel: 2
    }
}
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

- 서버 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러입니다"
}
```
### ㅤ
### ㅤ

