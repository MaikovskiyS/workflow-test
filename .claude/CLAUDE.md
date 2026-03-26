# support-toolset

## Module
`github.com/releaseband/support-toolkit`

## Stack
- Go 1.24.1
- gRPC / protobuf (buf)
- Redis (go-redis/v9)
- zerolog (структурное логирование)
- GitHub Actions (CI: build, validate, release)

## Архитектура
```
cmd/support-toolset/   # entry point, wire DI
internal/
  config/              # env-based config
  entities/            # domain models (session, audit)
  handlers/grpchandler # gRPC transport
  middleware/          # attempts, recovery
  repository/          # Redis + Lua scripts
  service/             # бизнес-логика сессий
pkg/
  audit/               # audit publisher (zerolog, clickhouse)
  audit-schema/        # proto schema для аудита
  redisconn/           # Redis connection helper
```

## Правила
- Ошибки: `fmt.Errorf("op: %w", err)` — всегда с контекстом
- context.Context — первый аргумент везде
- Не редактировать `*.pb.go` и `go.sum` вручную
- Не использовать `panic()` в бизнес-логике
- Логирование через zerolog, не fmt.Println

## Тесты
- Table-driven + `t.Parallel()` в каждом `t.Run` и в самой функции
- `tt := tt` перед `t.Run` при table-driven тестах (loop variable capture)
- `require.NoError` для fatal assertions, `assert.Equal` для non-fatal
- Порядок testify: `assert.Equal(t, want, got)` — want всегда первый
- Integration тесты: build tag `//go:build integration`
- Моки через mockery v3 (`.mockery.yml` в корне, template: testify)
- Тестовый пакет: `package <name>_test` — тестируем публичный интерфейс

## Build
```bash
buf generate          # regenerate protobuf
docker compose up -d  # запустить Redis
go build ./...
go vet ./...
go test ./...
golangci-lint run ./...
```

## CI
- `.github/workflows/build.yaml` — сборка и линтер
- `.github/workflows/validate.yaml` — валидация PR
- `.github/workflows/release.yaml` — release-please

## Запрещено
- Редактировать `*.pb.go` (auto-generated)
- Редактировать `go.sum` вручную
- Добавлять зависимости без обсуждения
- Экспортировать типы из `internal/`
