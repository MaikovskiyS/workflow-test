---
name: go-standards
description: >
  Корпоративные стандарты Go для releaseband: error handling с %w, config через env-теги,
  zerolog, именование интерфейсов и методов, инициализация struct, линтер compliance.
  Загружай при создании нового Go файла, функции или пакета — до написания первой строки.
---

# Skill: Go Standards

Стандарты написания Go кода для проекта support-toolset.
Загружается `implementor` перед написанием любого кода.

---

## Error handling

```go
// Всегда оборачивать с контекстом операции
return fmt.Errorf("MethodName: %w", err)

// Специфические типы ошибок — не generic
var ErrSessionNotFound = errors.New("session not found")

// Никогда не игнорировать
result, err := doSomething()
if err != nil {
    return fmt.Errorf("doSomething: %w", err)
}
```

Правила:
- Всегда `fmt.Errorf("OpName: %w", err)` — никогда голый `return err`
- Имя операции в сообщении — `MethodName`, не `"failed to ..."` или `"error in ..."`
- Специфические sentinel errors вместо `errors.New("something went wrong")`
- Никогда не подавлять ошибки через `_`

---

## Context

```go
// context.Context — всегда первый аргумент
func (s *SessionService) Get(ctx context.Context, id string) (*Session, error)

// Никогда не хранить в struct
type Service struct {
    // ctx context.Context  — ЗАПРЕЩЕНО
}
```

---

## Именование

```go
// Интерфейсы — существительное или глагол+er
type SessionRepository interface { ... }
type SessionGetter interface { ... }

// Реализация — не суффикс Impl
type sessionRepository struct { ... }  // не sessionRepositoryImpl

// Конструкторы
func NewSessionRepository(redis *redis.Client) *sessionRepository

// Экспортируемые типы из internal/ — ЗАПРЕЩЕНО
```

---

## Инициализация struct

```go
// Всегда именованные поля
s := &Session{
    ID:        id,
    CreatedAt: time.Now(),
}

// Никогда positional
s := &Session{id, time.Now()}  // ЗАПРЕЩЕНО
```

---

## Dependency injection

```go
// Constructor injection — всегда через параметры
func NewSessionService(repo SessionRepository, logger zerolog.Logger) *SessionService {
    return &SessionService{
        repo:   repo,
        logger: logger,
    }
}

// Никогда global state, никогда init()
```

---

## Логирование

```go
// zerolog — всегда структурированный
logger.Info().
    Str("session_id", id).
    Msg("session created")

// Никогда fmt.Println, log.Printf
```

---

## Config

```go
// env-теги через envconfig или аналог
type Config struct {
    RedisAddr string `env:"REDIS_ADDR,required"`
    Timeout   time.Duration `env:"TIMEOUT" envDefault:"5s"`
}
```

---

## Запрещено

| Паттерн | Почему |
|---------|--------|
| `panic()` в бизнес-логике | Программа не должна падать от бизнес-ошибок |
| `interface{}` без причины | Строгая типизация — всегда конкретные типы |
| Глобальные переменные | Скрытые зависимости, сложно тестировать |
| `init()` функции | Неявная инициализация |
| Редактировать `*.pb.go` | Auto-generated, перезапишутся при buf generate |
| Редактировать `go.sum` вручную | Управляется только через go mod |
| Экспортировать типы из `internal/` | Нарушает инкапсуляцию |
