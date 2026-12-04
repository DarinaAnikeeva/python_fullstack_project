
# Products and Users API

Полноценное Backend-приложение на FastAPI для управления продуктами и пользователями с JWT-аутентификацией, ролевым доступом, фоновыми задачами и полной контейнеризацией.

## 🚀 Технологии

- **Backend:** FastAPI, Python 3.12
- **База данных:** PostgreSQL 16 + SQLAlchemy 2.0
- **Миграции:** Alembic
- **Кеширование и очереди:** Redis 7 + Celery 5.4
- **Аутентификация:** JWT (python-jose), OAuth2 Password Flow
- **Безопасность:** Rate limiting (slowapi), RBAC, CORS
- **Контейнеризация:** Docker, Docker Compose
- **CI/CD:** GitHub Actions
- **Деплой:** Railway

## 📁 Структура проекта

```
py_project/
├── alembic/                    # Миграции базы данных
│   ├── versions/              # Файлы миграций
│   └── env.py
├── src/
│   ├── routers/               # API роутеры
│   │   ├── auth.py           # Аутентификация (регистрация, логин)
│   │   ├── users.py          # Управление пользователями
│   │   ├── products.py       # Управление продуктами
│   │   └── task.py           # Эндпоинты для задач
│   ├── models.py             # SQLAlchemy модели (User, Product, Order)
│   ├── schemas.py            # Pydantic схемы
│   ├── database.py           # Настройка подключения к БД
│   ├── security.py           # JWT, хеширование паролей
│   ├── role.py               # RBAC (ролевой доступ)
│   ├── celery_app.py         # Celery задачи
│   └── main.py               # Точка входа FastAPI
├── tests/                     # Тесты
│   └── test_api.py
├── .github/workflows/         # GitHub Actions CI
│   └── ci.yml
├── alembic.ini                # Конфигурация Alembic
├── docker-compose.yml         # Docker Compose конфигурация
├── Dockerfile                 # Dockerfile для приложения
├── .env.docker                # Переменные окружения для Docker
├── requirements.txt           # Зависимости Python
└── README.md
```

## 🔧 Установка и запуск

### Предварительные требования

- Docker и Docker Compose
- Python 3.12+ (для локальной разработки)

### Быстрый старт через Docker

1. **Клонируйте репозиторий:**
   ```bash
   git clone https://github.com/DarinaAnikeeva/python_fullstack_project
   cd py_project
   ```

2. **Создайте файл `.env`** (для локальной разработки):
   ```env
   POSTGRES_USER=postgres
   POSTGRES_PASSWORD=postgres
   POSTGRES_DB=py_project_db
   DATABASE_URL=postgresql://postgres:postgres@localhost:5432/py_project_db
   CELERY_BROKER_URL=redis://localhost:6379/0
   CELERY_RESULT_BACKEND=redis://localhost:6379/1
   JWT_ACCESS_SECRET=your_secret_key_here
   JWT_REFRESH_SECRET=your_refresh_secret_here
   ```

3. **Запустите все сервисы:**
   ```bash
   docker compose up --build
   ```

4. **Откройте API документацию:**
   
   Перейдите по адресу: http://localhost:8000/docs

### Локальная разработка (без Docker)

