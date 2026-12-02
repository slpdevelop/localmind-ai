# LocalMind AI — план обучения и разработки

**Срок:** 8 недель · **Нагрузка:** 2 часа в день, 5–6 дней в неделю · **Формат:** сбалансированный · **Интерфейс:** минимальный, приоритет Backend и AI.  
**Целевой MVP:** Python-ориентированный AI Development Assistant; универсальность — долгосрочное направление, не обещание первой версии.

> Цель — создать демонстрационный локальный AI-продукт и подтвердить навыки артефактами: кодом, тестами, спецификациями, evaluation-отчётом и документацией. Восемь недель не гарантируют формального уровня Middle+: уровень определяется самостоятельностью и качеством инженерных решений.

## 1. Продукт

**LocalMind AI — AI Development Assistant.** Пользователь загружает идею, предложение, ТЗ, документацию или существующую кодовую базу. Система анализирует материалы, выявляет пробелы, задаёт уточняющие вопросы, формирует план разработки и помогает последовательно выполнять задачи, проверять результат и поддерживать актуальный прогресс.

Цель — убрать ручное составление плана, необходимость поддерживать контекст и писать сложные структурированные промпты. Пользователь взаимодействует с системой естественным языком, а система переводит работу в проверяемые проектные артефакты.

Основной цикл: Intake → Discovery → Planning → Development Guidance → Review → Progress Update.

Ключевые свойства:
- Local-first: генерация через существующую Qwen, обслуживаемую llama.cpp.
- Долгосрочно — stack-agnostic сопровождение проектов; первый MVP глубоко работает с Python-репозиториями, собственный backend LocalMind — Python.
- Требования, задачи, зависимости и статусы представлены структурированно.
- Семантический поиск по требованиям, документам, коду и решениям обеспечивает контекст.
- У каждого извлечённого факта есть источник; предположения и неизвестные явно помечаются.
- Пользователь подтверждает существенные решения и действия с побочными эффектами.
- Система не обещает полностью автономную или безошибочную разработку.

Подробное видение: `specs/000-product-vision.md`.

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
| Документы и код | PyMuPDF, python-docx; безопасные парсеры исходников добавлять по необходимости |
| Агентные workflow | Простой Python workflow сначала; LangGraph только если появится реальная сложность состояния/ветвления |
| Тесты | pytest |
| Evaluation | Собственный фиксированный dataset + pytest; DeepEval или Ragas — выбрать максимум один при доказанной пользе |
| Observability | структурированные логи и tracing сначала; Langfuse — опционально после появления нескольких AI-шагов |
| Логи | structlog или стандартный logging |
| Фоновые задачи | синхронно/async в приложении сначала; очередь — только при длительной обработке и доказанной необходимости |
| Развёртывание | Docker Compose |
| CI | GitHub Actions |
| Нагрузочное тестирование | простые измерения и профиль нагрузки; Locust — опционально для отдельного нагрузочного этапа |

Не внедрять библиотеки «для резюме». Кандидаты для последующего сравнения: LangGraph, LangChain, LlamaIndex, Qdrant, LiteLLM, Pydantic AI, MCP Python SDK, Promptfoo, MLflow, Transformers, PyTorch. Выбор фиксировать ADR только при наличии конкретной проблемы и критериев сравнения.

## 4. Инженерные практики

### SDD — Spec-Driven Development
Для каждой функции: проблема → требования → API/данные → архитектурное решение → критерии приёмки → тест-план → декомпозиция → реализация → проверка и документация. Не начинать кодирование при неоднозначных требованиях.

Для состояния проекта использовать PostgreSQL как источник истины; pgvector — для семантического поиска; оригиналы документов и код — в файловом хранилище/Git. См. `specs/ADR-001-project-memory-storage.md`.

### TDD и тестирование
Использовать Red → Green → Refactor там, где это полезно. Разделять unit/integration/contract tests и evaluation-тесты. Не проверять свободный ответ LLM точным совпадением строки; проверять структуру, инварианты и качество на фиксированном датасете. Evaluation начинается вместе с первым AI use case: сначала 5–10 ручных эталонных сценариев, затем расширение набора; не откладывать его до Недели 5.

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

## Неделя 2 — Python AI Backend и Project Workspace
**Теория:** type hints, Protocol/ABC, dataclasses, async/await, asyncio tasks/cancellation, FastAPI routing/dependencies/middleware, Pydantic v2, SQL, PostgreSQL, SQLAlchemy 2 Async, transactions, pooling, Alembic, DTO, Service Layer, Repository, Clean/Hexagonal Architecture.

**Задача проекта:** добавить PostgreSQL, миграции и минимальный Project Workspace: Project, SourceAsset, Conversation/Message (если диалог нужен для Discovery), ProjectEvent. Реализовать создание/получение проекта, изоляцию данных по project_id, хранение сообщений и событий, пагинацию, валидацию и разделение API/application/infrastructure. Не моделировать весь будущий домен заранее: Requirement/Task/Plan появятся в соответствующих неделях после уточнения use cases.

