# LocalMind AI — план обучения и разработки

**Срок:** 8 недель · **Нагрузка:** 2 часа в день, 5–6 дней в неделю · **Формат:** сбалансированный · **Интерфейс:** минимальный, приоритет Backend и AI.

> Цель — создать демонстрационный локальный AI-продукт и подтвердить навыки артефактами: кодом, тестами, спецификациями, evaluation-отчётом и документацией. Восемь недель не гарантируют формального уровня Middle+: уровень определяется самостоятельностью и качеством инженерных решений.

## 1. Продукт

**LocalMind AI** — локальная платформа знаний: пользователь загружает PDF/DOCX/TXT/Markdown, система индексирует документы, отвечает на вопросы с цитатами и выполняет ограниченные исследовательские workflow.

Основные свойства:
- Local-first: генерация через существующую Qwen, обслуживаемую llama.cpp.
- RAG с указанием источников и контролируемым отказом при недостатке контекста.
- Измеряемое качество retrieval и generation.
- Ограниченные инструменты агента, подтверждение опасных действий.
- Минимальный UI; Swagger UI или простая демонстрационная страница на старте.

## 2. Ограничения

1. **Не менять настройки запуска Qwen и llama.cpp:** модель, квантование, контекст, GPU/offload, порт, параметры сервера и способ запуска.
2. Не запускать второй inference server и не скачивать другую генеративную модель без отдельного согласования.
3. Подключаться к уже работающему OpenAI-compatible API.
4. Адрес, model identifier и параметры доступа хранить в `.env`; не зашивать IP и секреты в код.
5. Не предполагать, что генеративный endpoint предоставляет embeddings. Embedding-модель — отдельный компонент.
6. Добавлять зависимости только по мере необходимости; фиксировать совместимые версии в `pyproject.toml` и lock-файле.

## 3. Технологический стек

| Область | Основной выбор |
|---|---|
| Язык и API | Python 3.12+, FastAPI |
| Схемы | Pydantic v2 |
| LLM | OpenAI Python SDK через адаптер |
| БД и ORM | PostgreSQL, SQLAlchemy 2 Async, Alembic |
| Векторы | pgvector |
| Embeddings | Sentence Transformers; модель выбрать и проверить на русском корпусе |
| Документы | PyMuPDF, python-docx |
| Агентные workflow | LangGraph |
| Тесты | pytest |
| Evaluation | DeepEval, Ragas |
| Observability | Langfuse |
| Логи | structlog или стандартный logging |
| Фоновые задачи | Celery + Redis — только если оправдано |
| Развёртывание | Docker Compose |
| CI | GitHub Actions |
| Нагрузочное тестирование | Locust |

Для знакомства, не обязательного внедрения: LangChain, LlamaIndex, Qdrant, LiteLLM, Pydantic AI, MCP Python SDK, Promptfoo, MLflow, Transformers, PyTorch.

## 4. Инженерные практики

### SDD — Spec-Driven Development
Для каждой функции: проблема → требования → API/данные → архитектурное решение → критерии приёмки → тест-план → декомпозиция → реализация → проверка и документация. Не начинать кодирование при неоднозначных требованиях.

### TDD и тестирование
Использовать Red → Green → Refactor там, где это полезно. Разделять unit/integration/contract tests и evaluation-тесты. Не проверять свободный ответ LLM точным совпадением строки; проверять структуру, инварианты и качество на фиксированном датасете.

### Паттерны
- Separation of Concerns, Dependency Inversion.
- Clean/Hexagonal Architecture — без избыточного дробления.
- Adapter для LLM и внешних сервисов.
- Repository там, где абстракция оправдана.
- Strategy для chunking/retrieval.
- Dependency Injection.
- Pipeline для обработки документов.
- State Machine/Graph для agent workflow.
- Timeout, Retry with Backoff, Idempotency.
- Circuit Breaker при наличии подходящего сценария.
- Human-in-the-loop для действий с побочными эффектами.

### AI-паттерны
Prompt templates, few-shot, structured output, tool calling, RAG, hybrid search, reranking, query rewriting, grounding/citations, guardrails, LLM-as-a-Judge, evaluation datasets, prompt versioning, agent workflows.

---

# 5. План на 8 недель

Ритм: около 10–12 часов в неделю. Не переходить дальше только по календарю — сначала закрывать критерии недели.

## Неделя 1 — LLM Fundamentals и локальная модель
**Теория:** Transformer на концептуальном уровне, tokens/tokenization, context window, роли сообщений, inference, GGUF и quantization, temperature/top-p/max tokens, streaming, hallucinations, OpenAI-compatible API, prompt templates, few-shot, structured output.

**Задача проекта:** подключить LocalMind к существующей Qwen через OpenAI Python SDK. Реализовать FastAPI, конфигурацию окружения, LLM Adapter, обычный и потоковый вызов, таймауты, обработку сетевых/API ошибок, request ID и измерение latency.

**Паттерны:** Adapter, Dependency Injection, Separation of Concerns.

