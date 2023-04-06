## [PUT] 유저 정보 수정

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | PUT| /user/{user_id} | 유저 정보 수정 |

### 요청 예시
```
{baseURL} /user/cd72bbbc-1e46-4018-910e-e611de6afb7d
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| id| 아이디| String| |
| pwd| 비밀번호| String| |
| name| 이름| String| |
| role| 역할| String| |
| num| 학번| String| |

### 성공(예시)
```
{
    "user_id": "cd72bbbc-1e46-4018-910e-e611de6afb7d",
    "id": "\"testidchange\"",
    "password": "\"testpwdchange\"",
    "name": "\"testnamechange\"",
    "user_num": 19164342,
    "role": 2
}
```

### 실패(미정)
```

```