**Контрольное задание:** спроектировать backend диалогов на FastAPI + Pydantic v2 + SQLAlchemy Async + PostgreSQL. Предоставить API-контракты, критерии приёмки, edge cases и тест-план; решение не показывать до попытки.

**Критерии:**
- [ ] Миграции воспроизводимы.
- [ ] Диалоги и сообщения сохраняются.
- [ ] Бизнес-логика не зависит от FastAPI.
- [ ] Корректно обрабатываются транзакции и ошибки.
- [ ] Есть unit- и integration-тесты.

## Неделя 3 — Embeddings и Vector Search
**Теория:** embeddings, vector space, cosine similarity, dot product, Euclidean distance, normalization, размерность, Sentence Transformers, мультиязычные модели, exact/approximate nearest neighbors, HNSW, Top-K, metadata filtering.

**Задача проекта:** выбрать embedding-модель с поддержкой русского языка и проверить на небольшом доменном наборе; создать Embedding Service, подключить pgvector и реализовать semantic search по проектным материалам. До выбора модели создать маленький retrieval evaluation set и baseline. Хранить provenance и версию индексируемого источника. Структурированные статусы и задачи остаются в PostgreSQL, а не выводятся из similarity search.

**Контрольное задание:** реализовать поиск по коллекции текстов; обосновать метрику, индекс, Top-K и фильтры; проверить похожие слова с разным смыслом, русский/английский и нерелевантные результаты.

**Критерии:**
- [ ] Векторы создаются и сохраняются.
- [ ] Semantic search и metadata filtering работают.
- [ ] Есть тесты граничных случаев.
- [ ] Сравнены минимум две конфигурации модели/поиска.

## Неделя 4 — Source Intake и Retrieval
**Теория:** document ingestion/parsing, PDF/DOCX extraction, очистка и метаданные, fixed/recursive/semantic chunking, overlap, indexing/retrieval/generation, BM25, hybrid search, Reciprocal Rank Fusion, query rewriting, reranking, contextual compression, context assembly, grounding, citations, prompt injection.

**Задача проекта:** реализовать Source Intake для текстовых описаний, PDF/DOCX/Markdown/TXT и ZIP-снимка ограниченного Python-репозитория. Ввести лимиты размера/количества файлов, защиту от zip-slip/path traversal, игнорирование бинарных файлов, секретов и generated directories. Извлекать текст и метаданные, сохранять оригинал и provenance, индексировать chunks; поддержать обновление/удаление источников и обнаружение устаревшего индекса. Добавить semantic retrieval; keyword/hybrid search — только если baseline покажет, что semantic search недостаточен. На этом этапе система ищет контекст, но ещё не генерирует полный план автоматически.

**Контрольное задание:** RAG для документов. Проверить отсутствующий ответ, противоречия, несколько вопросов, сведения в разных файлах, нерелевантные результаты и prompt injection в документе.

**Критерии:**
- [ ] Документы обрабатываются, ошибки парсинга изолированы.
- [ ] Поиск возвращает фрагменты с provenance.
- [ ] Ответ содержит проверяемые цитаты.
- [ ] Недостаток данных приводит к контролируемому отказу.
- [ ] Есть контрольные вопросы и сравнение двух retrieval-конфигураций.

## Неделя 5 — Discovery, Planning и Evaluation
**Теория:** requirements engineering, functional/non-functional requirements, constraints, assumptions, ambiguity, conflict detection, clarification strategy, decomposition, dependency graph, acceptance criteria, architecture proposals/trade-offs; углубление evaluation: golden/synthetic datasets, deterministic tests vs LLM evaluation, LLM-as-a-Judge и его ограничения, faithfulness, answer relevancy, context precision/recall, Recall@K, MRR/NDCG на базовом уровне, regression testing, reproducibility, tracing, spans, latency, token usage, prompt/version tracking.

**Задача проекта:** реализовать Discovery и Planning pipeline: извлечение требований с provenance, классификацию фактов/допущений/вопросов/рисков, обнаружение конфликтов, диалог уточнения, Project Brief, архитектурные предложения, этапы и задачи с зависимостями и критериями приёмки. Хранить версии плана и объяснимые изменения между версиями. Расширить evaluation-набор, созданный ранее, и оценивать полноту требований, корректность источников, полезность вопросов и качество декомпозиции; добавить tracing.

**Контрольное задание:** оценить готовый RAG, найти минимум пять типов ошибок, предложить улучшения и объяснить ограничения LLM-as-a-Judge.

