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