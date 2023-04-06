## [GET] 특정 유저 정보 조회

> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET| /user/{user_id} | 특정 유저 정보 조회 |

### 요청 예시
```
{baseURL} /user/6ea6cab3-3ab3-4fd5-9277-91e7d67c3e49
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
    "user_id": "6ea6cab3-3ab3-4fd5-9277-91e7d67c3e49",
    "id": "\"testid\"",
    "password": "\"testpwd\"",
    "name": "\"testname\"",
    "user_num": 1916434,
    "role": 2
}
```

### 실패(미정)
```

```