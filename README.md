# Restic — меню ресторана с учётом запасов

Restic показывает, какие блюда можно добавить в корзину с учётом продуктов на складе. Если в нескольких рецептах есть общий ингредиент, выбор одного блюда может сделать другое недоступным.

**Python · Django · Microsoft SQL Server · pyodbc · SQLite**

[Логика каталога](DataLogicLair/goods_repository.py) · [Корзина](restic_site/main/cart.py) · [Шаблон меню](restic_site/main/templates/cart/catalog.html)

## Как корзина меняет меню

Допустим, на складе есть 500 г картофеля. На порцию гарнира уходит 150 г, на порцию запеканки — 250 г. Остальных продуктов достаточно.

| В корзине | Остаётся для новых блюд | Ещё один гарнир | Одна запеканка |
| --- | ---: | :---: | :---: |
| Пусто | 500 г | Да | Да |
| 1 гарнир | 350 г | Да | Да |
| 2 гарнира | 200 г | Да | Нет |

Метод `get_all_goods_catalog` суммирует расход каждого ингредиента для всех позиций корзины. Затем для каждого блюда он проверяет, хватит ли продуктов ещё на одну порцию. Если хотя бы одного ингредиента не хватает, шаблон каталога отключает кнопку «В корзину».

Расчёт учитывает выбор текущего пользователя. Само добавление в корзину не списывает продукты со склада.

## Что можно посмотреть

| Страница | Возможности |
| --- | --- |
| `/catalog` | Посмотреть блюда, цены и доступность блюд, выбрать количество порций. |
| `/detail` | Проверить содержимое корзины и общую стоимость, удалить отдельные позиции или очистить корзину. |
| `/products` | Посмотреть запасы продуктов и перейти к редактированию. |
| `/admin_panel` | Добавить продукт, указав количество, единицу измерения и стоимость. |

## Как устроено приложение

Когда пользователь открывает `/catalog`, Django загружает корзину из сессии и запрашивает состав блюд и остатки продуктов. По этим данным приложение определяет, для каких блюд показать активную кнопку «В корзину».

```mermaid
flowchart TD
    Browser["Браузер"] -->|"GET /catalog"| View["Django · представление catalog"]
    View --> Cart["Cart · корзина"]
    Cart --> Session[("SQLite · сессии Django")]
    View --> Repo["Goods_repository · проверка запасов"]
    Cart -->|"Запрос блюд по ID"| Repo
    Repo -->|"pyodbc"| DB[("SQL Server · меню, рецепты и запасы")]
    View -->|"Доступность блюд"| Page["HTML · catalog.html"]
```

- [Представления Django](restic_site/main/views.py) обрабатывают запросы и передают данные в HTML-шаблоны.
- [Cart](restic_site/main/cart.py) хранит количество порций и цены в сессии Django. Для расчёта стоимости используется `Decimal`.
- [DataLogicLair](DataLogicLair/) объединяет код доступа к блюдам, рецептам, продуктам и заказам. Приложение вызывает хранимые процедуры SQL Server через `pyodbc`.
- [Настройки Django](restic_site/restic_site/settings.py) используют SQLite для внутренних таблиц Django, включая сессии.

## ER-диаграмма базы данных

В SQL Server блюдо (`goods`) и продукт (`products`) связаны через рецепт (`goods_products`). В примере с картофелем у гарнира и запеканки один и тот же `product_id`, но разные значения `product_amount` — 150 и 250 г на порцию.

```mermaid
erDiagram
    customers ||--o{ customers_orders : "customer_id"
    orders ||--o{ customers_orders : "order_id"
    orders ||--o{ goods_order : "order_id"
    goods ||--o{ goods_order : "goods_id"
    goods ||--o{ goods_products : "goods_id"
    products ||--o{ goods_products : "product_id"

    customers {
        int id
        string customer_name
        number summ_money
    }
    orders {
        int id
    }
    goods {
        int id
        string name
    }
    products {
        int id
        string name
        number amount
    }
    customers_orders {
        int customer_id
        int order_id
    }
    goods_order {
        int order_id
        int goods_id
        int amount
    }
    goods_products {
        int goods_id
        int product_id
        number product_amount
    }
```

### Две порции гарнира в заказе

- `customers_orders` связывает заказ с клиентом.
- `goods_order.amount` хранит число порций блюда в заказе — 2.
- `goods_products.product_amount` задаёт расход продукта на порцию — 150 г картофеля.
- `products.amount` показывает запас на складе — 500 г. На заказ нужно 300 г, поэтому для других блюд остаётся 200 г.

Схема отражает связи и поля из [SQL-запроса](SQLQueryMAIN.sql#L1-L8). Типы данных и кратности связей указаны условно, поскольку в репозитории нет полного описания таблиц SQL Server.

## Локальный запуск

> [!IMPORTANT]
> Для работы каталога нужна отдельная база Microsoft SQL Server с таблицами и хранимыми процедурами. В репозитории нет полного сценария её развёртывания. Миграции Django создают только локальные таблицы. Файл [SQLQueryMAIN.sql](SQLQueryMAIN.sql) содержит в том числе команды удаления данных. Не запускай его целиком для инициализации базы.

### 1. Подготовка окружения

Проект создан с Django 4.1.7. Для локального запуска подойдёт Python 3.11. Создай виртуальное окружение в корне репозитория.

```bash
python -m venv .venv
```

Активируй окружение командой `.\.venv\Scripts\Activate.ps1` в PowerShell или `source .venv/bin/activate` в Bash.

```bash
python -m pip install Django==4.1.7 pyodbc
```

### 2. Подключение к базе данных

Установи системный ODBC-драйвер для SQL Server. В локальной копии [DataLogicLair/options.py](DataLogicLair/options.py) настрой `Options.connection_string` для тестовой базы. Не добавляй учётные данные в Git.

Сверь список процедур с перечнем в `Options`. В частности, для каталога нужны `getAllGoods` и `getNeededProductsAmountAndIdForGoodByGoodId`. Подключение должно работать до запуска команд Django, поскольку модуль представлений открывает соединение при импорте.

### 3. Запуск сайта

```bash
cd restic_site
python manage.py migrate
python manage.py runserver
```

Открой [каталог](http://127.0.0.1:8000/catalog) и добавь блюдо в корзину. Вернись в меню, чтобы увидеть, как изменится доступность других позиций.

## Границы прототипа

При подтверждении корзины приложение повторно проверяет запасы. Сохранение итогового заказа в этом обработчике пока не реализовано. Для работы веб-каталога запуск Telegram-бота не требуется.
