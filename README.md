# Corporate IS — Lab 2

Лабораторная работа №2: **Git-workflow, модели со связями и REST API на Django REST Framework**.

Учебная мини-информационная система для учёта сотрудников отдела продаж. Интерфейс администратора — стандартная admin panel Django, данные хранятся в PostgreSQL в Docker, для обмена данными доступен REST API.

## Стек

- Python 3.15.2
- Django 6.1.4
- Django REST Framework 3.18.3
- PostgreSQL 16 (`postgres:16` в Docker)
- Docker Compose
- `psycopg2-binary` 2.9.13 — драйвер PostgreSQL для Python
- `python-dotenv` 1.2.4 — загрузка переменных окружения из `.env`
- Git и GitHub

## Что реализовано

- Django-проект `config` и приложение `employees`.
- Модель `Department`: уникальное название и необязательное описание.
- Модель `Employee`: `full_name`, `position`, `hired_at` и внешний ключ `department` на `Department` (`on_delete=models.PROTECT`, `related_name='employees'`).
- Обе модели зарегистрированы в admin panel. У сотрудников в списке видны ФИО, должность, отдел и дата приёма; есть фильтр по отделам и поиск. У отделов в списке видны название и описание, работает поиск по названию.
- PostgreSQL 16 описан в `docker-compose.yml` (сервис `db`, том `pgdata`). Django подключается к базе через переменные окружения из `.env`; `.env` в `.gitignore` и в репозиторий не попадает.
- REST API на DRF для сотрудников и отделов: `ModelViewSet`, `ModelSerializer`, `DefaultRouter`.
- Версии зависимостей зафиксированы в `requirements.txt`.

### Состояние локальной базы после проверки API

- Отделы: «Отдел продаж» (id 1), «Отдел маркетинга» (id 2).
- Сотрудники: Смирнова Анна Ивановна — Ведущий менеджер (id 1); Орлова Елена Павловна — Руководитель отдела продаж (id 3); Иванова Анна — Менеджер (id 4). Все привязаны к «Отделу продаж».
- Сотрудник id 2 (Козлов Дмитрий Сергеевич) удалён при проверке метода `DELETE`.

Данные хранятся в локальном Docker-томе и в Git не коммитятся.

## Git-workflow лабораторной

Изменения модели выполнялись не в `main`, а в feature-ветке:

