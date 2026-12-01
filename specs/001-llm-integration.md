# SPEC-001 — Интеграция с локальной LLM

**Статус:** Draft  
**Версия:** 1.0  
**Приоритет:** Critical  
**Этап:** Неделя 1  
**Связанные документы:** `PLAN.md`, `AGENTS.md`

## 1. Контекст

LocalMind AI использует существующую локальную Qwen, обслуживаемую llama.cpp через OpenAI-compatible HTTP API. Приложение не должно зависеть от SDK за пределами инфраструктурного адаптера.

**Критическое ограничение:** настройки запуска существующей Qwen и llama.cpp не изменяются: модель, квантование, контекст, GPU/offload, порт, параметры сервера и способ запуска.

## 2. Цель

Реализовать тестируемый LLM integration layer, который:
1. Проверяет состояние приложения независимо от LLM.
2. Отправляет chat completion запрос к существующему endpoint.
3. Возвращает нормализованный ответ.
4. Поддерживает streaming, если его поддерживает upstream.
5. Обрабатывает timeout, сетевые и API-ошибки.
6. Не раскрывает секреты в логах.
7. Позволяет подменять LLM client в тестах.

## 3. Не входит в объём

Изменение настроек модели/server, скачивание другой генеративной модели, второй inference server, обучение/fine-tuning, embeddings, vector DB, RAG, агенты, хранение истории и полноценный frontend.

## 4. Конфигурация

Пример `.env.example` (значения заполняются после проверки текущего окружения):

```dotenv
LLM_BASE_URL=
LLM_API_KEY=
LLM_MODEL=
LLM_TIMEOUT_SECONDS=60
LLM_DEFAULT_TEMPERATURE=0.2
LLM_DEFAULT_MAX_TOKENS=
```

`LLM_BASE_URL` обязателен. API key может быть пустым, если локальный endpoint не требует авторизации. Не предполагать model identifier и поддержку всех параметров генерации — проверить фактический endpoint. Не логировать ключ.

## 5. Сценарии

- **UC-1:** пользователь отправляет сообщение; application service вызывает adapter и возвращает нормализованный ответ.
- **UC-2:** пользователь запрашивает streaming; API передаёт фрагменты по мере поступления, если upstream поддерживает поток.
- **UC-3:** llama.cpp недоступен; приложение возвращает контролируемую ошибку и не падает.
- **UC-4:** `GET /health` проверяет приложение и не зависит от доступности LLM.

## 6. Функциональные требования

- **FR-1:** `GET /health`.
- **FR-2:** `POST /api/v1/chat/completions`.
- **FR-3:** вход валидируется Pydantic.
- **FR-4:** вызов модели выполняется через отдельный adapter.
- **FR-5:** application service не импортирует OpenAI SDK.
- **FR-6:** поддерживаются system/user/assistant messages, переданные клиентом.
- **FR-7:** параметры генерации валидируются и имеют безопасные defaults.
- **FR-8:** обрабатываются timeout, сетевые и upstream API ошибки.
- **FR-9:** streaming корректно освобождает upstream resources при отмене клиента.
- **FR-10:** SDK client закрывается при завершении приложения.
- **FR-11:** ошибки upstream преобразуются в стабильный внутренний формат.
- **FR-12:** unit/integration tests работают без GPU и реальной модели.
- **FR-13:** отдельный ручной smoke test проверяет реальный endpoint.

## 7. Предлагаемые API-контракты

### `GET /health`
```json
{"status": "ok"}
```
Проверяет приложение, не вызывает LLM.

### `POST /api/v1/chat/completions`
Пример запроса:
```json
{
  "messages": [
    {"role": "system", "content": "Ты полезный ассистент."},
    {"role": "user", "content": "Объясни, что такое RAG."}
  ],
  "temperature": 0.2,
  "max_tokens": 512,
  "stream": false
}
```

Пример нормализованного ответа:
```json
{
  "content": "RAG — это ...",
  "model": "configured-model",
  "finish_reason": "stop"
}
```
`model` и `finish_reason` возвращать, если upstream предоставляет их; иначе использовать согласованное nullable/optional поведение.