**Критерии:**
- [ ] Требования, допущения, риски и открытые вопросы представлены раздельно.
- [ ] Система задаёт уточняющие вопросы по критическим пробелам.
- [ ] План содержит зависимости и критерии приёмки.
- [ ] Есть версионируемый evaluation dataset для retrieval и planning.
- [ ] Evaluation и трассировка помогают находить ошибки pipeline.

## Неделя 6 — Agents и Agentic Workflows
**Теория:** workflow vs agent, tool/function calling, ReAct, agent loop, planning/execution, LangGraph state/nodes/edges/conditional routing, checkpointing, persistent state, limits, Human-in-the-loop, MCP client/server/tools/resources/prompts, single vs multi-agent trade-offs.

**Задача проекта:** создать контролируемый Development Workflow на простом Python workflow; перейти на LangGraph только если тестируемые требования к checkpointing/ветвлению/возобновлению действительно оправдывают его: выбрать задачу, собрать её контекст из требований/кода/ADR/прогресса, предложить план реализации, подготовить изменения и тест-план, провести review, запросить подтверждение и обновить прогресс. Ограничить инструменты чтением/разрешёнными действиями; опасные операции требуют подтверждения. MCP — дополнительная задача.

**Контрольное задание:** проверить неверный выбор инструмента, ошибку инструмента, некорректные аргументы, отмену, восстановление состояния и запрещённое действие.

**Критерии:**
- [ ] Агент реализован как управляемый граф.
- [ ] Инструменты имеют схемы и валидацию.
- [ ] Есть лимит итераций и обработка ошибок.
- [ ] Вызовы трассируются.
- [ ] Есть тесты узлов и workflow.

## Неделя 7 — Production AI Engineering
**Теория:** timeout, retry/backoff, idempotency, circuit breaker, graceful degradation, rate limiting, concurrency, caching, connection pooling, queues, prompt injection, data leakage, secrets management, access control, file limits, logs/metrics/health checks, Docker/Compose/CI, OWASP Top 10 for LLM Applications.

**Задача проекта:** обеспечить изоляцию проектов, контроль доступа, безопасность файлов и репозиториев, защиту от prompt injection и утечек; идемпотентную индексацию и обработку изменений; лимиты файлов/запросов/инструментов; аудит действий; проверку устаревания источников; Docker Compose и CI. Очереди и фоновые workers добавлять только если обработка файлов блокирует API или нужна надёжная повторная доставка.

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

**Задача проекта:** завершить end-to-end сценарий: загрузка исходных материалов → уточнение требований → согласование плана → выполнение задачи → review → обновление памяти и прогресса. Провести аудит архитектуры, тестов, безопасности и retrieval; измерить latency; подготовить README, диаграммы, ADR, evaluation/benchmark reports и демонстрацию.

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
7. Демонстрация source-grounded Discovery и Planning с трассировкой требований до источников.
8. Демонстрация retrieval/context assembly для выбранной задачи.
9. Демонстрация контролируемого workflow с подтверждением пользователя.
10. Docker Compose и CI.
11. Раздел Known Limitations.

## 8. Ежедневный ритм (2 часа)

- 25–30 минут — теория по текущей задаче.
- 15 минут — конспект и проверка понимания.
- 60–70 минут — реализация или тестирование.
- 10–15 минут — фиксация результата и обновление `PROGRESS.md`.

Один день в неделю — повторение, рефакторинг или закрытие незавершённых задач.

## 9. Правило перехода между неделями

Переходить дальше после того, как можешь своими словами объяснить ключевые концепции, самостоятельно внести изменение, написать/исправить тест, обосновать архитектурное решение и назвать ограничения реализации.

**Главный результат:** способность самостоятельно спроектировать, реализовать, измерить и объяснить локальный AI-продукт, а не просто подключить набор библиотек.


## 10. Уточнённая стратегия MVP и защита от scope creep

**Первый сквозной сценарий:** пользователь создаёт проект, загружает описание идеи и небольшой Python-репозиторий/документы, получает извлечённые требования с источниками, отвечает на критические вопросы, подтверждает план, выбирает одну задачу и получает проверяемый контекстный пакет для её реализации. После review пользователь подтверждает статус; система сохраняет событие и новую версию состояния.

**Не строить в первой версии:** универсальную поддержку всех языков, автоматический запуск кода, автоматические Git commit/push/merge, multi-agent систему, real-time collaboration, SaaS multi-tenancy, отдельный vector database cluster, очередь задач без измеренной необходимости.

**Правило по инструментам:** каждая новая библиотека должна отвечать на конкретное требование, которое неудобно/ненадёжно реализовать текущими средствами. Перед добавлением сравнить минимум простую реализацию и библиотеку по сложности, тестируемости, lifecycle, совместимости и эксплуатационной цене.

**Правило по оценке качества:** у каждого AI use case должны быть входные fixtures, ожидаемые структурные свойства, негативные случаи и regression tests. LLM-as-a-Judge может быть дополнительным сигналом, но не единственным критерием приёмки.
