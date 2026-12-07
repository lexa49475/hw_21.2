# Домашнее задание 21.2

Прототипы страниц интернет-магазина на Bootstrap и простой сервер на Python.
Нужен Python 3.12+ и Poetry.
Сервер на любой GET-запрос возвращает страницу «Контакты», данные
POST-формы печатает в консоль.

## Запуск

```bash
poetry install
poetry run python main.py
```

Открыть <http://localhost:8080>.

## Страницы

- `html/index.html` — главная;
- `html/catalog.html` — каталог;
- `html/category.html` — категория;
- `html/contacts.html` — контакты.

## Проверка POST

```bash
curl -X POST -d "name=Иван&email=ivan@example.com&message=Привет" http://localhost:8080/
```
