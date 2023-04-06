## [POST] 가입 - 새로운 유저

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST| /user/new | 새로운 유저 등록 |

### 요청 예시
```
{baseURL} /user/new
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| id| 아이디| String| |
| id| 아이디| String| |
| id| 아이디| String| |
| id| 아이디| String| |

{
    "id": "testid2",
    "pwd": "testpwd2",
    "name": "testname2",
    "role": "student",
    "num":"19164342"
}

### 성공(예시)
```
{
    "user_id": "cd72bbbc-1e46-4018-910e-e611de6afb7d",
    "id": "\"testid2\"",
    "password": "\"testpwd2\"",
    "name": "\"testname2\"",
    "user_num": 19164342,
    "role": 2
}
```

### 실패(미정)
```

```
