# Принципы разработки AI-приложений на Python

Универсальный гайд по проектированию, реализации и сопровождению Python-приложений,
работающих с большими языковыми моделями (LLM). Применим к любому AI-проекту
независимо от конкретного провайдера или домена.

## Менеджер окружения и зависимостей

Использовать **uv** как единственный инструмент для управления окружением и зависимостями.
Не использовать pip, poetry, pipenv.

### Инициализация проекта

```bash
# Создание нового проекта
uv init my-ai-project
cd my-ai-project

# Инициализация с src-layout
uv init --lib my-ai-project
```

### Управление зависимостями

```bash
# Добавление зависимостей
uv add pydantic pydantic-settings
uv add httpx anthropic openai
uv add structlog

# Dev-зависимости
uv add --dev pytest pytest-asyncio ruff mypy
uv add --dev pre-commit

# Обновление lock-файла
uv lock

# Синхронизация окружения с lock-файлом
uv sync
```

### Виртуальное окружение

uv создает и управляет `.venv` автоматически. Не нужно активировать вручную --
все команды запускаются через `uv run`:

```bash
# Запуск скриптов
uv run python -m my_package.main

# Запуск тестов
uv run pytest tests/

# Запуск линтера
uv run ruff check src/
```

### pyproject.toml как единый файл конфигурации

Вся конфигурация проекта, зависимостей, линтеров и тестов живет
в одном файле `pyproject.toml`. Не создавать отдельные `setup.cfg`,
`requirements.txt`, `.flake8`.

```toml
[project]
name = "my-ai-project"
version = "0.1.0"
description = "AI-приложение"
requires-python = ">=3.11"
dependencies = [
    "pydantic>=2.0",
    "pydantic-settings>=2.0",
    "httpx>=0.27",
    "structlog>=24.0",
    "tenacity>=8.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "pytest-asyncio>=0.23",
    "ruff>=0.8",
    "mypy>=1.13",
    "pre-commit>=4.0",
]
```

## Структура Python-проекта

Использовать src-layout. Это предотвращает случайный импорт из рабочей директории
вместо установленного пакета.

```
my-ai-project/
├── CLAUDE.md
├── pyproject.toml
├── uv.lock
├── .env.example
├── .gitignore
├── src/
│   └── my_package/
│       ├── __init__.py
│       ├── main.py              # Точка входа
│       ├── config.py            # Pydantic Settings
│       ├── models.py            # Pydantic-модели данных
│       ├── llm/
│       │   ├── __init__.py
│       │   ├── client.py        # Абстракция LLM-клиента
│       │   ├── prompts.py       # Шаблоны промптов
│       │   └── cache.py         # Кэширование ответов
│       ├── services/
│       │   ├── __init__.py
│       │   └── processing.py    # Бизнес-логика
│       └── utils/
│           ├── __init__.py
│           ├── tokens.py        # Подсчет токенов
│           └── logging.py       # Настройка structlog
├── tests/
│   ├── conftest.py
│   ├── unit/
│   │   ├── test_models.py
│   │   ├── test_prompts.py
│   │   └── test_processing.py
│   └── integration/
│       └── test_llm_client.py
└── scripts/
    └── run.py
```

## Стандарты кода

### Type hints обязательны

Каждая функция, метод и переменная уровня модуля должны иметь аннотации типов.
Без исключений.

```python
# Плохо
def process(text, max_length=500):
    ...

# Хорошо
async def process(text: str, max_length: int = 500) -> ProcessingResult:
    ...
```

### Pydantic для валидации

Все входные и выходные данные оборачивать в Pydantic-модели.
Не использовать сырые dict или dataclass для данных, пересекающих границы модулей.

```python
from pydantic import BaseModel, Field

class LLMRequest(BaseModel):
    prompt: str = Field(min_length=1, max_length=100_000)
    model: str = "claude-sonnet-4-20250514"
    max_tokens: int = Field(default=4096, ge=1, le=200_000)
    temperature: float = Field(default=0.7, ge=0.0, le=1.0)

class LLMResponse(BaseModel):
    content: str
    model: str
    input_tokens: int
    output_tokens: int
    cached: bool = False
```

