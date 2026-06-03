# Tableau Dashboards — E-commerce Behavior

Два интерактивных дашборда в Tableau, построенных на основе единого набора данных
[data/cleaned.csv](data/cleaned.csv) — лог событий пользователей интернет-магазина косметики
за ноябрь 2019 года.

## Дашборды

### 1. KPI — [Dashboard_KPI.twbx](Dashboard_KPI.twbx)

Общая бизнес-сводка по выручке и продажам.

![KPI](screenshots/KPI.png)

- **KPI Revenue** — суммарная выручка за период (2 609 674)
- **Orders** — количество заказов (65 293)
- **Revenue Trend** — динамика выручки по дням месяца
- **Top Brands** — топ брендов по выручке (runail, grattol, irisk, …)
- **Top Categories** — топ категорий товаров по выручке

### 2. Funnel — [Dashboard_Funnel.twbx](Dashboard_Funnel.twbx)

Воронка конверсии от просмотра до покупки.

![Funnel](screenshots/Funnel.png)

- **Funnel** — число уникальных пользователей на каждом этапе
  (View → Cart → Purchase)
- **Conversions** — коэффициенты конверсии между этапами
  - Cart → purchase: 32,83 %
  - View → cart: 24,35 %
  - View → purchase: 8,00 %
- **Revenue Trend** — динамика выручки по дням месяца

## Данные

Источник: [data/cleaned.csv](data/cleaned.csv) — очищенный лог поведенческих событий.

| Поле | Описание |
|------|----------|
| `event_time` | Время события (UTC) |
| `event_type` | Тип события: `view`, `cart`, `remove_from_cart`, `purchase` |
| `product_id` | Идентификатор товара |
| `category_id` | Идентификатор категории |
| `category_code` | Код категории (напр. `appliances.environment.vacuum`) |
| `brand` | Бренд товара |
| `price` | Цена |
| `user_id` | Идентификатор пользователя |
| `user_session` | Идентификатор сессии |
| `date` | Дата события |
| `week` | Неделя (диапазон дат) |
| `month` | Месяц |

## Как открыть

1. Установите [Tableau Desktop](https://www.tableau.com/products/desktop) или
   бесплатный [Tableau Reader](https://www.tableau.com/products/reader).
2. Откройте нужный файл `.twbx` — данные уже упакованы внутри книги.
