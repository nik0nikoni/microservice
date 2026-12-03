# Лабораторная работа 3. Docker и Kubernetes

Развёртывание микросервисного «менеджера задач» из лабораторной 2 в локальном кластере Kubernetes (Minikube).
Сценарий показа на защите с реальными выводами команд — в [docs/lab3-demo.md](docs/lab3-demo.md).

## 1. Описание проекта

Менеджер задач: пользователи регистрируются, создают проекты, добавляют участников, создают задачи
и назначают исполнителей; исполнитель получает уведомление. Приложение состоит из шести сервисов на
FastAPI и двух инфраструктурных компонентов:

| Компонент | Назначение | Хранилище |
|---|---|---|
| gateway | единая точка входа, проверка JWT, rate limit, проксирование `/api/*`, веб-интерфейс `/ui/` | — |
| auth-service | регистрация, вход, выдача JWT | SQLite |
| user-service | профили пользователей | SQLite |
| project-service | проекты и участники | SQLite |
| task-service | задачи, публикация событий в RabbitMQ | PostgreSQL |
| notification-service | читает события из RabbitMQ, хранит уведомления | SQLite |
| postgres | БД task-service | том PVC |
| rabbitmq | брокер сообщений | без тома (см. ограничения) |

В лабораторной 3 код приложений не менялся: добавлены оптимизированные Dockerfile и манифесты Kubernetes в папке `k8s/`.

## 2. Архитектура

```
             компьютер разработчика
   браузер / curl / pytest  ──►  localhost:8080
                                     │  kubectl port-forward
 ┌───────────────── Minikube, namespace taskmanager ─────────────────┐
 │                                   ▼                               │
 │                     Service gateway (NodePort :8000)              │
 │                                   │                               │
 │                           Pod gateway (1)                         │
 │      ┌──────────────┬────────────┼──────────────┬──────────────┐  │
 │      ▼              ▼            ▼              ▼              ▼  │
 │ auth-service   user-service  project-service task-service  notification-service
 │  Pod (1)        Pod (1)        Pod (1)      Pods (2) ──┐   Pod (1) │
 │  PVC auth-data  PVC users-data PVC projects-data │     │     ▲  PVC notifications-data
 │                                    ▲             │     │     │     │
 │                                    └─────────────┘     ▼     │     │
 │                          (проверка членства)  Service postgres  Service rabbitmq
 │                                                Pod postgres     Pod rabbitmq
 │                                                PVC postgres-data (без тома)
 └───────────────────────────────────────────────────────────────────┘
```

Как это работает в Kubernetes:

- Каждый сервис описан **Deployment** (сколько подов, какой образ, переменные, пробы, ресурсы) и **Service**
  (постоянное DNS-имя внутри кластера, например `http://task-service:8000`).
- Сервисы находят друг друга по имени Service — эти адреса лежат в ConfigMap `app-config`.
- gateway — единственный Service типа NodePort; остальные ClusterIP и снаружи недоступны.
- task-service публикует событие в RabbitMQ, notification-service его читает и сохраняет уведомление.
- Данные SQLite-сервисов и PostgreSQL лежат на **PersistentVolumeClaim** и переживают пересоздание пода.

### Объекты Kubernetes в проекте

| Объект | Имя | Файл | Зачем |
|---|---|---|---|
| Namespace | taskmanager | `k8s/namespace.yaml` | отдельное пространство имён для всего приложения |
| ConfigMap | app-config | `k8s/configmap.yaml` | несекретные настройки: адреса сервисов, лимит запросов |
| Secret | app-secrets | создаётся из `.env` (шаблон `k8s/secret.yaml.example`) | пароли и ключ JWT |
| Deployment + Service | postgres | `k8s/postgres/` | БД task-service |
| PVC | postgres-data (1Gi) | `k8s/postgres/pvc.yaml` | данные PostgreSQL |
| Deployment + Service | rabbitmq | `k8s/rabbitmq/` | брокер сообщений (порты 5672, 15672) |
| Deployment + Service + PVC | auth-service / auth-data | `k8s/auth/` | |
| Deployment + Service + PVC | user-service / users-data | `k8s/user/` | |
| Deployment + Service + PVC | project-service / projects-data | `k8s/project/` | |
| Deployment + Service | task-service (2 реплики) | `k8s/task/` | |
| Deployment + Service + PVC | notification-service / notifications-data | `k8s/notification/` | |
| Deployment + Service (NodePort) | gateway | `k8s/gateway/` | вход снаружи |

