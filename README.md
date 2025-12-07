# Django Samplesite Project

Проект для лабораторной работы по БД.

## Структура проекта

- `bboard/` - приложение для объявлений
- `samplesite/` - настройки проекта Django
- `manage.py` - утилита управления Django
- `db.sqlite3` - база данных (не коммитится)

## Установка

1. Клонировать репозиторий
2. Создать виртуальное окружение: `python -m venv venv`
3. Активировать: `source venv/bin/activate`
4. Установить зависимости: `pip install -r requirements.txt`
5. Выполнить миграции: `python manage.py migrate`
6. Запустить сервер: `python manage.py runserver`

## Приложение bboard

Модель `Bb` (объявление) с полями:
- title (заголовок)
- content (описание)
- price (цена)
- published (дата публикации)
