# Corporate IS — Lab 3

Лабораторная работа №3: **Настройка Django — окружения, кастомный пользователь, логирование и отладка**.

Учебная мини-информационная система для учёта сотрудников отдела продаж: admin panel Django, PostgreSQL в Docker, REST API на DRF, настраиваемая конфигурация окружений и собственная модель пользователя.

## Стек

- Python 3.15.2
- Django 6.1.4
- Django REST Framework 3.18.3
- `django-environ` 0.14.0 — чтение и типизация переменных окружения
- PostgreSQL 16 (`postgres:16` в Docker), Docker Compose
- `psycopg2-binary` 2.9.13
- Git и GitHub

`python-dotenv` из лабораторной №1 больше не используется и удалён из зависимостей.

## Что реализовано

- Настройки разделены на пакет `config/settings/`: `base.py` (общее), `dev.py` (разработка), `prod.py` (продакшен).
- `SECRET_KEY`, `DATABASE_URL`, `ALLOWED_HOSTS`, `DB_CONN_MAX_AGE`, `CSRF_TRUSTED_ORIGINS` читаются из окружения. В репозитории только `.env.example`; `.env` в `.gitignore`.
- В `prod.py` включены HTTPS-редирект, secure-cookies, HSTS и `SECURE_PROXY_SSL_HEADER`; `python manage.py check --deploy --settings=config.settings.prod` проходит без предупреждений.
- Создано приложение `accounts` с моделью `User(AbstractUser)`: добавлены поля `phone` и `employee` (`OneToOneField` на `Employee`).
- `AUTH_USER_MODEL = 'accounts.User'`; пользователь зарегистрирован в admin через `UserAdmin(BaseUserAdmin)`.
- Стандартная таблица `auth_user` заменена на `accounts_user`; сотрудники и отделы восстановлены из fixture.
- Два пользователя привязаны к разным карточкам сотрудников; для обычного пользователя `manager` прав администратора нет.
- REST API для `employees` и `departments` из лабораторной №2 сохранён и работает.

## Структура проекта

```text
corporate-is-lab3/
├── config/
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py          # общие настройки, чтение .env через django-environ
│   │   ├── dev.py           # DEBUG=True, localhost/127.0.0.1, console email
│   │   └── prod.py          # DEBUG=False, ALLOWED_HOSTS и security-настройки
│   ├── asgi.py              # по умолчанию config.settings.prod
│   ├── wsgi.py              # по умолчанию config.settings.prod
│   ├── urls.py
│   └── __init__.py
├── accounts/                # кастомный пользователь
│   ├── migrations/0001_initial.py
│   ├── admin.py             # UserAdmin(BaseUserAdmin)
│   ├── models.py            # User(AbstractUser)
│   └── ...
├── employees/               # сотрудники, отделы, DRF API
│   ├── migrations/          # 0001, 0002, 0003
│   ├── admin.py
│   ├── models.py
│   ├── serializers.py
│   ├── urls.py
│   ├── views.py
│   └── ...
├── .env.example
├── .gitignore
├── docker-compose.yml
├── manage.py                # по умолчанию config.settings.dev
├── README.md
└── requirements.txt
```

## Настройки окружений

| Файл | Назначение | Отличия |
|---|---|---|
| `config/settings/base.py` | общая конфигурация | `DEBUG=False`, пустой `ALLOWED_HOSTS`, чтение `.env`, БД из `DATABASE_URL` |
| `config/settings/dev.py` | локальная разработка | `DEBUG=True`, `ALLOWED_HOSTS=['localhost','127.0.0.1']`, письма выводятся в консоль |
| `config/settings/prod.py` | продакшен | `DEBUG=False`, `ALLOWED_HOSTS` из окружения, HTTPS/HSTS/secure-cookies, `CSRF_TRUSTED_ORIGINS` |

Точки входа: `manage.py` использует `config.settings.dev`, а `config/wsgi.py` и `config/asgi.py` — `config.settings.prod`. Проверить prod-настройки без запуска сервера:

```powershell
python manage.py check --deploy --settings=config.settings.prod
```

Если переменная `ALLOWED_HOSTS` не задана, prod-настройки сразу падают с `ImproperlyConfigured: Set the ALLOWED_HOSTS environment variable`. Это ожидаемо: конфигурация должна быть полной до старта.

Особенность Django 6.1: стартовый шаблон содержит `MAILERS` с console-бэкендом. Этот dev-бэкенд вынесен в `dev.py`; в `base.py`/`prod.py` он не задан, поэтому `check --deploy` не выдаёт `mail.E001` и использует production-ready SMTP по умолчанию.

## Переменные окружения

