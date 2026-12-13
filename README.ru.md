[English](./README.md) | **Русский** | [日本語](./README.ja.md)

# Никита — AI Systems & Rapid Prototyping Engineer

Проектирую и собираю **локальную/распределённую LLM-инфраструктуру**, **приватные RAG-пайплайны** и **автономные desktop/web AI-инструменты** в условиях жёстких ограничений по железу и приватности.

**Открыт к прямым контрактам, быстрым PoC/MVP (3–14 дней) и техническим аудитам · Удалённо по всему миру**  
📩 **Почта:** [dobaboda85@gmail.com](mailto:dobaboda85@gmail.com)

---

### Какие задачи закрываю за 3–14 дней

- **Локальный и распределённый запуск LLM:** разворачиваю рабочие модели на имеющемся или ограниченном железе без переплаты за облачные API и серверные GPU.
- **Приватные гибридные RAG и AI-пайплайны:** поиск по документам с правами доступа (pre-retrieval RBAC), ссылками на источники, защитой от галлюцинаций (abstention) и локальными моделями.
- **Быстрые AI-прототипы и аудит кодовых баз:** сборка рабочих desktop/web MVP под ключ (FastAPI + React/TS + Tauri 2) и доведение нестабильных AI-прототипов до рабочего состояния.

---

### Ключевой коммерческий кейс (Прикладной R&D · NDA)

**Распределённый кластер инференса DeepSeek и локальный AI-оркестратор**  
`llama.cpp` · `NVIDIA GPU` · `1 Gbps Ethernet` · `Qwen (~9B)` · `Hermes Desktop`

- **Задача:** запустить крупную модель DeepSeek локально на существующем парке офисных ПК без закупки дата-центровых GPU и автоматизировать координацию задач между разнородными узлами.
- **Ограничения:** ~20 разнородных офисных ПК (~320 ГБ RAM, ~160 ГБ VRAM суммарно) + 1 центральный узел управления (32 ГБ RAM, 16 ГБ VRAM) в стандартной сети 1 Gbps Ethernet.
- **Инженерный подход:** собрал прототип на `llama.cpp`, сравнив pipeline parallelism, tensor parallelism и MoE-схемы. Отказался от tensor parallelism из-за узкого места в 1 Gbps и простоя быстрых карт; выбрал **pipeline parallelism (~10 логических стадий)** с **локальным KV-cache на рабочих узлах**. На узле управления адаптировал локальную модель Qwen (~4B → ~9B, ~9 ч обучения + ~5 ч проверки в песочнице, настроенный контекст ~512K) в Hermes Desktop для проверки доступности узлов и планирования задач.
- **Наблюдаемые результаты прототипа:** рабочий мультиузловой прототип при нулевых затратах на серверные GPU; зафиксировано ~30 tok/s на крупной распределённой multi-expert конфигурации (и ~110–120 tok/s в отдельном прогоне меньшей модели на одной GPU).
- **Полный разбор:** [Читать технический кейс целиком (RU)](./case-studies/deepseek-distributed-inference-ru.md) · [EN](./case-studies/deepseek-distributed-inference-en.md) · [JA](./case-studies/deepseek-distributed-inference-ja.md)

---

### Рабочие инженерные системы (с живыми демо)

| Проект | Направление | Стек | Что делает |
| :--- | :--- | :--- | :--- |
| **[kobo-visual-inspection](https://github.com/NikitakWork/kobo-visual-inspection)** | Промышленное CV | PatchCore · ONNX Runtime · FastAPI · Tauri 2 | Локальная детекция визуальных аномалий: вердикт OK/NG, anomaly score и теплокарта дефекта. |
| **[genba-local-rag](https://github.com/NikitakWork/genba-local-rag)** | Приватный RAG | BM25 · FAISS · Ollama · FastAPI · Tauri 2 | Локальный гибридный RAG с фильтрацией доступа RBAC до поиска, цитатами и защитой от галлюцинаций. |
| **[orchestra-llm-router](https://github.com/NikitakWork/orchestra-llm-router)** | LLM-инфраструктура | FastAPI · Ollama · React · Chart.js · Tauri 2 | Детерминированный роутер LLM с политиками cost/latency, circuit breaker, failover на Ollama и живой телеметрией. |
| **[hoshu-ops-console](https://github.com/NikitakWork/hoshu-ops-console)** | Промышленные операции | FastAPI · SQLite FTS5 · React · Tauri 2 | Автономная детерминированная консоль инцидентов и ТО с поиском по регламентам, защитой от prompt-injection и журналом аудита. |

---

### Основной стек

`Python` · `FastAPI` · `TypeScript` · `React` · `Rust (Tauri 2)` · `llama.cpp` · `Ollama` · `PyTorch / ONNX Runtime` · `FAISS` · `SQLite FTS5` · `Linux`

---

### Связь

Нужен рабочий AI-прототип, приватный локальный LLM/RAG или быстрый аудит и починка существующей системы?  
Пишите на **[dobaboda85@gmail.com](mailto:dobaboda85@gmail.com)** с кратким описанием задачи и ограничений — отвечу с конкретным техническим разбором и оценкой сроков.
