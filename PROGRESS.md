# LocalMind AI — прогресс обучения и разработки

**План:** 8 недель · 2 часа в день · сбалансированный формат  
**Текущий статус:** Теория Недели 1 пройдена; контрольное интервью и реализация SPEC-001 не начаты  
**Текущая неделя:** 1  
**Версия продуктового направления:** 2.1 — AI Development Assistant (после критического review)

> Статус отражает только подтверждённое обучение. Изучение концепции не означает, что соответствующая функция реализована или проверена в коде.

## Обновление направления — 2026-12-02

LocalMind AI переориентирован с локальной платформы знаний/RAG Q&A на **AI Development Assistant**. Пользователь передаёт идею, предложение, ТЗ, документы или кодовую базу; система анализирует материал, уточняет требования, формирует план разработки и сопровождает выполнение задач, review и обновление прогресса.

Ключевое архитектурное правило: PostgreSQL хранит структурированное состояние проекта (требования, задачи, статусы, зависимости, решения, версии планов); pgvector обеспечивает semantic retrieval; оригиналы файлов и исходный код хранятся в файловом хранилище/Git. Векторная БД не является единственным источником истины.

Новый продуктовый документ: `specs/000-product-vision.md`. Предлагаемое решение по памяти: `specs/ADR-001-project-memory-storage.md`. 2026-12-02 проведён критический review v2; границы MVP, evaluation-first подход, правила версионирования плана и безопасной обработки ZIP/Python-репозитория уточнены в v3. Подробности: `REVIEW.md`. Добавлена Draft `SPEC-002` для будущего Project Workspace; она не утверждена и не начата.

## Общий прогресс
- [ ] Создан Git-репозиторий — не подтверждено.
- [ ] Проверено подключение LocalMind к существующему llama.cpp API — не подтверждено.
- [ ] Утверждена SPEC-001 — Draft.
- [x] Новое продуктовое направление зафиксировано в PRODUCT-000 — Draft, уточнено после review; продуктовая реализация не начата.
- [x] Проведён критический review стартового набора и уточнены границы MVP — документировано в REVIEW.md.
- [ ] Утверждена SPEC-002 Project Workspace — Draft, не начата.
- [ ] Созданы базовая структура приложения и тестовая конфигурация — не подтверждено.

## Статус по неделям

| Неделя | Тема | Статус | Артефакт |
|---|---|---|---|
| 1 | LLM Fundamentals и локальная модель | Теория пройдена; контрольное интервью и практика SPEC-001 впереди | LLM adapter, chat API |
| 2 | Python AI Backend | Не начата | Project Workspace, PostgreSQL, persistence |
| 3 | Embeddings и Vector Search | Значительная часть базовых понятий разобрана досрочно; практики нет | Embedding service, pgvector, semantic retrieval |
| 4 | Source Intake и Retrieval | Предварительно изучены chunking/retrieval; практики нет | Parsing, provenance, code/document indexing |
| 5 | Discovery и Planning | Не начата | Requirements, clarification, plan/task graph |
| 6 | Development Workflow | Не начата | Context builder, task guidance, review, progress |
| 7 | Production AI Engineering | Не начата | Security, reliability, isolation, CI |
| 8 | System Design и портфолио | Не начата | End-to-end demo, docs, evaluation, benchmarks |

## Журнал занятий

| Дата | Тема/задача | Что изучено | Что осталось | Самооценка 1–5 |
|---|---|---|---|---|
| 2026-12-01 — 2026-12-02 | LLM, embeddings, vector search и RAG fundamentals | Tokenization, token IDs, context window и бюджет контекста; Transformer на концептуальном уровне; KV cache и quantization на базовом уровне; chunks/overlap; различие token embeddings и document embeddings; embedding model и pooling; inference vs training; embeddings документов и query embeddings; Retriever и Vector DB; cosine similarity, dot product, Euclidean distance, normalization; ANN/HNSW; metadata filtering, Top-K, MMR и роль Retriever/application logic | Неделя 1: roles, inference lifecycle, GGUF, sampling, streaming, hallucinations, OpenAI-compatible API, prompt templates, few-shot, structured output. Неделя 3: закрепить теорию и перейти к реализации только по плану. Неделя 4: parsing/provenance/chunking/retrieval глубже. Проектная реализация пока не подтверждена | — |
| 2026-12-03 | Завершение теории Недели 1 — LLM Fundamentals | Роли сообщений (system/developer/user/assistant/tool); inference lifecycle; prefill/decode; KV cache; GGUF и quantization; temperature/top-p/max tokens; streaming и отмена генерации; hallucinations, prompt constraints и grounding; OpenAI-compatible API и OpenAI Python SDK; Prompt Templates; few-shot prompting; structured output, JSON mode и Pydantic validation. Разобраны различия между синтаксической проверкой JSON, проверкой схемы и бизнес-валидацией | Контрольное интервью Junior по критериям PLAN.md; практическая проверка существующего llama.cpp endpoint; реализация SPEC-001 (LLM Adapter, FastAPI endpoints, обычный/streaming вызов, ошибки/таймауты, request ID, latency, fake/mock tests) | — |
| 2026-12-02 | Изменение концепции LocalMind AI | Определено новое направление AI Development Assistant и принцип разделения PostgreSQL / pgvector / Git & file storage | Уточнить MVP и спецификации по мере прохождения учебного плана | — |
| 2026-12-02 | Критический review v2 и обновление набора до v3 | Сужен первый MVP до Python-ориентированного вертикального сценария; уточнены ожидаемые артефакты, evaluation, версии плана, безопасность ZIP и правила выбора библиотек; добавлена Draft SPEC-002 | Утвердить документы после обсуждения; не считать новую спецификацию реализованной | — |

