# Contributing

Правила работы с репозиторием, стандарты коммитов и процесс код-ревью.

## Git Flow

В проекте используется упрощённая модель ветвления, адаптированная под команду из двух разработчиков.

```mermaid
flowchart LR
    main["main<br/>(продакшн)"]
    develop["develop<br/>(интеграция)"]
    feature["feature/*<br/>(новые функции)"]
    hotfix["hotfix/*<br/>(срочные исправления)"]

    main --> develop
    develop --> feature
    feature -->|pull request| develop
    develop -->|релиз| main
    main --> hotfix
    hotfix --> main
    hotfix --> develop
```

**Ветки:**

- `main` — стабильная версия, каждое слияние помечается тегом.
- `develop` — интеграционная ветка для текущей разработки.
- `feature/<описание>` — новая функциональность, например `feature/moon-phase-api`.
- `hotfix/<описание>` — срочное исправление в `main`.

## Стандарты коммитов

Используется Conventional Commits. Формат:

```
<тип>(<область>): <краткое описание>
```

**Типы коммитов:**

| Тип | Описание | Пример |
| --- | --- | --- |
| `feat` | Новая функциональность | `feat(factors): add moon phase client` |
| `fix` | Исправление ошибки | `fix(api): validate absurdity level range` |
| `docs` | Изменения в документации | `docs(wiki): update architecture page` |
| `refactor` | Рефакторинг без изменения поведения | `refactor(generator): extract template loader` |
| `test` | Добавление или изменение тестов | `test(factors): add weather normalization tests` |
| `chore` | Вспомогательные изменения | `chore(deps): bump fastapi to 0.110` |

**Область** (в скобках) — модуль, которого касаются изменения: `api`, `ui`, `factors`, `generator`, `docs`, `ci`.

**Шаги:**

1. Создать ветку от актуального `develop`: `git checkout -b feature/<описание>`.
2. Внести изменения, следуя стандартам коммитов.
3. Запустить тесты локально: `pytest backend/tests/`.
4. Открыть Pull Request в `develop` с заполненным шаблоном.
5. Дождаться ревью от второго разработчика.
6. После approval выполнить Squash and Merge.
7. Удалить ветку `feature/*`.

## Шаблон Pull Request

Каждый PR должен содержать:

- **Описание**: что изменено и зачем.
- **Связанные задачи**: ссылки на issue в GitHub Projects.
- **Тип изменений**: feat / fix / refactor / docs / test.
- **Чек-лист**:
  - Код покрыт тестами.
  - Локальные тесты проходят.
  - Документация обновлена (если нужно).
  - Нет лишних файлов в коммитах.

## Code Review

**Правила ревью:**

- Минимум один approval от второго разработчика перед мёрджем.
- Ревью не должно занимать более 24 часов.
- Комментарии делятся на три уровня:
  - `blocking` — требует исправления перед мёрджем.
  - `suggestion` — рекомендация, не блокирующая мёрж.
  - `question` — уточнение, не требующее изменений.
- Автор PR отвечает на все комментарии до мёрджа.

**На что обращать внимание:**

- Корректность бизнес-логики и соответствие ТЗ.
- Покрытие тестами ключевых сценариев.
- Читаемость кода и соответствие PEP 8.
- Отсутствие хардкода секретов и API-ключей.
- Актуальность документации.

## Definition of Done

Задача считается завершённой, если:

1. Код написан и соответствует стандартам проекта.
2. Покрытие тестами не менее 80% для новой функциональности.
3. Все тесты проходят локально и в CI.
4. PR прошёл ревью и получил approval.
5. Документация обновлена (если затронуты публичные интерфейсы).
6. Задача перемещена в колонку "Done" на доске GitHub Projects.

## Локальная разработка

Перед началом работы:

```bash
git clone https://github.com/<username>/excuse-generator.git
cd excuse-generator
python -m venv venv
source venv/bin/activate  # или venv\Scripts\activate на Windows
pip install -r requirements.txt
```

Запуск тестов:

```bash
pytest backend/tests/
```

Линтер:

```bash
ruff check backend/ frontend/
```

## Связь с другими разделами

- Архитектура и компоненты — в разделе [Architecture](Architecture).
- Контракты API — в разделе [API-Documentation](API-Documentation).
- Общий обзор проекта — на странице [Home](Home).