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

## Обработка ошибок

- **Доменные исключения**: иерархия от `YTSummarizerError` — `TranscriptError`, `LLMError`, `ValidationError`, `CacheError`
- **Fail fast**: валидация входных данных (Pydantic) до любой сетевой активности
- **Graceful degradation**: при ошибке отдельного чанка — retry, при исчерпании retry — понятная ошибка с контекстом
- **Exit codes**: `0` — успех, `1` — ошибка входных данных, `2` — ошибка API
- **Не подавлять исключения**: никаких bare `except:` или `except Exception: pass`

## Observability (логирование и диагностика)

- **structlog** — единственный инструмент логирования; `print()` запрещён
- **Уровни логов**: `DEBUG` — детали chunking, промпты; `INFO` — основной flow (URL, модель, cached, token_usage); `WARNING` — retry, fallback; `ERROR` — неуспешные операции
- **Обязательный контекст** в каждом лог-событии: `video_id`, `model_name`, `step` (fetch/chunk/summarize/export)
- **Маскирование секретов**: API-ключи никогда не попадают в логи
- **Метрики в выводе**: `token_usage` (input/output токены), `duration_ms`, `chunks_count`, `cached`

## CI/CD

- **Pre-commit hooks** — обязательны локально: `uv run pre-commit install`
- **CI pipeline** (GitHub Actions) — запускается на каждый push и PR:
  1. `uv sync` — установка зависимостей
  2. `uv run ruff check src/ tests/` — линтинг
  3. `uv run ruff format --check src/ tests/` — проверка форматирования
  4. `uv run mypy src/` — проверка типов
  5. `uv run pytest tests/unit/ --cov=src --cov-fail-under=80` — unit-тесты с покрытием
- **Integration-тесты** — запускаются отдельно, только вручную или по расписанию (требуют API-ключи)
- **Merge в master** — только через PR после прохождения всех проверок

## Стратегия ветвления

- **Trunk-based development**: короткоживущие feature-ветки от `master`
- Формат имён веток: `feature/<описание>`, `fix/<описание>`, `refactor/<описание>`
- Ветка живёт не дольше нескольких дней; частые мержи в `master`
- Squash merge при вливании PR — чистая история коммитов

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

## Документация

- **Docstrings** — обязательны для всех публичных классов и методов (формат Google-style)
- **CHANGELOG.md** — обновлять при каждом значимом изменении (Keep a Changelog)
- **docs/** — требования (SRS), архитектурные решения (ADR), схемы
- Внутренний код (private) документируется только если логика неочевидна

## Команды для разработки

```bash
uv sync                                          # Установка зависимостей
uv run ruff check src/ tests/                    # Линтинг
uv run ruff format src/ tests/                   # Форматирование
uv run mypy src/                                 # Проверка типов
uv run pytest tests/unit/                        # Unit-тесты
uv run pytest tests/unit/ --cov=src --cov-fail-under=80  # Unit-тесты с покрытием
uv run pytest tests/integration/ -m integration  # Integration-тесты
uv run pre-commit run --all-files                # Все pre-commit хуки
```
