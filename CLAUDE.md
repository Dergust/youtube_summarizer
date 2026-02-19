# Принципы разработки AI-приложений на Python

## Менеджер окружения и зависимостей

- Только **uv** (не pip, poetry, pipenv)
- Вся конфигурация в `pyproject.toml` (не setup.cfg, requirements.txt, .flake8)
- Виртуальное окружение управляется автоматически, запуск через `uv run`
- `uv add <pkg>` / `uv add --dev <pkg>` / `uv lock` / `uv sync`

## Структура проекта

- **src-layout**: `src/my_package/` — предотвращает случайный импорт
- Модули: `config.py`, `models.py`, `llm/` (client, prompts, cache), `services/`, `utils/`
- Тесты: `tests/unit/` (быстрые, без внешних зависимостей) и `tests/integration/`

## Стандарты кода

- **Type hints обязательны** для всех функций, методов и переменных уровня модуля
- **Pydantic-модели** для всех данных, пересекающих границы модулей (не dict/dataclass)
- **Async-first**: все I/O операции — async; синхронный код только для вычислений
- **structlog** вместо print/logging — машиночитаемые логи с контекстом: `logger.info("msg", key=value)`

## Линтеры и чекеры

- **ruff** — единственный инструмент для линтинга и форматирования (заменяет flake8, isort, black)
- **mypy** в strict mode — не допускать `Any` без явной причины
- Правила ruff: `E, W, F, I, B, UP, ASYNC, S, T20`; в тестах разрешен `assert` (`S101`)
- Pre-commit: `uv run pre-commit install && uv run pre-commit run --all-files`

## Тестирование

- **pytest + pytest-asyncio**, `asyncio_mode = "auto"`
- LLM-вызовы в unit-тестах **всегда мокать** (AsyncMock)
- Маркер `@pytest.mark.integration` для тестов с реальным API
- Unit: `uv run pytest tests/unit/` | Integration: `uv run pytest tests/integration/ -m integration`

## Принципы работы с LLM API

- **Абстракция клиента**: `BaseLLMClient` (ABC) + конкретные реализации (Anthropic, OpenAI)
- **Dependency injection** — передавать зависимости через конструктор
- **Retry**: использовать tenacity с exponential backoff, не писать свои retry-циклы
- **Rate limiting**: asyncio.Semaphore для ограничения частоты запросов
- **Chunking**: разбивать текст по предложениям с перекрытием (overlap)
- **Промпты — это код**: хранить централизованно в `prompts.py`, версионировать, тестировать
- **Кэширование**: `DiskCache` по хешу (prompt + model + temperature) — экономия токенов
- **Structured output**: запрашивать JSON, валидировать через Pydantic (`model_validate`)

## Безопасность

- Секреты через env vars / `.env` + `pydantic-settings` (`BaseSettings`)
- `.env` и `.cache/` — в `.gitignore`; `.env.example` — в git
- Все пользовательские данные через Pydantic до любой обработки
- Пользовательский ввод только в user message, не в system prompt
- Санитизация: фильтрация prompt injection паттернов, ограничение длины

## Архитектурные принципы

- **Разделение ответственности**: не смешивать получение данных, LLM-вызов и форматирование
- **Конфигурация**: единый `AppConfig(BaseSettings)` с `env_prefix` и `.env`
- Приоритеты: надежность > экономия токенов > поддерживаемость > скорость

## Git-коммиты

Формат сообщений определён в `.gitmessage`. Правила:

- Формат: `[<tag>] <subject>` (макс. 72 символа)
- Теги: `feature`, `fix`, `refactor`, `style`, `doc`, `test`, `version`, `hack`, `wip`, `perf`, `build`
- Можно комбинировать: `[fix][build] Fix dependency resolution`
- Subject — imperative mood, с заглавной буквы, без точки в конце
- Body (опционально) — что и почему, не как; отделять пустой строкой от subject

## Команды для разработки

```bash
uv sync                                          # Установка зависимостей
uv run ruff check src/ tests/                    # Линтинг
uv run ruff format src/ tests/                   # Форматирование
uv run mypy src/                                 # Проверка типов
uv run pytest tests/unit/                        # Unit-тесты
uv run pytest tests/integration/ -m integration  # Integration-тесты
uv run pre-commit run --all-files                # Все pre-commit хуки
```