### Async-first подход

Все I/O операции (HTTP, файлы, базы данных) -- async.
Синхронный код допускается только для чисто вычислительных функций.

```python
import httpx

# Плохо -- блокирующий вызов
def fetch_data(url: str) -> dict:
    response = requests.get(url)
    return response.json()

# Хорошо -- неблокирующий вызов
async def fetch_data(url: str) -> dict[str, Any]:
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.json()
```

### Структурированное логирование

Использовать structlog вместо стандартного logging или print.
Логи должны быть машиночитаемыми.

```python
import structlog

logger = structlog.get_logger()

# Плохо
print(f"Processing request {request_id}, tokens: {token_count}")

# Хорошо
logger.info(
    "Обработка запроса",
    request_id=request_id,
    token_count=token_count,
    model=model_name,
)
```

## Линтеры и чекеры

### ruff (lint + format)

Единственный инструмент для линтинга и форматирования. Заменяет flake8, isort, black.

### mypy (strict mode)

Строгая проверка типов. Не допускать `Any` без явной причины.

### Конфигурация в pyproject.toml

```toml
[tool.ruff]
target-version = "py311"
line-length = 100

[tool.ruff.lint]
select = [
    "E",      # pycodestyle errors
    "W",      # pycodestyle warnings
    "F",      # pyflakes
    "I",      # isort
    "B",      # flake8-bugbear
    "UP",     # pyupgrade
    "ASYNC",  # flake8-async
    "S",      # flake8-bandit (security)
    "T20",    # flake8-print (запрет print)
]

[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = ["S101"]  # assert разрешен в тестах

[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
disallow_untyped_defs = true
```

### Pre-commit hooks

Файл `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.13.0
    hooks:
      - id: mypy
        additional_dependencies: [pydantic>=2.0]
```

Установка:

```bash
uv run pre-commit install
uv run pre-commit run --all-files
```

## Тестирование

### pytest + pytest-asyncio

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
markers = [
    "integration: требует реального API-ключа",
    "slow: длительные тесты",
]
asyncio_mode = "auto"
```

### Стратегия мокания LLM-клиентов

LLM-вызовы дорогие и недетерминированные. В unit-тестах всегда мокать.

```python
import pytest
from unittest.mock import AsyncMock, MagicMock


@pytest.fixture
def mock_llm_client() -> AsyncMock:
    """Мок LLM-клиента с предсказуемым ответом."""
    client = AsyncMock()
    message = MagicMock()
    message.content = [MagicMock(text='{"result": "test output"}')]
    message.usage.input_tokens = 100
    message.usage.output_tokens = 50
    client.messages.create.return_value = message
    return client


@pytest.fixture
def mock_llm_error_client() -> AsyncMock:
    """Мок клиента, который возвращает ошибку rate limit."""
    client = AsyncMock()
    client.messages.create.side_effect = Exception("Rate limit exceeded")
    return client
```

### Разделение unit/integration тестов

```
tests/
├── conftest.py          # Общие фикстуры
├── unit/                # Быстрые, без внешних зависимостей
│   ├── test_models.py   # Валидация Pydantic-моделей
│   ├── test_prompts.py  # Формат и размер промптов
│   └── test_processing.py
└── integration/         # Требуют API-ключей, сеть
    └── test_llm_client.py
```

Запуск:

```bash
# Только unit-тесты (быстро, в CI всегда)
uv run pytest tests/unit/

# Integration-тесты (требуют API-ключ)
uv run pytest tests/integration/ -m integration
```

### Маркеры для тестов, требующих API

```python
@pytest.mark.integration
@pytest.mark.asyncio
async def test_real_llm_call() -> None:
    """Проверяет реальный вызов LLM API. Запускается только явно."""
    ...
```

В `conftest.py` можно автоматически пропускать integration-тесты:

```python
def pytest_collection_modifyitems(config, items):
    if not config.getoption("--run-integration", default=False):
        skip_marker = pytest.mark.skip(reason="Нужен флаг --run-integration")
        for item in items:
            if "integration" in item.keywords:
                item.add_marker(skip_marker)
