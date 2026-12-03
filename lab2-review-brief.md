# Lab 2 — Review Brief (state of the project as described by its author)

> Назначение документа: дать независимому агенту описание того, что **заявлено** как реализованное в лабораторной работе №2, чтобы он сверил это с реальным кодом и выдал оценку.
> Описание составлено по ходу работы и **может расходиться с кодом** (код вводился вручную по ходу диалога, часть файлов могла быть изменена или не создана). Не доверяй описанию: проверяй по файлам. Расхождения в обе стороны (заявлено, но нет в коде; есть в коде, но не описано) — это ценная часть отчёта.

---

## 0. Контекст

- Репозиторий: `C:\utm\lab2-microservices` (отдельный git-репозиторий, remote на GitHub).
- Тема: backend для управления задачами (task management) на микросервисах.
- Среда: Windows, PowerShell, Docker Desktop / Docker Compose, локальное окружение через **pixi** (`pixi.toml`, `pixi run pytest`). В Docker-образах зависимости ставятся из `requirements.txt` каждого сервиса.
- Язык и стек: Python 3.12, FastAPI, SQLAlchemy 2.x, httpx, pika (RabbitMQ), PyJWT, bcrypt, PostgreSQL 16, RabbitMQ 3 (management), SQLite.
- Требования преподавателя (из PDF-задания лабы; если файл доступен в репозитории или рядом — прочитай его и считай первоисточником):
  1. 5–6 бизнес-микросервисов;
  2. у каждого свой API, логика и конфигурация;
  3. REST и/или gRPC;
  4. минимум один асинхронный сценарий (RabbitMQ);
  5. база данных;
  6. JWT-аутентификация;
  7. OpenAPI-документация;
  8. README с описанием эндпоинтов и обоснованием выбора технологий;
  9. логирование с `request_id`;
  10. `/health` и `/ready`;
  11. обработка ошибок;
  12. docker-compose;
  13. тесты.

---

## 1. Заявленная структура репозитория

```
lab2-microservices/
├── docker-compose.yml
├── .env                  (реальный, в .gitignore; НЕ печатать значения)
├── .env.example          (ключи без значений)
├── .gitignore, .gitattributes
├── pixi.toml, pixi.lock
├── docs/                 (возможно, только .gitkeep)
├── tests/
│   ├── conftest.py
│   └── test_e2e.py       (8 сквозных тестов через gateway)
├── gateway/
│   ├── Dockerfile, requirements.txt
│   └── app/
│       ├── config.py, main.py
│       └── static/index.html      (веб-интерфейс на чистом JS)
└── services/
    ├── auth-service/          app/{config,db,models,schemas,security,routes,main}.py
    ├── user-service/          app/{config,db,models,schemas,deps,routes,main}.py
    ├── project-service/       app/{config,db,models,schemas,deps,routes,main}.py
    ├── task-service/          app/{config,db,models,schemas,deps,project_client,events,routes,main}.py
    └── notification-service/  app/{config,db,models,schemas,deps,consumer,routes,main}.py
```
У каждого сервиса: `Dockerfile` (python:3.12-slim, uvicorn на 0.0.0.0:8000), `requirements.txt`.

---

## 2. Заявленная архитектура

```
клиент → gateway:8000 ──(JWT, rate limit, X-User-*, X-Request-ID)──► auth / user / project / task / notification
task-service ──HTTP (sync)──► project-service /internal/projects/{id}/members/{uid}
task-service ──AMQP (async)─► RabbitMQ exchange "tasks" (topic) ─► queue "notifications" ─► notification-service
```

Принципы:
- Наружу открыт только gateway (порт 8000) и management UI RabbitMQ (15672). Порты остальных сервисов в compose **не проброшены**.
- Сервисы доверяют заголовкам `X-User-Id`, `X-User-Email`, которые ставит gateway; JWT сами не проверяют (кроме auth-service, который его выдаёт).
- Gateway проксирует только `/api/*`; `/internal/*` снаружи недоступен (ожидается 404).
- Межсервисные вызовы идут напрямую по именам сервисов в Docker-сети, не через gateway.
- У каждого сервиса своё хранилище (database per service), кроме того что Postgres один контейнер.

---

## 3. Заявленное поведение по сервисам

### gateway (`gateway/app/main.py`, `config.py`)
- Маршрутизация по префиксу (`ROUTES`): `/api/auth`, `/api/users`, `/api/projects`, `/api/tasks`, `/api/notifications` → соответствующие сервисы (URL из env `*_SERVICE_URL`).
- `PUBLIC_PATHS = {/api/auth/register, /api/auth/login}`; остальное требует `Authorization: Bearer <jwt>`.
- Проверка JWT (HS256, `JWT_SECRET`, проверка `exp`), 401 при ошибке/отсутствии токена (`Missing bearer token`).
- Rate limit: in-memory, скользящее окно, по IP, `RATE_LIMIT_PER_MINUTE` (по умолчанию 60) → 429.
- Удаляет входящие заголовки `x-user-*`, ставит свои `X-User-Id` (из `sub`), `X-User-Email`, `X-Request-ID`.
- Ошибки проксирования: 404 (нет маршрута), 502 (ошибка запроса к сервису), 504 (таймаут).
- JSON-логи с `request_id`.
- `/health`; `/ready` (заявлено: проверяет доступность auth-service `/health` — **проверь, проверяются ли остальные сервисы**).
- `GET /` → редирект на `/ui/`; `/ui/` раздаёт `static/index.html` через `StaticFiles` (заявлено в последних изменениях, **проверь, внесено ли в main.py**).