Создать `.env` из образца:

```powershell
Copy-Item .env.example .env
```

| Переменная | Пример для локального запуска | Назначение |
|---|---|---|
| `SECRET_KEY` | длинная случайная строка | подпись сессий и CSRF; новый ключ сгенерирован, старый из истории Git скомпрометирован |
| `DATABASE_URL` | `postgres://corporate_is:corporate_is_password@localhost:5432/corporate_is` | строка подключения для `env.db()` |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` | список хостов для prod-настроек |
| `DB_CONN_MAX_AGE` | `60` | сколько секунд держать соединение с БД (по умолчанию 60) |
| `CSRF_TRUSTED_ORIGINS` | `http://localhost,http://127.0.0.1` | доверенные origins для CSRF (prod) |

Пример `.env.example` (в репозитории лежат только образцы, не реальные секреты):

```dotenv
SECRET_KEY=change-me
DATABASE_URL=postgres://user:password@host:5432/dbname
ALLOWED_HOSTS=example.com
DB_CONN_MAX_AGE=60
CSRF_TRUSTED_ORIGINS=https://example.com
```

Секретный ключ в `.env` можно заключить в одинарные кавычки: `django-environ` их снимает, а Docker Compose не пытается подставлять `$`-символы из значения. Реальный `.env` в Git не коммитится.

## Запуск

Команды для Windows PowerShell; в Linux/macOS используйте `python3` и `source venv/bin/activate`.

```powershell
git clone https://github.com/kullerbiller23/corporate-is-lab3.git
cd corporate-is-lab3
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
# заполнить .env своими значениями (см. таблицу выше)
docker compose up -d
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Открыть:

- <http://127.0.0.1:8000/admin/> — админка (интерфейс на русском);
- <http://127.0.0.1:8000/api/employees/> — API сотрудников;
- <http://127.0.0.1:8000/api/departments/> — API отделов.

Если PowerShell не разрешает `Activate.ps1`, используйте `.\venv\Scripts\python.exe` вместо `python`.

### Важно про пересоздание базы

Переход на кастомного пользователя выполнялся на учебной базе так:

```powershell
# перед этим сотрудники и отделы выгружены ВНЕ репозитория:
python manage.py dumpdata employees --indent 2 -o ../employees_backup.json

# затем база удалена и собрана заново:
docker compose down -v
docker compose up -d
python manage.py migrate
python manage.py loaddata ../employees_backup.json
python manage.py createsuperuser
```

`docker compose down -v` удаляет volume с данными **только этого проекта** (lab3). В продакшене так делать нельзя.

### Почему переход на кастомного пользователя потребовал пересоздать базу

Django выбирает модель пользователя по `AUTH_USER_MODEL` ещё при выполнении самых первых миграций. Миграция `admin.0001_initial` зависит от миграции модели пользователя. В старой базе уже была применена `admin.0001_initial`, которая ссылалась на стандартную таблицу `auth_user`. Когда мы добавили `accounts.User` и её миграцию `accounts.0001_initial`, граф миграций изменился: теперь `admin.0001_initial` должна выполняться после `accounts.0001_initial`. Получилось противоречие: зависимость числится ещё не применённой, а зависящая от неё миграция уже применена. Django выдаёт:

```text
django.db.migrations.exceptions.InconsistentMigrationHistory: Migration admin.0001_initial is applied before its dependency accounts.0001_initial on database 'default'.
```

История миграций уже записана в базе, и автоматически «переиграть» её нельзя: таблицы `auth_user`, `django_admin_log`, `django_content_type` и другие связаны со старой моделью пользователя. В реальном проекте с данными понадобилась бы ручная миграция данных и правка истории. Поэтому официально рекомендуют заводить собственную модель пользователя в самом начале проекта, до первых миграций. В учебной лабораторной мы удалили volume, применили миграции с нуля, восстановили отделы и сотрудников из fixture (файл хранился вне репозитория) и создали суперпользователя заново.

## Кастомный пользователь

```python
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    phone = models.CharField('Телефон', max_length=20, blank=True)
    employee = models.OneToOneField(
        'employees.Employee',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='user',
        verbose_name='Карточка сотрудника',
    )
