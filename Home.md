## 동작 절차
1. config; 핀 포트 설정, 출력 조정
1. command, status; 명령

## 입력
* angle
* speed

### 예시
`POST http://target/command`
```
{
    "angle": 60,
    "speed": 100
}
```

## 출력
* status

### 예시
`GET http://target/status`
```
{
    "power": 1,
    "motor": 0
}
```