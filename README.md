# Практическая работа №2 (семестр 2)
## Выполнила: Сорокина К.С., ЭФМО-01-25
## Тема: gRPC: создание простого микросервиса, вызовы методов
### Цель:
Научиться работать с gRPC: описывать контракт в .proto, поднимать gRPC-сервер и вызывать его из другого сервиса (клиента) с дедлайном.

## Технологии
- **Go** — язык реализации
- **gRPC** — фреймворк для межсервисного взаимодействия
- **Protocol Buffers** — формат описания контракта (.proto)
- **protoc** — компилятор proto-файлов
- **deadline/timeout** — ограничение времени ожидания ответа

## Структура проекта
 
```
PR2_sem2/
├── go.mod
├── go.sum
├── proto/
│   ├── auth.proto           — контракт (описание сервиса)
│   ├── auth.pb.go           — сгенерировано автоматически
│   └── auth_grpc.pb.go      — сгенерировано автоматически
└── services/
    ├── auth/
    │   ├── cmd/auth/main.go              — запуск gRPC-сервера
    │   └── internal/grpc/server.go       — реализация метода Verify
    └── tasks/
        ├── cmd/tasks/main.go             — запуск HTTP-сервера + gRPC-клиент
        └── internal/handler.go          — HTTP-обработчики
```


## Proto-файл (контракт)
 
**Путь:** `proto/auth.proto`
 
```proto
syntax = "proto3";
 
package auth;
 
option go_package = "github.com/krrristina/PR2_sem2/proto;auth";
 
service AuthService {
  rpc Verify(VerifyRequest) returns (VerifyResponse);
}
 
message VerifyRequest {
  string token = 1;
}
 
message VerifyResponse {
  bool valid = 1;
  string subject = 2;
}
```

## Команды генерации кода
 
Выполняются из корня проекта:
 
```bash
protoc --go_out=. --go_opt=paths=source_relative \
       --go-grpc_out=. --go-grpc_opt=paths=source_relative \
       proto/auth.proto
```
 
После выполнения генерируются файлы:
- `proto/auth.pb.go` — структуры данных (VerifyRequest, VerifyResponse)
- `proto/auth_grpc.pb.go` — интерфейсы клиента и сервера

## Команды для запуска сервисов
### Auth (gRPC-сервер)
```bash
cd services/auth
export AUTH_GRPC_PORT=50051
go run ./cmd/auth
```
![запуск](https://github.com/krrristina/PR2_sem2/blob/main/screenshots/grpc.png)

### Tasks (HTTP + gRPC-клиент)
```bash
cd services/tasks
export TASKS_PORT=8082
export AUTH_GRPC_ADDR=localhost:50051
go run ./cmd/tasks
```
![запуск](https://github.com/krrristina/PR2_sem2/blob/main/screenshots/tasks.png)

## Проверка работы через Postman
### 1. Зафиксированный токен
 
Поскольку HTTP login в данной работе не реализован, используется зафиксированный токен:
 
```
my-test-token
```
 
Токен считается валидным если он не пустой и не начинается со слова `invalid` — это соответствует логике проверки в `server.go`.

### 2. Запрос в Tasks с токеном
![](https://github.com/krrristina/PR2_sem2/blob/main/screenshots/tasks%20запуск.png)