```

- `accounts_user` — новая таблица пользователей; `auth_user` в базе отсутствует.
- Таблицы `auth_group` и `auth_permission` остались: группы и права по-прежнему из встроенного `auth`.
- Обратная связь: `employee.user`; связь «пользователь → карточка сотрудника → отдел»: `user.employee.department`.
- В admin зарегистрирован `UserAdmin(BaseUserAdmin)` с дополнительным блоком «Корпоративные данные» (`phone`, `employee`) и списком `username`, `last_name`, `first_name`, `employee`, `is_staff`.

### Локальные учётные записи после выполнения

| Логин | Права | Телефон | Сотрудник |
|---|---|---|---|
| `admin` | суперпользователь, staff | `+7 (383) 555-01-01` | Орлова Елена Павловна |
| `manager` | обычный пользователь, без staff/superuser | `+7 (383) 555-01-02` | Смирнова Анна Ивановна |

Пароли локальных учётных записей в репозитории не хранятся.

Проверка связи с обеих сторон:

```python
from django.contrib.auth import get_user_model
User = get_user_model()
u = User.objects.get(username='admin')
u.phone, u.employee, u.employee.department
from employees.models import Employee
Employee.objects.filter(user__isnull=False)
```

## Модель данных employees

| Модель | Поле | Тип Django | Смысл |
|---|---|---|---|
| `Department` | `name` | `CharField(max_length=100, unique=True)` | название отдела |
| `Department` | `description` | `TextField(blank=True)` | описание |
| `Employee` | `full_name` | `CharField(max_length=200)` | ФИО |
| `Employee` | `position` | `CharField(max_length=100)` | должность |
| `Employee` | `hired_at` | `DateField` | дата приёма |
| `Employee` | `department` | `ForeignKey(Department, on_delete=PROTECT, related_name='employees')` | отдел, поле обязательно |

`Department` имеет `ordering=['name']` и русские `verbose_name`. В локальной базе после восстановления: 3 сотрудника (id 1, 3, 4), 2 отдела (id 1 «Отдел продаж», id 2 «Отдел маркетинга»).

## REST API

Базовый адрес: `http://127.0.0.1:8000/api/`.

| Метод | URL | Действие |
|---|---|---|
| GET | `/api/employees/` | список сотрудников |
| POST | `/api/employees/` | создать сотрудника |
| GET / PUT / PATCH / DELETE | `/api/employees/<id>/` | получение, изменение, удаление |
| GET | `/api/departments/` | список отделов |
| POST | `/api/departments/` | создать отдел |
| GET / PUT / PATCH / DELETE | `/api/departments/<id>/` | получение, изменение, удаление |

`EmployeeSerializer` содержит `id`, `full_name`, `position`, `hired_at`, `department`. Поле `department` обязательно. `DepartmentSerializer` содержит `id`, `name`, `description`. Реализованы `ModelViewSet` и `DefaultRouter`; в браузере доступен browsable API.

Примеры запросов:

```powershell
curl.exe http://127.0.0.1:8000/api/employees/
curl.exe http://127.0.0.1:8000/api/employees/1/

curl.exe -X POST http://127.0.0.1:8000/api/employees/ `
  -H "Content-Type: application/json" `
  -d '{"full_name": "Иванова Анна", "position": "Менеджер", "hired_at": "2026-09-15", "department": 1}'

curl.exe -X PATCH http://127.0.0.1:8000/api/employees/1/ `
  -H "Content-Type: application/json" `
  -d '{"position": "Ведущий менеджер"}'

curl.exe -X DELETE http://127.0.0.1:8000/api/employees/2/

curl.exe -X POST http://127.0.0.1:8000/api/departments/ `
  -H "Content-Type: application/json" `
  -d '{"name": "Отдел аналитики", "description": "Аналитика продаж"}'
```

Успешные ответы: `200` — чтение/изменение, `201` — создание, `204` — удаление; `404` — объект не найден, `400` — ошибка валидации. Аутентификация и права в API в этой лабораторной не настраивались (это следующий блок курса).

Проверка таблиц PostgreSQL:

```powershell
docker compose exec db psql -U corporate_is -d corporate_is -c "\dt"
docker compose exec db psql -U corporate_is -d corporate_is -c "SELECT id, username, phone, employee_id, is_staff, is_superuser FROM accounts_user ORDER BY id;"
```

## Остановка

```powershell
docker compose down
```

Останавливает контейнер, сохраняя данные в volume `pgdata`. `docker compose down -v` удаляет и данные (использовано при пересоздании базы под кастомного пользователя).

## Git-workflow лабораторной

Каждая часть лабораторной выполняется в отдельной feature-ветке и вливается в `main` через Pull Request со squash-merge:

- `feature/settings-split` → PR №1: разделение настроек на `base/dev/prod`, переменные окружения, `django-environ`, security-настройки prod.
- `feature/custom-user` → PR №2: приложение `accounts`, модель `User`, `AUTH_USER_MODEL`, admin, пересоздание базы, восстановление fixture.
- `feature/logging` → PR №3: логирование, debug toolbar, исправление N+1.
