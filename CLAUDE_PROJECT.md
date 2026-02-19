# YouTube Video Summarizer

## Описание проекта

Инструмент для автоматического создания кратких содержаний YouTube-видео с помощью LLM.
Получает транскрипцию видео по URL, разбивает на управляемые фрагменты и генерирует
структурированное саммари через Claude API.

## Стек технологий

- **Python 3.9+** -- основной язык
- **Anthropic SDK** (`anthropic`) -- взаимодействие с Claude API
- **youtube-transcript-api** -- извлечение субтитров/транскрипции из YouTube
- **Pydantic** -- валидация данных и конфигурации
- **httpx** -- HTTP-клиент (async)
- **tiktoken** или `anthropic.count_tokens` -- подсчет токенов
- **structlog** -- структурированное логирование
- **ruff** -- линтинг и форматирование
- **mypy** -- статическая проверка типов
- **pytest** + **pytest-asyncio** -- тестирование

## Структура проекта

```
youtube_summarizer/
├── CLAUDE.md
├── pyproject.toml
├── .env.example            # Шаблон переменных окружения
├── src/
│   └── youtube_summarizer/
│       ├── __init__.py
│       ├── main.py             # Точка входа, CLI
│       ├── config.py           # Pydantic Settings, загрузка конфигурации
│       ├── models.py           # Pydantic-модели данных (Video, Summary, Chunk)
│       ├── transcript/
│       │   ├── __init__.py
│       │   └── fetcher.py      # Получение транскрипции из YouTube
│       ├── llm/
│       │   ├── __init__.py
│       │   ├── client.py       # Обертка над Anthropic SDK
│       │   ├── prompts.py      # Шаблоны промптов
│       │   └── cache.py        # Кэширование ответов LLM
│       ├── processing/
│       │   ├── __init__.py
│       │   ├── chunker.py      # Разбиение текста на фрагменты
│       │   └── summarizer.py   # Логика суммаризации (оркестрация)
│       └── utils/
│           ├── __init__.py
│           ├── tokens.py       # Подсчет и контроль токенов
│           └── logging.py      # Настройка логирования
├── tests/
│   ├── conftest.py
│   ├── unit/
│   │   ├── test_chunker.py
│   │   ├── test_prompts.py
│   │   └── test_models.py
│   └── integration/
│       ├── test_transcript.py
│       └── test_summarizer.py
└── scripts/
    └── run.py                  # Скрипт для быстрого запуска
```

## Архитектурные принципы

### Разделение ответственности

Каждый модуль отвечает за одну задачу. Не смешивать получение транскрипции,
работу с LLM и форматирование вывода в одном файле.

```python
# Плохо -- все в одной функции
async def summarize_video(url: str) -> str:
    transcript = youtube_transcript_api.get(url)  # I/O
    response = client.messages.create(...)         # LLM
    return format_markdown(response)               # Форматирование

# Хорошо -- каждый слой отдельно
transcript = await fetcher.get_transcript(video_id)
chunks = chunker.split(transcript, max_tokens=3000)
summary = await summarizer.summarize(chunks)
```

### Dependency Injection

Передавать зависимости явно, не создавать клиенты внутри функций.

```python
# Плохо
class Summarizer:
    def __init__(self):
        self.client = anthropic.Anthropic()  # Жестко привязан

# Хорошо
class Summarizer:
    def __init__(self, client: anthropic.Anthropic) -> None:
        self.client = client
```

### Конфигурация через Pydantic Settings

```python
from pydantic_settings import BaseSettings

class AppConfig(BaseSettings):
    anthropic_api_key: str
    model_name: str = "claude-sonnet-4-20250514"
    max_tokens: int = 4096
    chunk_size: int = 3000
    cache_ttl: int = 3600
    log_level: str = "INFO"

    model_config = {"env_prefix": "YS_", "env_file": ".env"}
```

## Принципы работы с LLM/AI

### Prompt Engineering

**Четкие инструкции с заданной структурой вывода:**

```python
SUMMARIZE_PROMPT = """Ты -- ассистент для создания кратких содержаний видео.

Входные данные: транскрипция фрагмента YouTube-видео.

Задача: создай структурированное саммари.

Формат ответа (строго JSON):
{
  "main_topic": "Основная тема фрагмента",
  "key_points": ["Пункт 1", "Пункт 2"],
  "summary": "Краткое изложение в 2-3 предложениях"
}

Правила:
- Не добавляй информацию, которой нет в транскрипции
- Игнорируй рекламные вставки и призывы подписаться
- Сохраняй язык оригинала
"""
```