Итого: 1 Namespace, 1 ConfigMap, 1 Secret, 8 Deployment, 8 Service, 5 PVC. Helm, Kustomize, Ingress не используются.

## 3. Используемые технологии

| Технология | Версия (проверено) | Зачем |
|---|---|---|
| Docker Desktop | 28.5.1 | сборка образов; одинаковое окружение на любой машине; Minikube работает внутри Docker (driver=docker) |
| Kubernetes | сервер 1.37.0, kubectl 1.34.1 | оркестрация: перезапуск упавших контейнеров, масштабирование, сервис-дискавери, конфигурация и секреты |
| Minikube | 1.39.0 | одноузловой Kubernetes на ноутбуке — бесплатно, без облака, со встроенным StorageClass `standard` для PVC |
| Python 3.12 / FastAPI | | код сервисов из лабораторной 2 |
| PostgreSQL 16, RabbitMQ 3 | | БД task-service и брокер событий |

kubectl 1.34 при сервере 1.37 выдаёт предупреждение о разнице версий — на работу базовых команд это не влияет.

### Приёмы в Dockerfile

Все шесть Dockerfile устроены одинаково:

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
RUN useradd --system --uid 10001 --no-create-home appuser \
    && mkdir -p /app/data && chown -R appuser:appuser /app
COPY --chown=appuser:appuser app ./app
USER appuser
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Приём | Что даёт |
|---|---|
| `python:3.12-slim` | базовый образ без компиляторов и лишних пакетов: меньше размер и меньше уязвимостей. Итоговые образы 238–295 МБ |
| сначала `requirements.txt` и `pip install`, потом код | кэш слоёв: при изменении кода зависимости не переустанавливаются, пересборка занимает секунды |
| `PIP_NO_CACHE_DIR=1`, `PYTHONDONTWRITEBYTECODE=1` | в образ не попадают кэш pip и `.pyc`; `PYTHONUNBUFFERED=1` — логи сразу видны в `kubectl logs` |
| `useradd ... appuser` (uid 10001) и `USER appuser` | процесс работает не от root: при взломе приложения у злоумышленника нет прав root в контейнере |
| `.dockerignore` | в контекст сборки не попадают `.env`, `*.db`, `data/`, `.git`, `__pycache__`, `.venv`: секреты не утекают в образ, сборка быстрее |

## 4. Установка

1. **Docker Desktop** — установить и запустить (WSL2-бэкенд).
2. **kubectl** — `winget install Kubernetes.kubectl` (или бинарник с kubernetes.io), проверить `kubectl version --client`.
3. **Minikube** — `winget install Kubernetes.minikube`, проверить `minikube version`.

**Проблема с домашней папкой.** Имя пользователя Windows содержит кириллицу, а Minikube и kubectl по умолчанию
хранят данные в `C:\Users\<имя>\.minikube` и `C:\Users\<имя>\.kube`. С не-ASCII путём в профиле Minikube
работает ненадёжно, поэтому данные вынесены в папки с латинским путём через переменные окружения. Их нужно задавать **в каждом
новом окне PowerShell** (или один раз в системных переменных окружения):

```powershell
$env:KUBECONFIG    = "C:\utm\kube\config"   # где kubectl хранит адрес кластера и ключи
$env:MINIKUBE_HOME = "C:\utm\minikube"      # где Minikube хранит ВМ/контейнер и сертификаты
```

## 5. Запуск

Все команды — из корня репозитория `C:\utm\lab2-microservices`.

