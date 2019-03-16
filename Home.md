## 동작 절차
1. config; 핀 포트 설정, 출력 조정
1. command, status; 명령

### config
REQUEST
`POST http://target/config`
```
{
    "anglePin": 12,
    "speedPin": 13
}
```

RESPONSE
```
{
    "result": 0,
    "request": "config"
}
```
### command
`POST http://target/command`
```
{
    "angle": 60,
    "speed": 100
}
```

RESPONSE
```
{
    "result": 0,
    "request": "command"
}
```
### status
`GET http://target/status`

RESPONSE
```
{
    "result": 0,
    "request": "status",
    "status": {
        "config": {
            "anglePin": 12,
            "speedPin": 13
        },
        "power": 1,
        "motor": 0
    }
}
```