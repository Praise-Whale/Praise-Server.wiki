
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /users/signip| 로그인  |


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
    "message": "로그인 성공입니다",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxNCwiaWF0IjoxNjA3NjA3NzY5LCJleHAiOjE2MDc2MTg1NjksImlzcyI6InByYWlzZSJ9.Z8KojP0Zd6hnIYibBJ6DCRHSI4pazPBC7cTLVbm6WEg",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxNCwiaWF0IjoxNjA3NjA3NzY5LCJleHAiOjE2MDgyMTI1NjksImlzcyI6InByYWlzZSJ9.YmdeI8p6lDXOwEyTtHVjMM0w_o2GkerNpwOZvkShg0c"
    }
}
```

#### ㅤ
### < Fail >


- 데이터 누락 
```json
{
    "status": 400,
    "message": "존재하지 않는 유저입니다"
}
```

- 닉네임 중복 
```json
{
    "status": 400,
    "message": "닉네임이 존재합니다."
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