**Контрольное задание:** пройти интервью Junior по tokens, context window, inference, quantization, sampling, streaming, OpenAI-compatible API и Adapter. Вопросы по одному, оценка ответа 0–5, без показа ответа до попытки.

**Интеграция и критерии:**
- [ ] `GET /health` работает независимо от LLM.
- [ ] Реализован `POST /api/v1/chat/completions`.
- [ ] Application service не зависит от OpenAI SDK.
- [ ] Есть streaming либо документировано ограничение upstream.
- [ ] Ошибки и таймауты обработаны.
- [ ] Unit-тесты используют fake/mock client.
- [ ] Настройки запуска Qwen/llama.cpp не изменялись.

## Неделя 2 — Python AI Backend
**Теория:** type hints, Protocol/ABC, dataclasses, async/await, asyncio tasks/cancellation, FastAPI routing/dependencies/middleware, Pydantic v2, SQL, PostgreSQL, SQLAlchemy 2 Async, transactions, pooling, Alembic, DTO, Service Layer, Repository, Clean/Hexagonal Architecture.

**Задача проекта:** добавить PostgreSQL, миграции и сущности Conversation/Message; реализовать CRUD диалогов, историю сообщений, пагинацию, валидацию и разделение API/application/domain/infrastructure.

**Контрольное задание:** спроектировать backend диалогов на FastAPI + Pydantic v2 + SQLAlchemy Async + PostgreSQL. Предоставить API-контракты, критерии приёмки, edge cases и тест-план; решение не показывать до попытки.

**Критерии:**
- [ ] Миграции воспроизводимы.
- [ ] Диалоги и сообщения сохраняются.
- [ ] Бизнес-логика не зависит от FastAPI.
- [ ] Корректно обрабатываются транзакции и ошибки.
- [ ] Есть unit- и integration-тесты.

## Неделя 3 — Embeddings и Vector Search
**Теория:** embeddings, vector space, cosine similarity, dot product, Euclidean distance, normalization, размерность, Sentence Transformers, мультиязычные модели, exact/approximate nearest neighbors, HNSW, Top-K, metadata filtering.

**Задача проекта:** выбрать embedding-модель с поддержкой русского языка и проверить на выборке; создать Embedding Service, подключить pgvector, хранить векторы и метаданные, реализовать semantic search и фильтрацию.

**Контрольное задание:** реализовать поиск по коллекции текстов; обосновать метрику, индекс, Top-K и фильтры; проверить похожие слова с разным смыслом, русский/английский и нерелевантные результаты.

**Критерии:**
- [ ] Векторы создаются и сохраняются.
- [ ] Semantic search и metadata filtering работают.
- [ ] Есть тесты граничных случаев.
- [ ] Сравнены минимум две конфигурации модели/поиска.

## Неделя 4 — RAG Engineering
**Теория:** document ingestion/parsing, PDF/DOCX extraction, очистка и метаданные, fixed/recursive/semantic chunking, overlap, indexing/retrieval/generation, BM25, hybrid search, Reciprocal Rank Fusion, query rewriting, reranking, contextual compression, context assembly, grounding, citations, prompt injection.

**Задача проекта:** обработка PDF/DOCX/TXT/Markdown; pipeline загрузки; несколько стратегий chunking; semantic и keyword retrieval; hybrid retrieval и reranking; ответы с цитатами и отказ при недостатке подтверждений.

**Контрольное задание:** RAG для документов. Проверить отсутствующий ответ, противоречия, несколько вопросов, сведения в разных файлах, нерелевантные результаты и prompt injection в документе.

**Критерии:**
- [ ] Документы обрабатываются, ошибки парсинга изолированы.
- [ ] Поиск возвращает фрагменты с provenance.
- [ ] Ответ содержит проверяемые цитаты.
- [ ] Недостаток данных приводит к контролируемому отказу.
- [ ] Есть контрольные вопросы и сравнение двух retrieval-конфигураций.

## Неделя 5 — Evaluation и Observability
**Теория:** golden/synthetic datasets, deterministic tests vs LLM evaluation, LLM-as-a-Judge, faithfulness, answer relevancy, context precision/recall, Recall@K, MRR/NDCG на базовом уровне, regression testing, reproducibility, tracing, spans, latency, token usage, prompt/version tracking.

**Задача проекта:** подготовить 50–100 вопросов с ожидаемыми ответами и источниками; подключить DeepEval и/или Ragas; настроить Langfuse tracing; измерять latency parsing/embedding/retrieval/reranking/generation; сравнить конфигурации и сформировать отчёт.

**Контрольное задание:** оценить готовый RAG, найти минимум пять типов ошибок, предложить улучшения и объяснить ограничения LLM-as-a-Judge.

**Критерии:**
- [ ] Есть версионируемый evaluation dataset.
- [ ] Evaluation запускается повторяемо.
- [ ] Метрики retrieval и generation разделены.
- [ ] Трассы помогают найти проблемный этап.
- [ ] Есть baseline и отчёт улучшенной конфигурации.