```powershell
# 1. Переменные окружения (см. раздел 4)
$env:KUBECONFIG = "C:\utm\kube\config"; $env:MINIKUBE_HOME = "C:\utm\minikube"

# 2. Кластер
minikube start --driver=docker
minikube status

# 3. Namespace и ConfigMap
kubectl apply -f k8s\namespace.yaml
kubectl apply -f k8s\configmap.yaml

# 4. Secret из файла .env (значения в Git не хранятся)
kubectl create secret generic app-secrets --from-env-file=.env -n taskmanager

# 5. Образы: собрать локально и загрузить в Minikube
docker build -t auth-service:1.0 services\auth-service
docker build -t user-service:1.0 services\user-service
docker build -t project-service:1.0 services\project-service
docker build -t task-service:1.0 services\task-service
docker build -t notification-service:1.0 services\notification-service
docker build -t gateway:1.0 gateway
foreach ($i in "auth-service","user-service","project-service","task-service","notification-service","gateway") { minikube image load "${i}:1.0" }
minikube image ls | Select-String ":1.0"

# 6. Все манифесты (рекурсивно по папке k8s; secret.yaml.example не применяется из-за расширения)
kubectl apply -R -f k8s\ -n taskmanager
kubectl get pods -n taskmanager -w        # ждать, пока все станут 1/1 Running (Ctrl+C)

# 7. Доступ к gateway (отдельное окно, держать открытым)
kubectl port-forward svc/gateway 8080:8000 -n taskmanager
```

Открыть в браузере: <http://localhost:8080/ui/> (веб-интерфейс), <http://localhost:8080/health>.

Порт 8080 выбран потому, что 8000 может занимать стек Docker Compose из лабораторной 2.
`.env` содержит лишний для Kubernetes ключ `RATE_LIMIT_PER_MINUTE` — он попадает в Secret, но манифесты его не используют
(лимит берётся из ConfigMap).

## 6. Configuration

| Переменная | Откуда | Кто использует |
|---|---|---|
| `AUTH_SERVICE_URL`, `USER_SERVICE_URL`, `PROJECT_SERVICE_URL`, `TASK_SERVICE_URL`, `NOTIFICATION_SERVICE_URL` | ConfigMap `app-config` (`http://<service>:8000`) | gateway; `PROJECT_SERVICE_URL` также task-service |
| `RATE_LIMIT_PER_MINUTE` | ConfigMap `app-config` (`"60"`) | gateway |
| `JWT_SECRET` | Secret `app-secrets` | auth-service, gateway |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Secret `app-secrets` | postgres, task-service |
| `RABBITMQ_USER`, `RABBITMQ_PASSWORD` | Secret `app-secrets` | rabbitmq (как `RABBITMQ_DEFAULT_USER/PASS`), task-service, notification-service |
| `DATABASE_URL` (SQLite) | `env.value` в манифесте, например `sqlite:////app/data/auth.db` | auth, user, project, notification |
| `DATABASE_URL` (PostgreSQL) | `env.value` в манифесте task-service: `postgresql+psycopg://$(POSTGRES_USER):$(POSTGRES_PASSWORD)@postgres:5432/$(POSTGRES_DB)` | task-service |
| `RABBITMQ_URL` | `env.value`: `amqp://$(RABBITMQ_USER):$(RABBITMQ_PASSWORD)@rabbitmq:5672/` | task-service, notification-service |
| `PGDATA` | `env.value` в манифесте postgres | postgres |

Значения берутся по **именам ключей** (`configMapKeyRef` / `secretKeyRef`), а не `envFrom`, — так в манифесте видно,
какая переменная откуда пришла. Запись `$(VAR)` Kubernetes подставляет сам, но только если `VAR` объявлена **выше** в
списке `env`, поэтому в task-service сначала идут переменные из Secret, потом строки подключения.

## 7. API

Все запросы — через gateway (`http://localhost:8080`). Кроме регистрации и входа нужен заголовок `Authorization: Bearer <token>`.
Маршруты `/internal/*` снаружи недоступны.

| Метод и путь | Что делает |
|---|---|
| `POST /api/auth/register` | регистрация `{email, password}` → 201 (409 — email занят) |
| `POST /api/auth/login` | вход → 200 `{access_token}` (401 — неверные данные) |
| `GET/PUT /api/users/me`, `GET /api/users/{id}` | профиль |
| `POST/GET /api/projects`, `GET/PUT/DELETE /api/projects/{id}` | проекты |
| `GET/POST /api/projects/{id}/members`, `DELETE /api/projects/{id}/members/{user_id}` | участники |
| `POST/GET /api/tasks`, `GET/PATCH/DELETE /api/tasks/{id}` | задачи |
| `GET /api/notifications`, `POST /api/notifications/{id}/read` | уведомления |
| `GET /health`, `GET /ready`, `GET /ui/` | проверки и веб-интерфейс |