### auth-service
- `POST /api/auth/register` → 201, `409` при дубликате email, пароль хешируется **bcrypt** (с солью).
- `POST /api/auth/login` → 200 `{access_token, ...}`, `401` с обобщённым сообщением.
- Модель `User(id, email unique, password_hash, created_at)`. SQLite (`/app/data/auth.db`, volume `auth_data`).
- JWT: HS256, срок `JWT_EXPIRE_MINUTES`; **проверь, какие claims реально в payload** (`sub`, `email`, `exp`) — на них опираются gateway и UI.
- **Проверь:** какие поля возвращает register (тесты и UI предполагают `id`).
- `/health`, `/ready` (проверка БД).

### user-service
- `GET /api/users/me` (404 `Profile not set`), `PUT /api/users/me` (upsert), `GET /api/users/{user_id}`.
- Модель `Profile(user_id PK без автоинкремента, email, display_name, bio, created_at, updated_at)`. SQLite (`users_data`).
- Личность берётся из `X-User-Id`/`X-User-Email`; 401 без заголовка.

### project-service
- `POST /api/projects` (создатель становится `owner`), `GET /api/projects` (мои), `GET/PUT/DELETE /api/projects/{id}`, `GET/POST /api/projects/{id}/members`, `DELETE /api/projects/{id}/members/{user_id}`.
- Права: чтение — участник; изменение/удаление проекта, добавление/удаление участников — только `owner`. Чужой проект возвращает **404**, не 403.
- Внутренний `GET /internal/projects/{project_id}/members/{user_id}` → `{user_id, role}` или 404.
- Модели `Project`, `Member(project_id, user_id)` с составным PK. SQLite (`projects_data`).

### task-service
- `POST /api/tasks` (проверка членства автора и исполнителя через project-service; 404 если не участник проекта; 400 если исполнитель не участник), `GET /api/tasks?project_id=&status=`, `GET/PATCH/DELETE /api/tasks/{id}`.
- Статусы: `todo | in_progress | done` (валидация → 422). Удалять может автор задачи или `owner` проекта (иначе 403).
- Модель `Task(id, project_id, title, description, status, assignee_id, creator_id, created_at, updated_at)`. **PostgreSQL** (`DATABASE_URL=postgresql+psycopg://...`).
- Синхронный вызов `project_client.get_membership` с таймаутом 3 с: 503 при недоступности, 502 при неожиданном ответе; пробрасывает `X-Request-ID`.
- События в RabbitMQ (`events.publish`, exchange `tasks`, тип `topic`, durable, `delivery_mode=2`): `task.created`, `task.assigned`, `task.status_changed`. Ошибка публикации логируется и **не ломает запрос** (best-effort, без outbox).
- Логи с `request_id` в сообщениях.

### notification-service
- Фоновый поток-потребитель (`consumer.consume_forever`): объявляет exchange `tasks`, durable-очередь `notifications`, binding `task.*`, `basic_qos(prefetch_count=10)`, ручной `ack`; при ошибке обработки `nack(requeue=False)`; переподключение каждые 5 с.
- Правила: `task.assigned` → исполнителю (кроме актора); `task.status_changed` → исполнителю и автору (кроме актора); `task.created` игнорируется.
- API: `GET /api/notifications?unread_only=`, `POST /api/notifications/{id}/read` (чужое → 404).
- Модель `Notification(id, user_id, type, message, task_id, project_id, request_id, is_read, created_at)`. SQLite (`notifications_data`).
- `/ready` возвращает 503, пока потребитель не подключён к брокеру.

### Веб-интерфейс (`gateway/app/static/index.html`)
- Один HTML-файл, vanilla JS: регистрация/логин, проекты, участники, задачи (создание, смена статуса, удаление), уведомления (polling раз в 4 с). Токен в `localStorage`, id пользователя декодируется из payload JWT.

---

## 4. Заявленная инфраструктура (`docker-compose.yml`)

