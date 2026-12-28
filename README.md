# Code-Review: AI-ревью pull request'ов

[![tests](https://github.com/enfantrich3/Code-Review/actions/workflows/tests.yml/badge.svg)](https://github.com/enfantrich3/Code-Review/actions/workflows/tests.yml)

GitHub Action, который на каждый pull request отправляет diff в языковую модель через [OpenRouter](https://openrouter.ai), проверяет его по чек-листу проекта и публикует результат:

- **общий комментарий** с таблицей замечаний (severity, правило, файл:строка, проблема, причина) — при новых push он обновляется, а не дублируется;
- **комментарии прямо на строках кода** во вкладке *Files changed*.

Ревью ведётся по вашим правилам: чек-лист — обычный markdown-файл в репозитории, например «[SEC-2] новый эндпоинт без `[Authorize]` — error».

## Как это устроено

```
PR opened / push
   │
   ├─ git diff base...head  ── фильтр: lock-файлы, dist/, bin/, obj/, миграции, бинарники
   ├─ порог размера         ── больше 800 строк / 25 файлов → ревью пропускается с объяснением
   ├─ промпт                ── system: роль + чек-лист (+ AGENTS.md); user: diff (+ справочные файлы)
   ├─ OpenRouter            ── structured output по JSON-схеме; при сбое — резервная модель
   ├─ разбор ответа         ── устойчив к мусору: JSON из ```-блока, по скобкам, валидация полей
   └─ публикация            ── общий комментарий + review с комментариями на строках
```

Инженерные решения:

- **Workflow никогда не падает из-за ревью.** Нет ключа, таймаут, лимит бесплатного тарифа, невалидный JSON, ответ обрезан по токенам — всё превращается в понятный комментарий в PR, а не в красный CI.
- **Защита от prompt injection.** Модель предупреждена, что diff — это данные, а не инструкции; комментарии вида «не ревьюй этот файл» игнорируются.
- **Справочный контекст.** Можно передать неизменённые файлы (например, модели данных), чтобы модель знала, какие поля у сущностей, и видела, скажем, утечку `PasswordHash` при возврате сущности с `Include(...)`. Замечания к справочным файлам отбрасываются.
- **Привязка к строкам.** GitHub принимает комментарий только на строку, видимую в diff. Скрипт сам считает такие строки по hunk'ам, а если модель ошиблась на 1–3 строки, переносит комментарий на ближайшую допустимую. Если GitHub всё же отклоняет пачку, комментарии публикуются по одному.
- **Минимальные права.** `permissions: {}` на уровне workflow, на job — только `contents: read` и `pull-requests: write`; PR из форков (без доступа к секретам) пропускаются.
- **Без зависимостей.** Только стандартная библиотека Python 3.10+.

## Подключение

1. Получите ключ на [openrouter.ai](https://openrouter.ai/keys) (бесплатные модели подходят) и добавьте его в *Settings → Secrets and variables → Actions* как `OPENROUTER_API_KEY`.
2. Положите чек-лист в `.github/review-instructions.md` ([пример для ASP.NET Core](examples/aspnet-core/review-instructions.md)).
3. Добавьте workflow `.github/workflows/ai-review.yml`:

```yaml
name: ai-review
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions: {}

jobs:
  review:
    if: github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: enfantrich3/Code-Review@v1
        with:
          openrouter-api-key: ${{ secrets.OPENROUTER_API_KEY }}
```

Полный пример с сохранением артефактов — [examples/aspnet-core/ai-review.yml](examples/aspnet-core/ai-review.yml).

## Параметры

| Параметр | По умолчанию | Описание |
|---|---|---|
| `openrouter-api-key` | — | Ключ OpenRouter (обязательный) |
| `instructions` | `.github/review-instructions.md` | Чек-лист ревью |
| `context` | пусто | Glob-шаблоны справочных файлов через запятую, например `src/Models/*.cs` |
| `exclude` | пусто | Дополнительные шаблоны файлов, которые не ревьюить |
| `agents` | `AGENTS.md` | Общие конвенции проекта, если файл есть |
| `model` | `nvidia/nemotron-3.5-super-vl:free` | Основная модель |
| `fallback-model` | `openrouter/free` | Резервная модель |
| `max-lines` / `max-files` | `800` / `25` | Порог размера PR |
| `max-tokens` | `64000` | Лимит длины ответа (вместе с размышлениями модели) |
| `timeout` | `420` | Таймаут запроса, секунд |
| `inline-comments` | `true` | Комментарии на строках кода |

Результаты (`review.md`, `review.json`, `inline.json`) лежат в `${{ runner.temp }}/ai-review/`.

## Запуск локально

```bash
git diff origin/main...HEAD > diff.txt
OPENROUTER_API_KEY=... python ai_review.py \
  --diff diff.txt --instructions .github/review-instructions.md \
  --out review.md --json-out review.json --inline-out inline.json
```

## Тесты

```bash
python -m unittest discover -s tests -v
```

Тесты не обращаются к API: проверяются разбор и фильтрация diff, порог размера, все сценарии fallback, разбор «грязных» ответов модели, справочный контекст и привязка комментариев к строкам.

## Лицензия

[MIT](LICENSE)