## 8. Примеры использования

PowerShell (port-forward должен быть запущен):

```powershell
$B = "http://localhost:8080"
Invoke-RestMethod -Method Post "$B/api/auth/register" -ContentType "application/json" -Body '{"email":"me@example.com","password":"password123"}'
$t = (Invoke-RestMethod -Method Post "$B/api/auth/login" -ContentType "application/json" -Body '{"email":"me@example.com","password":"password123"}').access_token
$h = @{Authorization = "Bearer $t"}
$p = Invoke-RestMethod -Method Post "$B/api/projects" -Headers $h -ContentType "application/json" -Body '{"name":"Demo"}'
Invoke-RestMethod -Method Post "$B/api/tasks" -Headers $h -ContentType "application/json" -Body (@{project_id=$p.id; title="First task"} | ConvertTo-Json) | ConvertTo-Json -Compress
```

Полный сценарий с двумя пользователями и уведомлением — [docs/lab3-demo.md](docs/lab3-demo.md), раздел 3.

## 9. Тестирование

В `tests/` 8 сквозных тестов pytest, которые ходят через gateway. Адрес задаётся переменной `GATEWAY_URL`.

Тесты делают много запросов, а gateway пропускает 60 в минуту, поэтому на время тестов лимит поднимается:

```powershell
# поднять лимит и перезапустить gateway
kubectl patch configmap app-config -n taskmanager --type merge -p '{\"data\":{\"RATE_LIMIT_PER_MINUTE\":\"1000\"}}'
kubectl rollout restart deploy/gateway -n taskmanager
kubectl rollout status deploy/gateway -n taskmanager
# port-forward нужно перезапустить: старый был привязан к удалённому поду
kubectl port-forward svc/gateway 8080:8000 -n taskmanager      # в отдельном окне

$env:GATEWAY_URL = "http://localhost:8080"
pixi run pytest -v

# вернуть лимит из файла и снова перезапустить gateway (и port-forward)
kubectl apply -f k8s\configmap.yaml -n taskmanager
kubectl rollout restart deploy/gateway -n taskmanager
```

Pod читает переменные из ConfigMap только при старте, поэтому после изменения ConfigMap нужен `rollout restart`.

## 10. Результаты

Получено 04.12.2026.

**Проверка манифестов** без применения: `kubectl apply --dry-run=server -R -f k8s\ -n taskmanager` — все 23 объекта приняты сервером, ошибок нет.

**Все поды после `kubectl apply -R -f k8s\`** (ни одного перезапуска, т.к. Postgres и RabbitMQ уже были готовы):

```
NAME                                        READY   STATUS    RESTARTS   AGE
pod/auth-service-7c4d596587-k5twc           1/1     Running   0          15s
pod/gateway-ccff878dd-hcsd4                 1/1     Running   0          15s
pod/notification-service-5bf6694c45-gcb5c   1/1     Running   0          15s
pod/postgres-7854cb9f85-s9dgm               1/1     Running   0          10m
pod/project-service-57d784f8f6-nsvt9        1/1     Running   0          15s
pod/rabbitmq-7f68599fbc-5s84w               1/1     Running   0          2m55s
pod/task-service-668fcd8b64-fw76v           1/1     Running   0          14s
pod/task-service-668fcd8b64-xswqj           1/1     Running   0          14s
pod/user-service-f865585bb-2mn4r            1/1     Running   0          14s

NAME                           TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)              AGE
service/auth-service           ClusterIP   10.104.150.222   <none>        8000/TCP             15s
service/gateway                NodePort    10.96.108.123    <none>        8000:31041/TCP       15s
service/notification-service   ClusterIP   10.109.152.92    <none>        8000/TCP             15s
service/postgres               ClusterIP   10.97.154.213    <none>        5432/TCP             10m
service/project-service        ClusterIP   10.105.52.226    <none>        8000/TCP             15s
service/rabbitmq               ClusterIP   10.101.178.74    <none>        5672/TCP,15672/TCP   2m55s
service/task-service           ClusterIP   10.108.161.250   <none>        8000/TCP             14s
service/user-service           ClusterIP   10.109.177.89    <none>        8000/TCP             14s