- Сервисы: `postgres` (16, healthcheck `pg_isready`, volume `postgres_data`, порт наружу не открыт), `rabbitmq` (3-management, порт 15672, healthcheck), `auth-service`, `user-service`, `project-service`, `task-service`, `notification-service`, `gateway` (порт 8000).
- Healthcheck у сервисов: `python -c "urllib.request.urlopen('http://localhost:8000/health')"`.
- `depends_on` с `condition: service_healthy` (gateway ждёт все сервисы; task-service ждёт postgres, rabbitmq, project-service; notification-service ждёт rabbitmq).
- Volumes: `postgres_data`, `auth_data`, `users_data`, `projects_data`, `notifications_data`.
- Секреты через `${VAR}` из `.env`: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `JWT_SECRET`.
- Заявлено: gateway получает `RATE_LIMIT_PER_MINUTE: ${RATE_LIMIT_PER_MINUTE:-60}`.

---

## 5. Заявленные тесты (`tests/`)

8 сквозных тестов через gateway (`httpx` к `http://localhost:8000`, переменная `GATEWAY_URL`), запуск `pixi run pytest -v` при поднятом стеке и `RATE_LIMIT_PER_MINUTE=1000`:
1. health/ready gateway; 2. защищённый маршрут без токена и с плохим токеном → 401; 3. дубликат регистрации 409, неверный пароль 401; 4. профиль (404 → PUT → GET); 5. подделка `X-User-Id` игнорируется; 6. `/internal/...` снаружи → 404; 7. права доступа к проекту и задачам, исполнитель не из проекта → 400; 8. асинхронная цепочка: создание/смена статуса задачи → уведомления у исполнителя, нет уведомлений у автора, отметка прочитанным.

**Результат прогона автору неизвестен. Прогони их и приложи вывод.**

---

## 6. Известные или подозреваемые проблемы (автор о них знает или подозревает)

1. **README не написан** (или неполный) — требование №8.
2. **OpenAPI-доступность:** Swagger генерируется FastAPI у каждого сервиса, но порты сервисов закрыты, а `/docs` gateway не показывает API сервисов (у него catch-all прокси).
3. **`request_id` в логах:** заявлено у gateway, task-service, notification-service; у auth/user/project формат лога, по-видимому, его не содержит.
4. Асинхронная цепочка и веб-интерфейс **не проверялись вручную до конца**.
5. Бизнес-сервисов ровно 5 (нижняя граница диапазона 5–6).
6. Возможные упрощения, которые стоит оценить: `Base.metadata.create_all` вместо миграций; in-memory rate limit по IP (за Docker NAT все клиенты могут выглядеть как один IP); публикация событий без outbox; отсутствие DLQ; пагинации; политики паролей; дефолтные значения секретов в `config.py` (например `dev-secret-change-me`); `/ready` gateway проверяет не все сервисы.

---

## 7. Задание для ревьюера

**Правила работы**
- Не изменяй файлы проекта, не делай коммиты и пуши. Только читай и запускай проверки.
- Не печатай значения из `.env` (секреты). Допустимо перечислить только имена ключей и убедиться, что `.env` в `.gitignore` и не в git-истории (`git log --all -- .env`, `git ls-files | findstr .env`).
- Сначала прочитай PDF с требованиями преподавателя (если он есть в репозитории или рядом), потом код.

**Что сделать**
1. Обойти дерево файлов и сверить его с разделом 1 (что отсутствует, что лишнее).
2. По каждому сервису сверить код с разделом 3 (эндпоинты, статус-коды, права, модели). Для каждого расхождения указать файл и строку.
3. Проверить `docker-compose.yml` против раздела 4: `docker compose config --quiet`, порты, healthcheck, `depends_on`, volumes, использование `.env`.
4. Если Docker доступен, запустить стек (`docker compose up -d --build`, `docker compose ps`) и тесты:
   ```powershell
   $env:RATE_LIMIT_PER_MINUTE = "1000"
   docker compose up -d gateway
   pixi run pytest -v
   ```
   Приложить вывод. При падении определить причину.
5. Проверить безопасность: хранение паролей, проверка `algorithms=[...]` в `jwt.decode`, срок токена, удаление `x-user-*` в gateway, недоступность `/internal` и портов сервисов снаружи, секреты в репозитории и истории, значения по умолчанию для секретов.
6. Проверить качество: единообразие обработки ошибок и кодов ответов, валидация входных данных, отсутствие утечки существования ресурсов, поведение при недоступных зависимостях (project-service, RabbitMQ, Postgres).
7. Оценить README и документацию (если есть) и доступность OpenAPI.

**Формат отчёта**
1. **Краткий вердикт** (3–5 строк) и оценка по шкале 1–10 с обоснованием.
2. **Таблица соответствия требованиям преподавателя** (13 пунктов из раздела 0): статус `Met / Partial / Missing`, доказательство (файл:строка или вывод команды), что исправить.
3. **Расхождения «описание ↔ код»** списком.
4. **Найденные баги и риски**, отсортированные по серьёзности (critical / major / minor), для каждого: где, чем грозит, как исправить.
5. **Результат запуска стека и тестов** (вывод).
6. **Топ-5 действий**, которые сильнее всего повысят оценку лабораторной (с оценкой трудозатрат).
7. Отдельно: что **не удалось проверить** и почему.