## Неделя 6 — Agents и Agentic Workflows
**Теория:** workflow vs agent, tool/function calling, ReAct, agent loop, planning/execution, LangGraph state/nodes/edges/conditional routing, checkpointing, persistent state, limits, Human-in-the-loop, MCP client/server/tools/resources/prompts, single vs multi-agent trade-offs.

**Задача проекта:** создать Research Assistant на LangGraph с инструментами `search_documents`, `search_chunks`, `get_document`, `compare_documents`, `summarize_document`, `create_report`. Добавить валидацию аргументов, лимит шагов, обработку ошибок, checkpointing и подтверждение действий с побочными эффектами. MCP server — дополнительная задача.

**Контрольное задание:** проверить неверный выбор инструмента, ошибку инструмента, некорректные аргументы, отмену, восстановление состояния и запрещённое действие.

**Критерии:**
- [ ] Агент реализован как управляемый граф.
- [ ] Инструменты имеют схемы и валидацию.
- [ ] Есть лимит итераций и обработка ошибок.
- [ ] Вызовы трассируются.
- [ ] Есть тесты узлов и workflow.

## Неделя 7 — Production AI Engineering
**Теория:** timeout, retry/backoff, idempotency, circuit breaker, graceful degradation, rate limiting, concurrency, caching, connection pooling, queues, prompt injection, data leakage, secrets management, access control, file limits, logs/metrics/health checks, Docker/Compose/CI, OWASP Top 10 for LLM Applications.

**Задача проекта:** реализовать необходимые механизмы отказоустойчивости; фоновые задачи индексации (Celery + Redis только при обоснованной необходимости); idempotency, лимиты файлов и запросов, ограничения инструментов, структурированные логи, health checks, Docker Compose и CI.

**Контрольное задание:** failure-mode review для недоступности LLM/БД/очереди, повторного запуска задачи, слишком большого файла и попытки агента обратиться к запрещённому ресурсу.

**Критерии:**
- [ ] Секреты отсутствуют в репозитории.
- [ ] Повторная обработка не создаёт дубликаты.
- [ ] Ошибки компонентов контролируются.
- [ ] Есть ограничения файлов и инструментов.
- [ ] CI запускает lint/type check/tests.
- [ ] Проект запускается через Docker Compose.

## Неделя 8 — System Design и портфолио
**Теория:** system design, архитектурные trade-offs, stateless services, горизонтальное масштабирование, fault tolerance, backpressure, индексы и оптимизация запросов, SLO/SLA на концептуальном уровне, latency/throughput/bottlenecks, конкурентные запросы к локальному inference server, benchmark methodology.

**Задача проекта:** аудит архитектуры, тестов, типизации, безопасности; измерение latency этапов; ограниченный нагрузочный тест; проверка конкурентных запросов к llama.cpp; README, диаграммы, ADR, evaluation и benchmark reports; короткая демонстрация.

**Контрольное задание:** комплексное собеседование Middle AI Engineer по Backend, LLM, RAG, Agents, Evaluation и Production. Для решений объяснить альтернативы и последствия.

**Критерии:**
- [ ] Новый разработчик запускает проект по README.
- [ ] Есть архитектурная и ER-диаграммы.
- [ ] Есть API docs и ADR.
- [ ] Есть evaluation и benchmark reports с методикой.
- [ ] Есть тесты и демонстрация.
- [ ] Известные ограничения задокументированы.

---

## 6. Оценка компетенций

| Компетенция | Вес |
|---|---:|
| Python и Backend | 20% |
| LLM Fundamentals | 15% |
| RAG Engineering | 20% |
| Agents и Workflows | 15% |
| Evaluation и Observability | 10% |
| Architecture и SDD | 10% |
| Production Engineering | 10% |

**Junior:** реализует компонент по ясной спецификации с поддержкой.  
**Middle:** самостоятельно проектирует, реализует, тестирует и диагностирует компонент.  
**Middle+:** оценивает системные компромиссы, надёжность, безопасность, качество и эксплуатационные ограничения.

Это ориентир для самооценки, а не формальная сертификация.

## 7. Артефакты портфолио

1. Git-репозиторий и README.
2. Архитектурная диаграмма и ER-диаграмма.
3. API documentation и ADR.
4. Unit/integration/e2e tests.
5. Evaluation dataset и отчёт.
6. Benchmark report с методикой.
7. Демонстрация RAG с цитатами.
8. Демонстрация agent workflow.
9. Docker Compose и CI.
10. Раздел Known Limitations.

## 8. Ежедневный ритм (2 часа)

- 25–30 минут — теория по текущей задаче.
- 15 минут — конспект и проверка понимания.
- 60–70 минут — реализация или тестирование.
- 10–15 минут — фиксация результата и обновление `PROGRESS.md`.

Один день в неделю — повторение, рефакторинг или закрытие незавершённых задач.

## 9. Правило перехода между неделями

Переходить дальше после того, как можешь своими словами объяснить ключевые концепции, самостоятельно внести изменение, написать/исправить тест, обосновать архитектурное решение и назвать ограничения реализации.

**Главный результат:** способность самостоятельно спроектировать, реализовать, измерить и объяснить локальный AI-продукт, а не просто подключить набор библиотек.
