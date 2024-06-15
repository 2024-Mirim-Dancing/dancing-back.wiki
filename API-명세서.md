## 유저 추가
| **POST** /score/{user_id}/{score}/{teacher}
<details>
  <summary>teacher에 들어갈 수 있는 선생님 값들</summary>
  김윤환 / 유병석 / 김종성 / 김영철 / 김현수 / 손명수
</details>

ex) 예시 url <br>
`http://127.0.0.1:3001/score/교동이/8000/김영철`

### response 
- 성공시
```
{
    "message": "Score submitted successfully"
}
```
- 제시된 선생님 이외의 값이 들어갈 시
```
{
    "detail": "Not Found"
}
```

## 랭킹 불러오기 
| **GET** /ranking

ex) 예시 url <br>
`http://127.0.0.1:3001/ranking

### response
```
{
    "ranking": [
        {
            "user_id": "뀨뀽",
            "score": 400,
            "teacher": "김윤환"
        },
        {
            "user_id": "뀽",
            "score": 200,
            "teacher": "김윤환"
        },
        {
            "user_id": "바보",
            "score": 100,
            "teacher": "김윤환"
        },
        {
            "user_id": "교동이",
            "score": 7,
            "teacher": "김영철"
        }
    ]
}
```