NAME                                   READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/auth-service           1/1     1            1           15s
deployment.apps/gateway                1/1     1            1           15s
deployment.apps/notification-service   1/1     1            1           15s
deployment.apps/postgres               1/1     1            1           10m
deployment.apps/project-service        1/1     1            1           15s
deployment.apps/rabbitmq               1/1     1            1           2m55s
deployment.apps/task-service           2/2     2            2           14s
deployment.apps/user-service           1/1     1            1           14s

NAME                                       STATUS   CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/auth-data            Bound    256Mi      RWO            standard
persistentvolumeclaim/notifications-data   Bound    256Mi      RWO            standard
persistentvolumeclaim/postgres-data        Bound    1Gi        RWO            standard
persistentvolumeclaim/projects-data        Bound    256Mi      RWO            standard
persistentvolumeclaim/users-data           Bound    256Mi      RWO            standard
```

**Доступность через port-forward:** `/health` — 200, `/ready` — 200, `/ui/` — 200.

**Тесты против кластера:**

```
tests/test_e2e.py::test_gateway_health_and_ready PASSED                  [ 12%]
tests/test_e2e.py::test_protected_route_requires_token PASSED            [ 25%]
tests/test_e2e.py::test_register_login_errors PASSED                     [ 37%]
tests/test_e2e.py::test_profile_upsert_and_read PASSED                   [ 50%]
tests/test_e2e.py::test_gateway_ignores_spoofed_identity_header PASSED   [ 62%]
tests/test_e2e.py::test_internal_endpoints_not_exposed PASSED            [ 75%]
tests/test_e2e.py::test_project_and_task_access_control PASSED           [ 87%]
tests/test_e2e.py::test_task_events_create_notifications PASSED          [100%]
============================= 8 passed in 12.73s ==============================
```

**Демонстрации** (подробно в [docs/lab3-demo.md](docs/lab3-demo.md)):

- регистрация → вход → проект → участник → задача → у исполнителя появилось уведомление `task.assigned` (цепочка через RabbitMQ работает);
- `kubectl scale deployment task-service --replicas=3` — три пода `Running`, возврат к 2 — лишний под удалён;
- `kubectl delete pod` одного task-service — сразу создан новый под, через ~10 с он `1/1`;
- `kubectl delete pod` auth-service — новый под поднят, вход пользователем, зарегистрированным до удаления, вернул 200, повторная регистрация — 409: данные на PVC сохранились.

## 11. Выводы и ограничения

Приложение из шести сервисов, PostgreSQL и RabbitMQ развёрнуто в Minikube только базовыми объектами Kubernetes.
Все 8 сквозных тестов проходят против кластера; проверены масштабирование stateless-сервиса, самовосстановление
подов и сохранность данных на PVC.

### Почему у SQLite-сервисов 1 реплика и PVC

SQLite — это один файл. Две реплики либо получили бы разные файлы (у каждой своя копия данных), либо писали бы
в один файл с двух узлов — SQLite это не поддерживает. Поэтому auth, user, project, notification работают в одном
экземпляре, файл лежит на PVC (`/app/data`), а `strategy: Recreate` гарантирует, что старый под отпустит том до старта
нового (том `ReadWriteOnce`). `fsGroup: 10001` делает том доступным на запись пользователю `appuser`.

### Почему масштабируем task-service

task-service не хранит состояние в поде: данные в PostgreSQL, события в RabbitMQ. Любая реплика может обработать любой
запрос, Service распределяет запросы между ними. Поэтому replicas 2 и масштабирование до 3 безопасны. Возможная гонка
`create_all` при одновременном старте двух реплик на практике не проявилась (0 перезапусков).

### Пробы liveness и readiness

| | livenessProbe | readinessProbe |
|---|---|---|
| Вопрос | процесс жив? | готов принимать запросы? |
| Эндпоинт | `GET /health` | `GET /ready` |
| Что при провале (3 раза подряд) | kubelet **перезапускает** контейнер | под **убирается из Service**, но не перезапускается |
| Параметры | delay 15 с, period 10 с | delay 10 с, period 5 с |

Для RabbitMQ обе пробы — команда `rabbitmq-diagnostics -q ping` с `timeoutSeconds: 10`, так как команда работает дольше
стандартной 1 секунды и иначе пробы ложно падали бы.

### requests и limits

- `requests` (cpu 50m, memory 96Mi) — сколько ресурсов планировщик **резервирует** под под при выборе узла.
- `limits` (cpu 300m, memory 256Mi) — **потолок**: при превышении CPU процесс притормаживается, при превышении памяти контейнер убивается (OOMKilled) и перезапускается.
- У RabbitMQ лимиты больше (до 1 CPU, 768Mi) — Erlang-машине нужно больше памяти.

### Ограничения

- **RabbitMQ без тома.** При пересоздании пода очереди и непрочитанные сообщения теряются. Сервисы при подключении заново объявляют обменник и очередь, поэтому новые события продолжают ходить.
- **Rate limit хранится в памяти каждого пода gateway.** При нескольких репликах gateway лимит считался бы отдельно в каждой (фактически N×60). Поэтому gateway в одной реплике; для честного общего лимита нужно внешнее хранилище (например Redis). Кроме того, лимит считается по IP клиента, а через `kubectl port-forward` все запросы приходят в под с одного адреса — все пользователи делят один лимит 60 в минуту.
- **Secret — это base64, а не шифрование.** Любой с доступом к namespace прочитает значения. Защита — права доступа (RBAC), шифрование etcd или внешние хранилища секретов. В Git лежит только шаблон без значений, `k8s/secret.yaml` в `.gitignore`.
- **`kubectl port-forward` вместо Ingress.** Это инструмент отладки: работает, пока открыто окно, и привязан к одному поду (после перезапуска gateway его нужно запустить заново). В реальной системе использовали бы Ingress или LoadBalancer.
- SQLite-сервисы нельзя масштабировать (см. выше); для этого их нужно перевести на PostgreSQL.
- Образы загружаются в Minikube вручную (`minikube image load`), реестра образов нет.

## Краткие ответы на вопросы защиты

**Чем Docker отличается от виртуальной машины?** ВМ эмулирует целый компьютер со своим ядром ОС — тяжёлая, запускается
минутами. Контейнер — изолированный процесс, который использует ядро хоста: занимает мегабайты, стартует за секунды.
Изоляция у ВМ сильнее, у контейнера — легче и быстрее.

**Зачем нужен Kubernetes?** Чтобы управлять многими контейнерами автоматически: держать нужное число копий,
перезапускать упавшие, масштабировать, давать сервисам постоянные адреса, раздавать конфигурацию и секреты. Мы описываем
желаемое состояние в YAML, Kubernetes постоянно приводит к нему реальное.

**Что делает Deployment?** Описывает, какой образ запускать, сколько реплик, с какими переменными, пробами и ресурсами.
Через ReplicaSet следит, чтобы подов было ровно столько, сколько указано, и умеет обновлять их (rolling update или Recreate).

**Что делает Service?** Даёт группе подов (выбранных по метке `app: ...`) постоянное DNS-имя и IP и распределяет между
ними запросы. Поды пересоздаются с новыми IP, а имя `task-service` остаётся. ClusterIP — только внутри кластера, NodePort — ещё и снаружи через порт узла.

**Зачем ConfigMap и Secret?** Чтобы отделить настройки от образа: один и тот же образ работает в разных средах.
ConfigMap — для обычных настроек (адреса, лимиты), Secret — для паролей и ключей (отдельные права доступа, не печатаются в `describe`).

**Что происходит при удалении Pod?** ReplicaSet замечает, что подов меньше, чем нужно, и сразу создаёт новый (с новым именем
и IP). Пока новый под не прошёл readinessProbe, Service не шлёт на него запросы. Данные в файловой системе контейнера
теряются, данные на PVC — сохраняются (проверено на auth-service).

**Как Kubernetes понимает, что сервис работает?** По пробам: kubelet периодически вызывает `/health` (liveness) — если не
отвечает 3 раза, контейнер перезапускается; и `/ready` (readiness) — если не готов, под исключается из Service.
Видно в `kubectl describe pod` (строки Liveness/Readiness) и в столбце READY у `kubectl get pods`.
