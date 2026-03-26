---
name: go-testing-patterns
description: >
  Паттерны тестирования Go для releaseband: table-driven tests с t.Parallel(), testify
  require/assert, mockery-generated mocks с EXPECT(), bufconn для gRPC handlers,
  httptest для HTTP handlers. Загружай при написании любого _test.go файла.
---

# Skill: Go Testing Patterns

Стандарты написания тестов для проекта support-toolset.
Загружается `implementor` перед написанием любого `_test.go` файла.

---

## Структура теста

```go
package session_test  // всегда _test суффикс — тестируем публичный интерфейс

func TestSessionService_Get(t *testing.T) {
    t.Parallel()  // обязательно в каждой тест-функции

    tests := []struct {
        name    string
        id      string
        want    *Session
        wantErr error
    }{
        {
            name: "returns session when found",
            id:   "abc123",
            want: &Session{ID: "abc123"},
        },
        {
            name:    "returns error when not found",
            id:      "missing",
            wantErr: ErrSessionNotFound,
        },
    }

    for _, tt := range tests {
        tt := tt  // loop variable capture — обязательно
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel()  // обязательно в каждом t.Run
            // ...
        })
    }
}
```

Правила:
- `t.Parallel()` — в каждой тест-функции И в каждом `t.Run`
- `tt := tt` — перед `t.Run` при table-driven тестах
- Пакет `package <name>_test` — всегда, не `package <name>`
- Минимум один тест-кейс для happy path и один для основного error path

---

## Testify — порядок аргументов

```go
// ПРАВИЛЬНО: want всегда первый
assert.Equal(t, want, got)
assert.Equal(t, "expected value", result)

// НЕПРАВИЛЬНО
assert.Equal(t, got, want)  // перепутан порядок
```

```go
// require — для fatal assertions (останавливает тест при failure)
require.NoError(t, err)
require.NotNil(t, result)

// assert — для non-fatal (продолжает тест)
assert.Equal(t, want, got)
assert.True(t, condition)
```

Правило: `require` для всего что блокирует дальнейшие проверки, `assert` для финальных проверок значений.

---

## Моки через mockery v3

```go
// Генерация — запускать через Bash, не писать вручную
// mockery --name=SessionRepository --dir=internal/repository --output=internal/mocks

// Использование в тестах
mockRepo := mocks.NewSessionRepository(t)

mockRepo.EXPECT().
    Get(mock.Anything, "session-id").
    Return(&Session{ID: "session-id"}, nil)

// Для функций которые не должны вызываться
mockRepo.EXPECT().Get(mock.Anything, mock.Anything).Times(0)
```

Правила:
- Моки только на границах (DB, HTTP, MQ) — никогда на внутренних пакетах
- Всегда `mocks.NewXxx(t)` — не `&mocks.Xxx{}`
- `.mockery.yml` в корне проекта определяет конфигурацию

---

## Integration тесты

```go
//go:build integration

package session_test

// Integration тесты запускаются отдельно:
// go test -tags integration ./...
```

Правило: build tag `//go:build integration` — первая строка файла перед package declaration.

---

## gRPC handlers — bufconn

```go
func setupTestServer(t *testing.T) pb.SessionServiceClient {
    t.Helper()

    lis := bufconn.Listen(1024 * 1024)
    srv := grpc.NewServer()
    pb.RegisterSessionServiceServer(srv, NewHandler(mockService))

    go srv.Serve(lis)
    t.Cleanup(srv.Stop)

    conn, _ := grpc.DialContext(ctx, "bufnet",
        grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) {
            return lis.Dial()
        }),
        grpc.WithTransportCredentials(insecure.NewCredentials()),
    )

    return pb.NewSessionServiceClient(conn)
}
```

---

## Именование тест-кейсов

```go
// Формат: "действие when/given условие"
"returns session when id is valid"
"returns ErrNotFound when session does not exist"
"returns ErrInvalid when id is empty"
"creates session with correct expiry"
```

Правило: snake_case не нужен — используй читаемые фразы.

---

## Запрещено в тестах

| Паттерн | Почему |
|---------|--------|
| Рукописные моки | Используй mockery — они типобезопасны и sync с интерфейсом |
| `time.Sleep` в тестах | Flaky тесты — используй channels или polling |
| Global state между тестами | t.Parallel() сделает тесты flaky |
| Тестировать приватные функции напрямую | Тестируй через публичный интерфейс |
| `assert` для fatal assertions | Используй `require` — иначе тест продолжится в невалидном состоянии |
