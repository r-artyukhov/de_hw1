# Домашнее задание 1 по курсу DE (ИИ25)

Задание: https://github.com/boyar-vd/HSE_DE_2026/blob/main/hw/hw_1.md

## Архитектура

Источник API - подробное описание в пункте "Описание источника данных"
Целевая БД: ClickHouse

![architecture.jpg](image/architecture.jpg)

## Описание источника данных

- Тип источника: API
- Данные: справочная информация по Гарри Поттеру, соответствие представлено в таблице 
- URL: `https://potterapi-fedeperin.vercel.app/en`
- API публичный, ключ не нужен.

| Endpoint API  | Данные                               | Таблица в БД        |
|---------------|--------------------------------------|---------------------|
| `/books`      | Справочная информация по книгам | `potter.books`      |
| `/characters` | Персонажи                            | `potter.characters` |
| `/spells`     | Заклинания                           | `potter.spells`     |
| `/houses`     | Факультеты                           | `potter.houses`     |

## Пример запроса и ответа

Базовый URL задаётся через `POTTER_API_BASE_URL` в `.env`

Запрос первой страницы: `GET /en/books?max=2&page=1`

- Страницы нумеруются с единицы (page=0 также возвращает первую страницу); 
- `max` — размер страницы. 
- Выгрузка заканчивается на неполной/пустой странице либо ответе `404 {"error":"Invalid Params"}` после успешно прочитанных страниц. Другие HTTP-ошибки останавливают загрузку.

Пример ответа:

```json
{
  "number": 1,
  "title": "Harry Potter and the Sorcerer's Stone",
  "originalTitle": "Harry Potter and the Sorcerer's Stone",
  "releaseDate": "Jun 26, 1997",
  "description": "On his birthday, Harry Potter discovers...",
  "pages": 223,
  "cover": "https://raw.githubusercontent.com/fedeperin/potterapi/main/public/images/covers/1.png",
  "index": 0
}
```

## Схема данных

### Книги: potter.books

| Поле API | Тип JSON | Поле таблицы | Тип ClickHouse |
|---|---|---|---|
| number | integer | number | UInt16 |
| title | string | title | String |
| originalTitle | string | original_title | String |
| releaseDate | string | release_date | String |
| description | string | description | String |
| pages | integer | pages | UInt16 |
| cover | string | cover_url | String |

### Персонажи: potter.characters

| Поле API | Тип JSON | Поле таблицы | Тип ClickHouse |
|---|---|---|---|
| fullName | string | full_name | String |
| nickname | string | nickname | String |
| hogwartsHouse | string | hogwarts_house | String |
| interpretedBy | string | interpreted_by | String |
| children | array of strings | children | Array(String) |
| image | string | image | String |
| birthdate | string | birthdate | String |

### Заклинания: potter.spells

| Поле API | Тип JSON | Поле таблицы | Тип ClickHouse |
|---|---|---|---|
| spell | string | spell | String |
| use | string | use | String |

### Факультеты: potter.houses

| Поле API | Тип JSON | Поле таблицы | Тип ClickHouse |
|---|---|---|---|
| house | string | house | String |
| emoji | string | emoji | String |
| founder | string | founder | String |
| colors | array of strings | colors | Array(String) |
| animal | string | animal | String |

## Запуск с нуля

1. Клонируйте репозиторий и перейдите в папку:

   ```text
   git clone <URL-репозитория> de_hw1
   cd de_hw1
   ```

2. Создайте настройки:
   ```shell
   cp .env.example .env
   ```

- CLICKHOUSE_USER - имя пользователя для БД ClickHouse
- CLICKHOUSE_PASSWORD - пароль для БД ClickHouse
- POTTER_API_BASE_URL=https://potterapi-fedeperin.vercel.app/en
- API_PAGE_SIZE - Количество объектов при 1 запросе API (для пагинации)
- API_TIMEOUT - время таймаута (секунды)

3. Поднимите инфраструктуру:

   ```text
   docker compose up -d
   ```

4. Создайте окружение и установите зависимости.

   ```bash
   python3.12 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   .venv/bin/python -m jupyterlab
   ```

5. Откройте `notebooks/etl.ipynb` и запустите ячейки

## Результаты выполнения etl.ipynb (скриншоты последней ячейки)
![result_1.jpg](image/result_1.jpg)
![result_2.jpg](image/result_2.jpg)