**Используй system prompt для роли, user prompt для данных:**

```python
response = await client.messages.create(
    model=config.model_name,
    max_tokens=config.max_tokens,
    system=SUMMARIZE_PROMPT,
    messages=[{"role": "user", "content": f"Транскрипция:\n{chunk_text}"}],
)
```

**Версионирование промптов** -- храни промпты как константы в `prompts.py`,
не разбрасывай строки по всему коду. При изменении промпта меняется одно место.

### Обработка ошибок API

```python
import anthropic
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=30),
    retry=retry_if_exception_type((
        anthropic.RateLimitError,
        anthropic.InternalServerError,
        anthropic.APIConnectionError,
    )),
)
async def call_llm(client: anthropic.AsyncAnthropic, prompt: str) -> str:
    try:
        response = await client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=4096,
            messages=[{"role": "user", "content": prompt}],
        )
        return response.content[0].text
    except anthropic.BadRequestError as e:
        logger.error("Невалидный запрос к API", error=str(e))
        raise
    except anthropic.AuthenticationError:
        logger.error("Неверный API-ключ")
        raise
```

### Управление контекстным окном

Claude имеет ограничение на размер контекста. Для длинных видео (1+ час)
транскрипция не поместится в одно сообщение.

**Стратегия chunking:**

```python
def split_into_chunks(
    text: str,
    max_tokens: int = 3000,
    overlap_tokens: int = 200,
) -> list[str]:
    """
    Разбивает текст на фрагменты с перекрытием.
    Перекрытие нужно чтобы не терять контекст на границах.
    Разбивать по предложениям, не по символам.
    """
    ...
```

**Map-Reduce для длинных видео:**

1. **Map**: каждый чанк суммаризируется отдельно
2. **Reduce**: промежуточные саммари объединяются в финальное

```python
async def summarize_long_video(chunks: list[str]) -> str:
    # Map -- параллельная суммаризация чанков
    chunk_summaries = await asyncio.gather(
        *[summarize_chunk(chunk) for chunk in chunks]
    )
    # Reduce -- финальное объединение
    return await merge_summaries(chunk_summaries)
```

### Подсчет токенов

Всегда считай токены перед отправкой запроса:

```python
from anthropic import Anthropic

def count_tokens(text: str, client: Anthropic) -> int:
    """Подсчитать количество токенов в тексте."""
    return client.count_tokens(text)

def fits_in_context(text: str, client: Anthropic, limit: int = 180_000) -> bool:
    """Проверить что текст помещается в контекстное окно с запасом."""
    token_count = count_tokens(text, client)
    return token_count < limit
```

### Кэширование ответов

Кэшируй результаты чтобы не тратить токены повторно:

```python
import hashlib
import json
from pathlib import Path

class DiskCache:
    def __init__(self, cache_dir: Path = Path(".cache/llm")) -> None:
        self.cache_dir = cache_dir
        self.cache_dir.mkdir(parents=True, exist_ok=True)

    def _key(self, prompt: str, model: str) -> str:
        content = f"{model}:{prompt}"
        return hashlib.sha256(content.encode()).hexdigest()

    def get(self, prompt: str, model: str) -> str | None:
        path = self.cache_dir / f"{self._key(prompt, model)}.json"
        if path.exists():
            data = json.loads(path.read_text())
            return data["response"]
        return None

    def set(self, prompt: str, model: str, response: str) -> None:
        path = self.cache_dir / f"{self._key(prompt, model)}.json"
        path.write_text(json.dumps({
            "prompt_hash": self._key(prompt, model),
            "model": model,
            "response": response,
        }))
```

### Безопасность

- **Никогда** не хранить `ANTHROPIC_API_KEY` в коде или git
- Использовать `.env` файл + `.gitignore`
- Валидировать входные URL (только youtube.com/youtu.be)
- Ограничивать длину входных данных
- Не передавать пользовательский ввод напрямую в system prompt

```python
# .env.example (коммитится в git)
YS_ANTHROPIC_API_KEY=sk-ant-...your-key-here...
YS_MODEL_NAME=claude-sonnet-4-20250514
YS_LOG_LEVEL=INFO

# .env (НЕ коммитится, добавлен в .gitignore)
```

## Стандарты кода

### Type hints обязательны

```python
# Плохо
def summarize(text, max_length=500):
    ...

# Хорошо
async def summarize(text: str, max_length: int = 500) -> SummaryResult:
    ...
```

