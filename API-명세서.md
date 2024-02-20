## 유저 추가
| **POST** /score/{user_id}/{score}

- 예시 url <br>
`http://127.0.0.1:8000/score/교동이/8000`

### response 
- 성공시
```
{
    "message": "Score submitted successfully"
}
```

## 랭킹 불러오기 
| **GET** /ranking

### response
```
{
    "ranking": [
        {
            "user_id": "교동이",
            "score": 80000
        },
        {
            "user_id": "효니",
            "score": 60000
        },
        {
            "user_id": "영서닝",
            "score": 0
        }
    ]
}
```