Для streaming выбрать и документировать формат, например SSE. Не называть ответ потоковым, если он буферизуется целиком.

## 8. Архитектура

```text
HTTP Router
    |
Chat Application Service
    |
LLM Client Protocol
    |
OpenAI-Compatible Adapter
    |
OpenAI Python SDK
    |
Existing llama.cpp API
    |
Existing Qwen
```

Router отвечает за HTTP-контракт. Application service координирует use case. Интерфейс LLM client не зависит от SDK. Adapter реализует интерфейс. Конфигурация централизована. Создание/закрытие клиента управляется lifecycle приложения.

Не строить универсальную систему провайдеров — достаточно интерфейса текущего сценария.

## 9. Ошибки

| Ситуация | Ожидаемое поведение |
|---|---|
| Некорректный request | HTTP 422 |
| Нет обязательного base URL | Ошибка конфигурации при старте |
| Endpoint недоступен | Контролируемая 502/503 |
| Upstream timeout | Контролируемая 504 |
| Upstream API error | Нормализованная ошибка без утечки внутренних данных |
| Пустой ответ | Обработать согласно контракту |
| Клиент отменил stream | Закрыть upstream stream |
| Неожиданный формат SDK | Безопасная диагностическая ошибка |

Точное отображение внутренних исключений на HTTP-коды зафиксировать в реализации.

## 10. Нефункциональные требования

- Секреты не хранятся в репозитории.
- Полный prompt/ответ не логируется по умолчанию.
- Есть request ID.
- Установлен конечный timeout.
- Нет бесконечных retry.
- Синхронный I/O не блокирует event loop.
- SDK client переиспользуется и корректно закрывается.
- Не заявлять throughput без измерений.

## 11. Тестирование

### Unit
- Валидация request schema.
- Нормализация ответа.
- Преобразование SDK ошибок.
- Timeout и отмена streaming.
- Defaults.
- Отсутствие секретов в логах.

### Integration
- Router + application service с fake LLM client.
- HTTP status и error schema.
- Streaming contract.
- Lifecycle и закрытие клиента.

### Manual smoke test
После подтверждения конфигурации: проверить endpoint, отправить короткий запрос, проверить streaming и фактический model identifier, измерить latency. Не менять настройки сервера.

## 12. Критерии приёмки

- [ ] `/health` работает без доступной LLM.
- [ ] Chat endpoint принимает валидный запрос.
- [ ] Application service вызывает модель через adapter.
- [ ] Application service не зависит от OpenAI SDK.
- [ ] Обычный ответ нормализован.
- [ ] Streaming реализован или ограничение upstream подтверждено и документировано.
- [ ] Timeout и upstream errors обрабатываются.
- [ ] Клиент корректно закрывается.
- [ ] Unit/integration tests проходят без реальной модели.
- [ ] Есть ручной smoke test реального endpoint.
- [ ] `.env.example` не содержит секретов и приватных адресов.
- [ ] Настройки Qwen и llama.cpp не изменялись.

## 13. План реализации

1. Проверить структуру репозитория и соглашения.
2. Подготовить `pyproject.toml` и минимальную структуру.
3. Добавить конфигурацию и безопасный `.env.example`.
4. Определить LLM client Protocol.
5. Реализовать OpenAI-compatible adapter.
6. Реализовать application service.
7. Реализовать health/chat endpoints.
8. Добавить ошибки и lifecycle.
9. Добавить unit/integration tests.
10. Добавить ручной smoke test и инструкцию запуска.
11. Обновить README и `PROGRESS.md`.

## 14. Открытые вопросы

- Какой `base_url` доступен с машины, где запустится LocalMind?
- Нужен ли API key?
- Какой `model` identifier ожидает endpoint?
- Поддерживает ли endpoint streaming?
- Какие параметры generation фактически принимает?

Значения проверить в текущем окружении, не меняя конфигурацию сервера.