### Pydantic для всех входных/выходных данных

```python
from pydantic import BaseModel, HttpUrl, field_validator

class VideoRequest(BaseModel):
    url: HttpUrl
    language: str = "ru"
    max_summary_length: int = 500

    @field_validator("url")
    @classmethod
    def validate_youtube_url(cls, v: HttpUrl) -> HttpUrl:
        host = str(v.host)
        if "youtube.com" not in host and "youtu.be" not in host:
            raise ValueError("URL должен быть ссылкой на YouTube")
        return v

class SummaryResult(BaseModel):
    video_id: str
    title: str
    main_topic: str
    key_points: list[str]
    summary: str
    token_usage: int
```

### Async по умолчанию

Все I/O операции (HTTP-запросы, файловая система для кэша) -- async:

```python
import anthropic

async def create_client(api_key: str) -> anthropic.AsyncAnthropic:
    return anthropic.AsyncAnthropic(api_key=api_key)
```

### Логирование вместо print

```python
import structlog

logger = structlog.get_logger()

# Плохо
print(f"Processing video {video_id}")
print(f"Error: {e}")

# Хорошо
logger.info("Обработка видео", video_id=video_id)
logger.error("Ошибка вызова LLM", error=str(e), attempt=attempt)
```

## Тестирование

### Unit-тесты: мокаем LLM

```python
import pytest
from unittest.mock import AsyncMock, MagicMock

@pytest.fixture
def mock_anthropic_client() -> AsyncMock:
    client = AsyncMock()
    message = MagicMock()
    message.content = [MagicMock(text='{"summary": "Test summary"}')]
    message.usage.input_tokens = 100
    message.usage.output_tokens = 50
    client.messages.create.return_value = message
    return client

@pytest.mark.asyncio
async def test_summarize_chunk(mock_anthropic_client: AsyncMock) -> None:
    from youtube_summarizer.processing.summarizer import summarize_chunk

    result = await summarize_chunk(mock_anthropic_client, "Some transcript text")
    assert result.summary == "Test summary"
    mock_anthropic_client.messages.create.assert_called_once()
```

### Тестирование промптов

```python
def test_prompt_fits_context() -> None:
    """Промпт + максимальный чанк должны помещаться в контекст."""
    from youtube_summarizer.llm.prompts import SUMMARIZE_PROMPT
    # Проверяем что system prompt не слишком длинный
    assert len(SUMMARIZE_PROMPT) < 5000

def test_prompt_contains_output_format() -> None:
    """Промпт должен содержать описание формата вывода."""
    from youtube_summarizer.llm.prompts import SUMMARIZE_PROMPT
    assert "JSON" in SUMMARIZE_PROMPT or "json" in SUMMARIZE_PROMPT
```

### Integration-тесты

Помечай тесты, требующие реального API, маркером:

```python
@pytest.mark.integration
@pytest.mark.asyncio
async def test_real_summarization() -> None:
    """Запускается только с --run-integration."""
    ...
```

Конфигурация в `pyproject.toml`:

```toml
[tool.pytest.ini_options]
markers = ["integration: требует реального API-ключа"]
asyncio_mode = "auto"
```

## CI/CD и линтинг

### Конфигурация в pyproject.toml

```toml
[tool.ruff]
target-version = "py39"
line-length = 100

[tool.ruff.lint]
select = [
    "E",    # pycodestyle errors
    "W",    # pycodestyle warnings
    "F",    # pyflakes
    "I",    # isort
    "B",    # flake8-bugbear
    "UP",   # pyupgrade
    "ASYNC",# flake8-async
]

[tool.mypy]
python_version = "3.9"
strict = true
warn_return_any = true
disallow_untyped_defs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
markers = ["integration: требует реального API-ключа"]
asyncio_mode = "auto"
```

### Команды для разработки

```bash
# Линтинг
ruff check src/ tests/
ruff format src/ tests/

# Проверка типов
mypy src/

# Тесты
pytest tests/unit/
pytest tests/integration/ -m integration  # Только с реальным API

# Все проверки разом
ruff check src/ tests/ && mypy src/ && pytest tests/unit/
```

## Принятие решений

При выборе между вариантами реализации приоритеты:

1. **Надежность** -- retry, fallback, валидация
2. **Экономия токенов** -- кэширование, оптимальные промпты, chunking
3. **Поддерживаемость** -- типизация, тесты, простота кода
4. **Производительность** -- async, параллельная обработка чанков