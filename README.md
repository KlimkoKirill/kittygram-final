# Kittygram репозиторий (практика 2 вроде)

Kittygram — приложение для публикации фотографий котиков с их именами, цветами и достижениями.
Проект упакован в Docker-контейнеры, а тестирование, сборка образов и уведомления настроены через GitHub Actions.

## Функции

- Регистрация и вход пользователей.
- Добавление, редактирование и удаление карточек котиков с фотографиями.
- Админ-панель Django (`/admin/`) и REST API (`/api/`).
- Автоматические проверки кода и тесты при каждом пуше.
- Автоматическая сборка образов и отправка их на Docker Hub при пуше в `main`.
- Уведомление в Telegram об успешном завершении workflow.

## Стек технологий

- Python 3.10, Django, Django REST framework, Gunicorn
- PostgreSQL 13
- React (фронтенд)
- Nginx (gateway)
- Docker, Docker Compose
- GitHub Actions, Docker Hub, ruff

## Структура проекта

```
kittygram_final
├── backend/                 # Django-приложение, Dockerfile
├── frontend/                # React-приложение, Dockerfile
├── nginx/                   # Dockerfile и nginx.conf для gateway
├── docker-compose.yml       # локальный запуск со сборкой образов
├── docker-compose.production.yml  # запуск на сервере из образов Docker Hub
├── .env.example             # шаблон переменных окружения
└── .github/workflows/main.yml
```

Контейнеры: `db`, `backend`, `frontend`, `gateway`. Тома: `pg_data`, `static`, `media`.

## Переменные окружения

Скопируйте шаблон и заполните его:

```bash
cp .env.example .env
```

| Переменная                          | Назначение                                          |
| --------------------------------------------- | ------------------------------------------------------------- |
| POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD | Доступ к PostgreSQL                                    |
| DB_HOST, DB_PORT                              | Адрес БД (в compose —`db`, `5432`)               |
| SECRET_KEY                                    | Секретный ключ Django                            |
| DEBUG                                         | `True` только для разработки             |
| ALLOWED_HOSTS                                 | Разрешённые хосты через запятую   |
| TIME_ZONE                                     | Часовой пояс, например `Europe/Helsinki` |
| DOCKER_USERNAME                               | Логин на Docker Hub (для production-compose)        |

## Запуск локально

```bash
docker compose up --build
```

Откройте:

- http://localhost:9000/ — сайт
- http://localhost:9000/admin/ — админка
- http://localhost:9000/api/ — API

Создать суперпользователя:

```bash
docker compose exec backend python manage.py createsuperuser
```

Остановить: `docker compose down` (добавьте `-v`, чтобы удалить тома с данными).

## Развёртывание на сервере

1. Установите Docker и Docker Compose, скопируйте на сервер `docker-compose.production.yml` и заполненный `.env`.
2. Запустите:
   ```bash
   docker compose -f docker-compose.production.yml pull
   docker compose -f docker-compose.production.yml up -d
   ```
3. В Nginx на хосте добавьте `server` с вашим доменом и `proxy_pass http://127.0.0.1:9000;`. В `location /` добавьте `proxy_set_header Host $http_host;`.

## CI/CD

Workflow `.github/workflows/main.yml`:

1. При пуше в любую ветку: проверка кода ruff, тесты бэкенда и фронтенда.
2. При пуше в `main`: сборка и публикация образов `kittygram_backend`, `kittygram_frontend`, `kittygram_gateway` на Docker Hub.
3. После успешной публикации — сообщение в Telegram.

Секреты репозитория (Settings → Secrets and variables → Actions):

- `DOCKER_USERNAME`, `DOCKER_PASSWORD` — логин и токен Docker Hub
- `TELEGRAM_TO` — ID чата
- `TELEGRAM_TOKEN` — токен бота от @BotFather

## Автор

Климушин Кирилл (БСБО-53-24)