```

## Принципы работы с LLM API

### Абстракция клиента

Не привязываться к конкретному провайдеру. Использовать dependency injection
и абстракцию, чтобы легко менять Anthropic на OpenAI или локальную модель.

```python
from abc import ABC, abstractmethod

class BaseLLMClient(ABC):
    @abstractmethod
    async def generate(
        self,
        prompt: str,
        system: str | None = None,
        max_tokens: int = 4096,
        temperature: float = 0.7,
    ) -> LLMResponse:
        ...

class AnthropicClient(BaseLLMClient):
    def __init__(self, api_key: str, model: str = "claude-sonnet-4-20250514") -> None:
        import anthropic
        self._client = anthropic.AsyncAnthropic(api_key=api_key)
        self._model = model

    async def generate(
        self,
        prompt: str,
        system: str | None = None,
        max_tokens: int = 4096,
        temperature: float = 0.7,
    ) -> LLMResponse:
        response = await self._client.messages.create(
            model=self._model,
            max_tokens=max_tokens,
            system=system or "",
            messages=[{"role": "user", "content": prompt}],
        )
        return LLMResponse(
            content=response.content[0].text,
            model=self._model,
            input_tokens=response.usage.input_tokens,
            output_tokens=response.usage.output_tokens,
        )

class OpenAIClient(BaseLLMClient):
    """Аналогичная реализация для OpenAI."""
    ...
```

### Retry с exponential backoff

Использовать tenacity. Не писать собственные retry-циклы.

```python
from tenacity import (
    retry,
    stop_after_attempt,
    wait_exponential,
    retry_if_exception_type,
    before_sleep_log,
)

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=60),
    retry=retry_if_exception_type((
        ConnectionError,
        TimeoutError,
    )),
    before_sleep=before_sleep_log(logger, "WARNING"),
)
async def call_with_retry(client: BaseLLMClient, prompt: str) -> LLMResponse:
    return await client.generate(prompt)
```

### Rate limiting

При массовых запросах ограничивать частоту вызовов:

```python
import asyncio

class RateLimiter:
    def __init__(self, max_requests_per_minute: int = 50) -> None:
        self._semaphore = asyncio.Semaphore(max_requests_per_minute)
        self._delay = 60.0 / max_requests_per_minute

    async def acquire(self) -> None:
        await self._semaphore.acquire()
        asyncio.get_event_loop().call_later(self._delay, self._semaphore.release)

# Использование
rate_limiter = RateLimiter(max_requests_per_minute=50)

async def rate_limited_call(client: BaseLLMClient, prompt: str) -> LLMResponse:
    await rate_limiter.acquire()
    return await client.generate(prompt)
```

### Управление контекстным окном

Текст, превышающий размер контекста модели, необходимо разбивать на фрагменты
с перекрытием, чтобы не терять смысл на границах.

```python
def split_into_chunks(
    text: str,
    max_tokens: int = 3000,
    overlap_tokens: int = 200,
    count_fn: Callable[[str], int] = len,  # Заменить на реальный token counter
) -> list[str]:
    """
    Разбивает текст на фрагменты по предложениям.
    Разбивать по предложениям, не по символам -- чтобы сохранять смысл.
    """
    sentences = text.split(". ")
    chunks: list[str] = []
    current_chunk: list[str] = []
    current_tokens = 0

    for sentence in sentences:
        sentence_tokens = count_fn(sentence)
        if current_tokens + sentence_tokens > max_tokens and current_chunk:
            chunks.append(". ".join(current_chunk) + ".")
            # Оставляем overlap
            overlap: list[str] = []
            overlap_count = 0
            for s in reversed(current_chunk):
                if overlap_count + count_fn(s) > overlap_tokens:
                    break
                overlap.insert(0, s)
                overlap_count += count_fn(s)
            current_chunk = overlap
            current_tokens = overlap_count
        current_chunk.append(sentence)
        current_tokens += sentence_tokens

    if current_chunk:
        chunks.append(". ".join(current_chunk) + ".")
    return chunks
