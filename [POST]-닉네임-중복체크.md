
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /users/check | 닉네임 중복체크  |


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
    "nickName" : "Gyunny",	
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "가능한 닉네임 입니다."
}
```

#### ㅤ
### < Fail >


- 데이터 누락 
```json
{
    "status": 400,
    "message": "필요한 값이 없습니다"
}
```

- 닉네임 중복 
```json
{
    "status": 400,
    "message": "닉네임이 존재합니다"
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