- `main`: `348f1aa` — исходный проект лабораторной №1, затем `786d3ab` — squash-коммит PR №1.
- `feature/department-model`: `bfe4b2c` — модель `Department`, FK у `Employee`, admin и миграция `0002`.
- [Pull Request №1](https://github.com/kullerbiller23/corporate-is-lab2/pull/1) открыт из `feature/department-model` в `main` с описанием изменений и шагами проверки.
- Само-ревью: [комментарий к модели](https://github.com/kullerbiller23/corporate-is-lab2/pull/1#discussion_r4986425038) и [комментарий к админке](https://github.com/kullerbiller23/corporate-is-lab2/pull/1#discussion_r4986425042) — всего два inline-комментария code review.
- По замечаниям в ту же ветку добавлен отдельный коммит `4aaa0d4`: `department` стал обязательным, `on_delete` заменён на `PROTECT`, добавлена миграция `0003`, оформлен `DepartmentAdmin`, добавлены сортировка и verbose-name для `Department`.
- PR смёржен способом **Squash and merge**; ветка удалена и на GitHub, и локально. DRF-часть по методичке добавлена прямо в `main`.

## Структура проекта

```text
corporate-is-lab2/
├── config/                  # настройки и корневой URLconf Django-проекта
│   ├── asgi.py
│   ├── settings.py          # DATABASES из .env, INSTALLED_APPS с rest_framework
│   ├── urls.py              # admin/ и api/ → employees.urls
│   ├── wsgi.py
│   └── __init__.py
├── employees/
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   ├── 0002_department_employee_department.py
│   │   └── 0003_alter_department_options_alter_employee_department.py
│   ├── admin.py             # EmployeeAdmin и DepartmentAdmin
│   ├── models.py            # Department и Employee
│   ├── serializers.py       # DepartmentSerializer, EmployeeSerializer
│   ├── urls.py              # DefaultRouter: employees, departments
│   ├── views.py             # EmployeeViewSet, DepartmentViewSet
│   ├── apps.py
│   └── ...
├── .env.example             # образец переменных окружения (коммитится)
├── .gitignore
├── docker-compose.yml       # сервис PostgreSQL
├── manage.py
├── README.md
└── requirements.txt
```

## Требования для запуска

- Git;
- Docker Desktop с запущенным Docker Engine и Docker Compose v2;
- Python 3.12–3.15 (проект проверен на Python 3.15.2 и Django 6.1.4).

## Запуск

Команды ниже приведены для Windows PowerShell. В Linux/macOS используйте `python3` и `source venv/bin/activate`.

### 1. Клонировать репозиторий

```powershell
git clone https://github.com/kullerbiller23/corporate-is-lab2.git
cd corporate-is-lab2
```

### 2. Создать виртуальное окружение и установить зависимости

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Если PowerShell не разрешает запуск `Activate.ps1`, активация не обязательна — можно вызывать Python окружения напрямую:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 3. Создать файл с настройками подключения

```powershell
Copy-Item .env.example .env
```

В Linux/macOS: `cp .env.example .env`.

Файл `.env` содержит:

| Переменная | Значение | Назначение |
|---|---|---|
| `POSTGRES_DB` | `corporate_is` | имя базы данных |
| `POSTGRES_USER` | `corporate_is` | пользователь PostgreSQL |
| `POSTGRES_PASSWORD` | `corporate_is_password` | пароль (только для локальной учебной среды) |
| `POSTGRES_HOST` | `localhost` | адрес БД: Django запущен на хосте, PostgreSQL — в Docker |
| `POSTGRES_PORT` | `5432` | проброшенный порт PostgreSQL |

Эти значения совпадают с переменными сервиса `db` в `docker-compose.yml`. Файл `.env` в репозиторий не попадает.

### 4. Поднять PostgreSQL

```powershell
docker compose up -d
docker compose ps
docker compose exec db pg_isready -U corporate_is -d corporate_is
```

Первая команда также скачает образ `postgres:16`, если его ещё нет локально. Данные сохраняются в именованном Docker-томе `pgdata`, поэтому переживают остановку и пересоздание контейнера.

### 5. Применить миграции и создать администратора

```powershell
python manage.py migrate
python manage.py createsuperuser
```

Команда `createsuperuser` интерактивно запросит логин, e-mail и пароль. Эти данные в репозитории не хранятся. Если виртуальное окружение не активировано, используйте `.\venv\Scripts\python.exe` вместо `python`.

### 6. Запустить сервер разработки

```powershell
python manage.py runserver
```

Открыть в браузере:

- <http://127.0.0.1:8000/admin/> — административная панель;
- <http://127.0.0.1:8000/api/> — корневая страница API;
- <http://127.0.0.1:8000/api/employees/> — сотрудники в browsable API;
- <http://127.0.0.1:8000/api/departments/> — отделы в browsable API.

### Остановка

```powershell
docker compose down
```

Команда останавливает и удаляет контейнер, но сохраняет данные в томе `pgdata`. Полностью удалить локальную базу, включая сотрудников и суперпользователя:

```powershell
docker compose down -v
```

После этого для чистой базы снова выполните `python manage.py migrate` и `python manage.py createsuperuser`.

## REST API

Базовый адрес: `http://127.0.0.1:8000/api/`.

| Метод | URL | Действие |
|---|---|---|
| GET | `/api/employees/` | список сотрудников |
| POST | `/api/employees/` | создать сотрудника |
| GET | `/api/employees/<id>/` | один сотрудник |
| PUT / PATCH | `/api/employees/<id>/` | изменить сотрудника целиком / частично |
| DELETE | `/api/employees/<id>/` | удалить сотрудника |
| GET | `/api/departments/` | список отделов |
| POST | `/api/departments/` | создать отдел |
| GET | `/api/departments/<id>/` | один отдел |
| PUT / PATCH | `/api/departments/<id>/` | изменить отдел целиком / частично |
| DELETE | `/api/departments/<id>/` | удалить отдел |

Поля `EmployeeSerializer`: `id`, `full_name`, `position`, `hired_at` (дата в формате `YYYY-MM-DD`), `department` (id отдела). Поле `department` обязательно. Поля `DepartmentSerializer`: `id`, `name`, `description`.

### Примеры запросов

Важно: в Windows PowerShell используйте `curl.exe`, а не встроенный alias `curl`. В Linux/macOS — `curl`.

Получить список сотрудников:

```powershell
curl.exe http://127.0.0.1:8000/api/employees/
```

Получить сотрудника по id:

```powershell
curl.exe http://127.0.0.1:8000/api/employees/1/
```

Создать сотрудника через POST (JSON, отдел с id 1 — «Отдел продаж»):

```powershell
curl.exe -X POST http://127.0.0.1:8000/api/employees/ `
  -H "Content-Type: application/json" `
  -d '{"full_name": "Иванова Анна", "position": "Менеджер", "hired_at": "2026-09-15", "department": 1}'
```

В Linux/macOS то же самое одной строкой:

```bash
curl -X POST http://127.0.0.1:8000/api/employees/ \
  -H "Content-Type: application/json" \
  -d '{"full_name": "Иванова Анна", "position": "Менеджер", "hired_at": "2026-09-15", "department": 1}'
```

Частично обновить должность сотрудника:

```powershell
curl.exe -X PATCH http://127.0.0.1:8000/api/employees/1/ `
  -H "Content-Type: application/json" `
  -d '{"position": "Ведущий менеджер"}'
```

Удалить сотрудника:

```powershell
curl.exe -X DELETE http://127.0.0.1:8000/api/employees/2/
```

Создать отдел:

```powershell
curl.exe -X POST http://127.0.0.1:8000/api/departments/ `
  -H "Content-Type: application/json" `
  -d '{"name": "Отдел аналитики", "description": "Аналитика продаж"}'
```

Успешные ответы: список/получение/изменение — `200`, создание — `201`, удаление — `204`. Для отсутствующего объекта возвращается `404`. Если не передать обязательное поле `department` при создании сотрудника, API вернёт `400` с сообщением `This field is required.`

Открыть browsable API можно в браузере: форма внизу страницы позволяет выполнять запросы без `curl`. Аутентификация и права доступа к API в этой лабораторной не настраивались — это тема следующего блока курса.

### Проверка данных в PostgreSQL

```powershell
docker compose exec db psql -U corporate_is -d corporate_is -c "SELECT e.id, e.full_name, e.position, e.department_id, d.name AS department FROM employees_employee e JOIN employees_department d ON d.id = e.department_id ORDER BY e.id;"
docker compose exec db psql -U corporate_is -d corporate_is -c "SELECT id, name, description FROM employees_department ORDER BY id;"
```

## Модель данных

```python
class Department(models.Model):
    name = models.CharField(max_length=100, unique=True)
    description = models.TextField(blank=True)

    class Meta:
        ordering = ['name']
        verbose_name = 'отдел'
        verbose_name_plural = 'отделы'

    def __str__(self):
        return self.name


class Employee(models.Model):
    full_name = models.CharField(max_length=200)
    position = models.CharField(max_length=100)
    hired_at = models.DateField()
    department = models.ForeignKey(
        Department,
        on_delete=models.PROTECT,
        related_name='employees',
    )
```

| Модель | Поле | Тип Django | Смысл |
|---|---|---|---|
| `Department` | `name` | `CharField(max_length=100, unique=True)` | название отдела, не повторяется |
| `Department` | `description` | `TextField(blank=True)` | необязательное описание |
| `Employee` | `full_name` | `CharField(max_length=200)` | ФИО сотрудника |
| `Employee` | `position` | `CharField(max_length=100)` | должность |
| `Employee` | `hired_at` | `DateField` | дата приёма на работу |
| `Employee` | `department` | `ForeignKey(Department, ...)` | отдел сотрудника |

Связь «один отдел — много сотрудников»: `department.employees.all()`. Параметр `on_delete=models.PROTECT` не позволяет удалить отдел, пока в нём есть сотрудники. В первой версии ветки поле `department` было необязательным с `on_delete=SET_NULL`; по итогам self-review его сделали обязательным и заменили `on_delete` на `PROTECT` (миграция `0003`).

## Проверка API вручную (результаты)

- `GET /api/` — `200`, маршруты `employees` и `departments`.
- `GET /api/employees/` — `200`, список из 3 сотрудников.
- `GET /api/employees/1/` — `200`, Смирнова Анна Ивановна.
- `POST /api/employees/` — `201`, создана Иванова Анна с `department: 1`; запись появилась в admin panel и в PostgreSQL.
- `POST /api/employees/` без `department` — `400`.
- `PATCH /api/employees/1/` — `200`, должность изменена на «Ведущий менеджер».
- `DELETE /api/employees/2/` — `204`, повторный `GET` — `404`.
- `GET`, `POST`, `PATCH`, `DELETE` для `/api/departments/` и `/api/departments/<id>/` — успешные ответы `200`/`201`/`200`/`204`; после удаления объекта `GET` возвращает `404`.
- `python manage.py check` — ошибок нет; все три миграции приложения `employees` применены.

## Черновая идея мини-ИС для итогового проекта

**CRM отдела продаж.** Система помогает вести клиентов, сделки и работу менеджеров, а руководителю — видеть состояние продаж.

- **Клиенты:** название компании, ИНН, контактное лицо, телефон, e-mail.
- **Сотрудники:** модель `Employee` уже есть; сотрудник может быть менеджером или руководителем, закреплён за отделом.
- **Отделы:** модель `Department` уже есть.
- **Сделки:** клиент, ответственный менеджер, продукт или услуга, сумма, этап воронки продаж, дата создания и закрытия.
- **Взаимодействия и задачи:** клиент, ответственный сотрудник, срок, статус, комментарий о звонке или встрече.
- **Продукты и услуги:** название, цена, описание.

Основные связи: клиент — много сделок; сотрудник — много сделок; сделка — много взаимодействий. Роли: администратор, руководитель отдела продаж, менеджер. Следующие шаги: аутентификация и права доступа в DRF, отчёты и фильтры по продажам, отдельный интерфейс на React.
