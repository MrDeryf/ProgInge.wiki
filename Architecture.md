# Architecture

Архитектура проекта **Генератор Оправданий**: компоненты, математическая модель и потоки данных.

## Компоненты системы

```mermaid
flowchart TB
    subgraph Client["Клиент"]
        UI["Streamlit UI"]
    end

    subgraph Server["Сервер"]
        API["FastAPI Router"]
        Validator["Валидатор"]
        Generator["Генератор"]
        Factors["Модуль факторов"]
    end

    subgraph External["Внешние API"]
        Weather["Open-Meteo"]
        Moon["IPGeolocation"]
    end

    subgraph Data["Данные"]
        DB[(SQLite)]
    end

    UI -->|HTTP| API
    API --> Validator --> Generator --> Factors
    Factors --> Weather
    Factors --> Moon
    Factors --> DB
    Generator --> API --> UI
```

**Ключевые компоненты:**

- **Streamlit UI** — веб-интерфейс для ввода параметров и отображения результата.
- **FastAPI** — REST API, принимает запросы, валидирует через Pydantic, возвращает JSON.
- **Генератор** — выбирает шаблон из БД, запрашивает факторы, рассчитывает скоринг, формирует текст.
- **Модуль факторов** — получает контекстные данные: дата/время (локально), погода (Open-Meteo), фаза луны (IPGeolocation), случайная переменная.

## Математическая модель

Итоговый скоринг абсурдности $E$:

$$
E = \left( \sum_{i=1}^{k} w_i \cdot f_i(x) \right) \cdot (1 + \alpha) + \varepsilon
$$

Где:

- $k$ — количество активных факторов;
- $w_i$ — вес $i$-го фактора, $\sum w_i = 1$;
- $f_i(x)$ — нормализованное значение фактора, $f_i(x) \in [0, 1]$;
- $\alpha$ — уровень абсурдности из интерфейса, приведённый к $[0, 1]$;
- $\varepsilon \sim \mathcal{N}(0, \sigma^2)$ — случайная добавка.

**Факторы и веса:**

| Фактор | Вес $w_i$ | Источник |
| --- | --- | --- |
| День недели | 0.20 | `datetime.weekday()` |
| Время суток | 0.20 | `datetime.hour` |
| Погода | 0.25 | Open-Meteo API |
| Фаза луны | 0.15 | IPGeolocation API |
| Случайная | 0.20 | `random.random()` |

**Нормализация факторов:**

- **Фаза луны**: IPGeolocation возвращает `moon_illumination` в $[0, 1]$, используется напрямую.
- **Погода**: WMO-код (0–99) маппится на значение $[0, 1]$ через таблицу соответствия.
- **День недели**: $f_{\text{weekday}} = 1 - \frac{|W - 4|}{4}$, где $W \in \{0, \dots, 6\}$.

## Поток данных

```mermaid
sequenceDiagram
    participant User as Пользователь
    participant UI as Streamlit
    participant API as FastAPI
    participant Gen as Генератор
    participant Factors as Факторы
    participant Weather as Open-Meteo
    participant Moon as IPGeolocation
    participant DB as SQLite

    User->>UI: Ввод параметров
    UI->>API: POST /api/v1/generate
    API->>API: Валидация
    API->>Gen: Запрос генерации
    Gen->>DB: Выбор шаблона
    DB-->>Gen: Шаблон
    par Параллельный запрос факторов
        Gen->>Factors: Запрос факторов
        Factors->>Weather: GET /v1/forecast
        Weather-->>Factors: Погода
        Factors->>Moon: GET /astronomy
        Moon-->>Factors: Фаза луны
    end
    Factors-->>Gen: f_i(x)
    Gen->>Gen: Расчёт E
    Gen-->>API: Результат
    API-->>UI: HTTP 200
    UI-->>User: Отображение
```

## Отказоустойчивость

- **Таймауты**: 5 секунд на каждый запрос к внешнему API.
- **Fallback**: при недоступности API — дефолтное значение 0.5.
- **Кэширование**: результаты внешних запросов кэшируются на 1 час.
- **Логирование**: все отказы записываются с уровнем `WARNING`.

## Развёртывание

Запуск:

- `uvicorn backend.main:app` — API на порту 8000.
- `streamlit run frontend/app.py` — UI на порту 8501.

Переменные окружения (API-ключ IPGeolocation, координаты) задаются через `.env`.