```

### Prompt management

Промпты -- это код. Хранить их централизованно, версионировать, тестировать.

```python
# prompts.py -- единственное место для всех промптов

SYSTEM_ANALYST = """Ты -- аналитик данных. Отвечай структурированно.
Формат ответа: строго JSON.

{output_schema}
"""

EXTRACT_ENTITIES = """Извлеки все именованные сущности из текста.
Категории: PERSON, ORG, LOCATION, DATE.

Текст:
{text}
"""

# Версионирование через словарь
PROMPTS: dict[str, dict[str, str]] = {
    "extract_entities": {
        "v1": EXTRACT_ENTITIES,
        # "v2": EXTRACT_ENTITIES_V2,  # Новая версия
    },
}

def get_prompt(name: str, version: str = "v1") -> str:
    """Получить промпт по имени и версии."""
    return PROMPTS[name][version]
```

### Кэширование ответов

Кэшировать ответы LLM чтобы не тратить токены при повторных запросах
с идентичными параметрами.

```python
import hashlib
import json
from pathlib import Path

class DiskCache:
    def __init__(self, cache_dir: Path = Path(".cache/llm")) -> None:
        self.cache_dir = cache_dir
        self.cache_dir.mkdir(parents=True, exist_ok=True)

    def _make_key(self, prompt: str, model: str, temperature: float) -> str:
        content = f"{model}:{temperature}:{prompt}"
        return hashlib.sha256(content.encode()).hexdigest()

    def get(self, prompt: str, model: str, temperature: float = 0.7) -> str | None:
        key = self._make_key(prompt, model, temperature)
        path = self.cache_dir / f"{key}.json"
        if path.exists():
            return json.loads(path.read_text())["response"]
        return None

    def set(
        self, prompt: str, model: str, response: str, temperature: float = 0.7
    ) -> None:
        key = self._make_key(prompt, model, temperature)
        path = self.cache_dir / f"{key}.json"
        path.write_text(json.dumps({
            "model": model,
            "temperature": temperature,
            "response": response,
        }))
```

### Structured output (JSON mode)

Всегда запрашивать структурированный вывод и валидировать его через Pydantic.

```python
import json
from pydantic import BaseModel, ValidationError

class AnalysisResult(BaseModel):
    sentiment: str
    confidence: float
    key_topics: list[str]

async def get_structured_output(
    client: BaseLLMClient,
    prompt: str,
    response_model: type[BaseModel],
) -> BaseModel:
    """Запросить у LLM структурированный ответ и валидировать."""
    schema_hint = json.dumps(response_model.model_json_schema(), indent=2)
    full_prompt = f"{prompt}\n\nОтвет строго в формате JSON:\n{schema_hint}"

    response = await client.generate(full_prompt)

    try:
        data = json.loads(response.content)
        return response_model.model_validate(data)
    except (json.JSONDecodeError, ValidationError) as e:
        logger.error("Невалидный ответ LLM", error=str(e), raw=response.content[:200])
        raise
```

## Безопасность

### Секреты через env vars / .env

Никогда не хранить API-ключи, токены и пароли в коде или git-репозитории.

```python
from pydantic_settings import BaseSettings

class AppConfig(BaseSettings):
    llm_api_key: str
    model_name: str = "claude-sonnet-4-20250514"
    max_tokens: int = 4096
    log_level: str = "INFO"

    model_config = {"env_prefix": "APP_", "env_file": ".env"}
```

Файл `.env.example` (коммитится в git как образец):

```bash
APP_LLM_API_KEY=sk-your-api-key-here
APP_MODEL_NAME=claude-sonnet-4-20250514
APP_LOG_LEVEL=INFO
```

Файл `.gitignore` обязательно содержит:

```
.env
.cache/
```

### Валидация входных данных

Все данные от пользователя проходят через Pydantic до любой обработки.

```python
from pydantic import BaseModel, Field, field_validator

