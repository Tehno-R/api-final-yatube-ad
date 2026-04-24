# API для Yatube

REST API для социальной платформы Yatube. Проект позволяет получать публикации, комментарии, сообщества и подписки через HTTP API, а для защищённых операций использует JWT-аутентификацию.

## Что умеет проект

- выдаёт список постов, отдельных постов, групп и комментариев;
- позволяет авторизованным пользователям создавать, редактировать и удалять свои посты и комментарии;
- позволяет получать свои подписки и оформлять подписку на других пользователей;
- ограничивает запись для неаутентифицированных пользователей: им доступно только чтение.

## Стек

- Python 3
- Django 3.2
- Django REST Framework
- Simple JWT
- SQLite

## Установка

1. Клонируйте репозиторий и перейдите в его директорию.
2. Создайте и активируйте виртуальное окружение.
3. Установите зависимости:

```bash
pip install -r requirements.txt
```

4. Перейдите в директорию с проектом:

```bash
cd yatube_api
```

5. Выполните миграции:

```bash
python manage.py migrate
```

6. Запустите сервер разработки:

```bash
python manage.py runserver
```

Документация будет доступна по адресу `http://127.0.0.1:8000/redoc/`.

## Примеры запросов

Получение JWT-токена:

```http
POST /api/v1/jwt/create/
Content-Type: application/json

{
  "username": "TestUser",
  "password": "1234567"
}
```

Создание поста:

```http
POST /api/v1/posts/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "text": "Новый пост",
  "group": 1
}
```

Получение комментариев к посту:

```http
GET /api/v1/posts/1/comments/
```

Подписка на автора:

```http
POST /api/v1/follow/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "following": "TestUserAnother"
}
```
