## 유저 추가
| **POST** /score/{user_id}/{score}/{teacher}
<details>
  <summary>teacher에 들어갈 수 있는 선생님 값들(선생님들의 이니셜이 들어감)</summary>
  김윤환 = "KYH" / 유병석 = "YBS" / 김종성 = "KJS" / 김영철 = "KYC" / 김현수 = "KHS" / 손명수 = "SMS"
</details>

ex) 예시 url <br>
`http://127.0.0.1:3001/score/교동이/8000/KJS`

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
`http://127.0.0.1:3001/ranking`

### response
```
{
    "ranking": [
        {
            "user_id": "밤새티비",
            "score": 80,
            "teacher": "SMS"
        },
        {
            "user_id": "교동이",
            "score": 70,
            "teacher": "KHS"
        },
        {
            "user_id": "샌뿌뿌웅",
            "score": 70,
            "teacher": "KJS"
        },
        {
            "user_id": "푸푸푸",
            "score": 47,
            "teacher": "SMS"
        },
        {
            "user_id": "샌즈!!",
            "score": 15,
            "teacher": "SMS"
        },
        {
            "user_id": "샌",
            "score": 15,
            "teacher": "SMS"
        },
        {
            "user_id": "바보 뿡뿡이",
            "score": 14,
            "teacher": "KHS"
        }
    ]
}
```