1. **Создайте виртуальное окружение:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate     # Windows
   ```

2. **Установите зависимости:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Запустите PostgreSQL и Redis** (через Docker или локально):
   ```bash
   docker compose up db redis -d
   ```

4. **Создайте базу данных:**
   ```bash
   docker exec -it postgres_db psql -U postgres -c "CREATE DATABASE py_project_db;"
   ```

5. **Примените миграции:**
   ```bash
   alembic upgrade head
   ```

6. **Запустите приложение:**
   ```bash
   uvicorn src.main:app --reload
   ```

7. **Запустите Celery worker** (в отдельном терминале):
   ```bash
   celery -A src.celery_app worker --loglevel=info
   ```

## 📡 API Endpoints

### Аутентификация

| Метод | Путь | Описание |
|-------|------|----------|
| POST | `/auth/register` | Регистрация нового пользователя |
| POST | `/auth/login` | Вход в систему (OAuth2 Password Flow) |

### Пользователи

| Метод | Путь | Описание | Доступ |
|-------|------|----------|--------|
| GET | `/users` | Список всех пользователей | Admin |
| GET | `/users/{user_id}` | Получить пользователя по ID | Admin |
| PUT | `/users/{user_id}` | Обновить пользователя | Admin |
| DELETE | `/users/{user_id}` | Удалить пользователя | Admin |

### Продукты

| Метод | Путь | Описание | Доступ |
|-------|------|----------|--------|
| GET | `/products` | Список продуктов | Public |
| GET | `/products/{product_id}` | Получить продукт по ID | Public |
| POST | `/products` | Создать продукт | Admin |
| DELETE | `/products/{product_id}` | Удалить продукт | Admin |

### Задачи

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/tasks/{task_id}` | Получить статус задачи |

## 🔐 Аутентификация и безопасность

### JWT Token

После успешного входа через `/auth/login` вы получите JWT токен:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

Используйте токен в заголовке запросов:

```
Authorization: Bearer <your_token>
```

### Ролевой доступ (RBAC)

- **User** — базовые права (просмотр продуктов, регистрация)
- **Admin** — полный доступ (управление пользователями, продуктами)

### Rate Limiting

Эндпоинт `/auth/login` защищён rate limiting: **5 запросов в минуту** с одного IP.

## 🗄 База данных

### Модели

- **User** — пользователи (email, пароль, роль)
- **Product** — продукты (название, цена, наличие)
- **Order** — заказы (связь User ↔ Product многие-ко-многим)

### Миграции

Создание новой миграции:

```bash
alembic revision --autogenerate -m "описание изменений"
```

Применение миграций:

```bash
alembic upgrade head
```

Откат последней миграции:

```bash
alembic downgrade -1
```

## 🧪 Тестирование

Запуск тестов:

```bash
pytest tests/ -v
```

Тесты используют SQLite и синхронное выполнение Celery задач (eager mode) для изоляции.

## 🐳 Docker Compose

Проект включает 4 сервиса:

| Сервис | Описание | Порт |
|--------|----------|------|
| `app` | FastAPI приложение | 8000 |
| `worker` | Celery worker для фоновых задач | - |
| `db` | PostgreSQL 16 | 5432 |
| `redis` | Redis 7 (брокер и кеш) | 6379 |

Запуск:

```bash
docker compose up --build
```

Остановка:

```bash
docker compose down
```

Остановка с удалением volumes:

```bash
docker compose down -v
```

## 🚀 Деплой

Приложение развёрнуто на **Railway** и доступно по адресу:

🔗 **https://pythonfullstackproject-production.up.railway.app/**

API Documentation: **https://pythonfullstackproject-production.up.railway.app/docs**

### Переменные окружения для деплоя

```env
DATABASE_URL=postgresql://postgres:password@host.railway.internal:5432/railway
CELERY_BROKER_URL=redis://redis.railway.internal:6379/0
CELERY_RESULT_BACKEND=redis://redis.railway.internal:6379/1
JWT_ACCESS_SECRET=your_production_secret
JWT_REFRESH_SECRET=your_production_refresh_secret
```

## 🔄 CI/CD

GitHub Actions автоматически запускает тесты при каждом push в ветку `main`.

Конфигурация: `.github/workflows/ci.yml`

Workflow включает:
- Установку зависимостей
- Запуск PostgreSQL и Redis как сервисов
- Выполнение pytest

## 📋 Фоновые задачи

Приложение использует **Celery** для выполнения фоновых задач:

- **send_welcome_email** — отправляется автоматически при регистрации нового пользователя

Статус задачи можно проверить через эндпоинт `/tasks/{task_id}`.