## Контрольные точки

### Неделя 1 — LLM integration
- [ ] Объясняю разницу между LLM и inference server.
- [x] Понимаю tokenization и context window на базовом уровне.
- [x] Разобрал Transformer на концептуальном уровне.
- [x] Понимаю роли сообщений и inference lifecycle, включая prefill/decode.
- [x] Понимаю GGUF, quantization и влияние размера весов на доступную VRAM для KV cache.
- [x] Понимаю temperature, top-p и max tokens.
- [x] Понимаю streaming, его влияние на time-to-first-token и ограничения отмены генерации.
- [x] Понимаю hallucinations, prompt constraints и grounding; знаю, что инструкции не гарантируют отсутствие галлюцинаций.
- [x] Понимаю OpenAI-compatible API и назначение OpenAI Python SDK.
- [x] Понимаю Prompt Templates и few-shot prompting.
- [x] Понимаю structured output, JSON mode и Pydantic/schema validation.
- [ ] Прошёл контрольное интервью Junior по темам недели.
- [ ] Проверил существующий llama.cpp endpoint без изменения его настроек.
- [ ] Реализовал LLM adapter, обработку ошибок и тесты.

### Неделя 2 — Backend foundation
- [ ] Понимаю async и транзакции.
- [ ] Реализовал Project Workspace и persistence.
- [ ] Разделил API, application и infrastructure.

### Неделя 3 — Embeddings / Vector Search
- [x] Разобрал базовые embeddings, similarity, Top-K и metadata filtering теоретически.
- [ ] Выбрал embedding model и обосновал выбор на русском корпусе.
- [ ] Реализовал vector search и сравнил конфигурации.

### Неделя 4 — Source Intake / Retrieval
- [ ] Реализовал parsing документов и выбранных типов исходников.
- [ ] Сохраняется provenance (файл/путь/страницы или строки/версия).
- [ ] Индекс обновляется при изменении или удалении источника.
- [ ] Контекстный поиск возвращает проверяемые источники.

### Неделя 5 — Discovery / Planning / Evaluation
- [ ] Извлекаю требования, ограничения, допущения и открытые вопросы.
- [ ] Система задаёт уточняющие вопросы.
- [ ] Формируется план с задачами, зависимостями и критериями приёмки.
- [ ] Есть evaluation-набор для качества анализа и планирования.

### Неделя 6 — Development Workflow
- [ ] Система формирует контекст выбранной задачи.
- [ ] Реализован управляемый цикл guidance → implementation → review.
- [ ] Прогресс обновляется только после проверки/подтверждения.
- [ ] Есть checkpointing, лимиты и тесты workflow.

### Неделя 7 — Production
- [ ] Есть изоляция проектов и контроль доступа.
- [ ] Безопасно обрабатываются файлы и исходный код.
- [ ] Учитываются prompt injection и data leakage.
- [ ] Есть аудит действий, CI и воспроизводимый запуск.

### Неделя 8 — Portfolio
- [ ] End-to-end сценарий работает.
- [ ] Есть архитектурная диаграмма, ER diagram и ADR.
- [ ] Есть evaluation/benchmark reports.
- [ ] Есть документация и демонстрация.

## Блокеры и технический долг

| Дата | Проблема | Влияние | План решения | Статус |
|---|---|---|---|---|
| 2026-12-02 | Не подтверждены фактические параметры llama.cpp endpoint: base URL, model ID, API key requirement, streaming | Нельзя завершить конфигурацию и smoke test SPEC-001 | Проверить текущий endpoint из окружения приложения; зафиксировать значения только в локальном `.env`, не менять параметры запуска Qwen/llama.cpp | Открыто |
| 2026-12-02 | Не определены точные MVP-форматы исходного кода и стратегия безопасной индексации репозитория | Нельзя окончательно зафиксировать Source Intake scope | Начать с ограниченного набора текстовых форматов и Git snapshot; уточнить в SPEC-003 | Открыто |

## Следующий шаг

Теория Недели 1 завершена. Перейти к практической части SPEC-001 по `PLAN.md`: сначала проверить существующий `/v1/models` endpoint и зафиксировать фактический model ID, base URL и требования к API key/streaming. Затем подключить Qwen через OpenAI Python SDK и реализовать LLM Adapter и FastAPI-интеграцию. Не менять существующие настройки запуска Qwen/llama.cpp; не запускать второй inference server и не скачивать другую генеративную модель. Не считать практические критерии выполненными до проверок и тестов.

**Правило:** не отмечать задачу выполненной только потому, что код сгенерирован или приложение однажды запустилось. Нужны проверка, тесты и понимание реализации.