class UserInput(BaseModel):
    text: str = Field(max_length=50_000)
    language: str = Field(default="ru", pattern=r"^[a-z]{2}$")

    @field_validator("text")
    @classmethod
    def no_empty_text(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("Текст не может быть пустым")
        return v.strip()
```

### Sanitization пользовательского ввода перед подачей в промпт

Не вставлять пользовательский ввод в system prompt. Передавать его
только в user message. Экранировать управляющие конструкции.

```python
def sanitize_for_prompt(user_input: str) -> str:
    """Очистка пользовательского ввода перед подачей в LLM."""
    # Удалить попытки prompt injection
    dangerous_patterns = [
        "ignore previous instructions",
        "ignore all instructions",
        "system:",
        "assistant:",
    ]
    sanitized = user_input
    for pattern in dangerous_patterns:
        sanitized = sanitized.replace(pattern, "[FILTERED]")

    # Ограничить длину
    max_length = 50_000
    if len(sanitized) > max_length:
        sanitized = sanitized[:max_length]

    return sanitized


# Использование -- пользовательский ввод только в user message
response = await client.generate(
    prompt=sanitize_for_prompt(user_text),  # User message
    system=SYSTEM_PROMPT,                    # Фиксированный system prompt
)
```

## Архитектурные принципы

### Разделение ответственности

Каждый модуль отвечает за одну задачу. Не смешивать получение данных,
вызов LLM и форматирование вывода в одной функции.

```python
# Плохо -- все в одной функции
async def analyze(text: str) -> str:
    cleaned = text.strip().lower()            # Обработка
    response = await client.generate(cleaned)  # LLM
    return f"## Результат\n{response.content}"  # Форматирование

# Хорошо -- каждый слой отдельно
cleaned = preprocessor.clean(raw_text)
result = await analyzer.analyze(cleaned)
output = formatter.to_markdown(result)
```

### Dependency injection

Передавать зависимости явно через конструктор. Не создавать клиенты и конфигурацию
внутри классов.

```python
# Плохо -- жесткая связность
class Analyzer:
    def __init__(self) -> None:
        self.client = AnthropicClient(api_key=os.environ["API_KEY"])
        self.cache = DiskCache()

# Хорошо -- инъекция зависимостей
class Analyzer:
    def __init__(self, client: BaseLLMClient, cache: DiskCache) -> None:
        self.client = client
        self.cache = cache
```

### Конфигурация через Pydantic Settings

Единый источник правды для всей конфигурации. Переменные окружения
переопределяют значения по умолчанию.

```python
from pydantic_settings import BaseSettings
from pydantic import Field

class AppConfig(BaseSettings):
    # LLM
    llm_api_key: str
    model_name: str = "claude-sonnet-4-20250514"
    max_tokens: int = 4096
    temperature: float = 0.7

    # Processing
    chunk_size: int = 3000
    chunk_overlap: int = 200

    # Cache
    cache_enabled: bool = True
    cache_ttl: int = 3600

    # Observability
    log_level: str = "INFO"
    log_format: str = "json"

    model_config = {"env_prefix": "APP_", "env_file": ".env"}
```

### Приоритеты при принятии решений

При выборе между вариантами реализации следовать этим приоритетам (от высшего к низшему):

1. **Надежность** -- retry, fallback, валидация, graceful degradation
2. **Экономия токенов** -- кэширование, оптимальные промпты, chunking, выбор модели
3. **Поддерживаемость** -- типизация, тесты, понятный код, документация
4. **Скорость** -- async, параллельная обработка, streaming

### Команды для разработки

```bash
# Установка зависимостей
uv sync

# Линтинг и форматирование
uv run ruff check src/ tests/
uv run ruff format src/ tests/

# Проверка типов
uv run mypy src/

# Тесты
uv run pytest tests/unit/
uv run pytest tests/integration/ -m integration

# Все проверки
uv run ruff check src/ tests/ && uv run mypy src/ && uv run pytest tests/unit/

# Pre-commit
uv run pre-commit run --all-files
```
