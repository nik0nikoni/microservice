# Лабораторная 3 — сценарий демонстрации на защите

Все выводы ниже реально получены 04.12.2026 на Minikube (driver=docker), namespace `taskmanager`.
Имена подов и IP при следующем запуске будут другими — это нормально.

## 0. Подготовка (новое окно PowerShell)

```powershell
$env:KUBECONFIG = "C:\utm\kube\config"
$env:MINIKUBE_HOME = "C:\utm\minikube"
minikube status                      # host/kubelet/apiserver: Running
kubectl apply -R -f k8s\ -n taskmanager
```

Во **втором** окне PowerShell (держать открытым всю демонстрацию):

```powershell
$env:KUBECONFIG = "C:\utm\kube\config"
kubectl port-forward svc/gateway 8080:8000 -n taskmanager
```

> Пояснение: port-forward пробрасывает порт 8080 компьютера на Service gateway. Порт 8000 может быть занят Docker Compose.
> Port-forward привязывается к конкретному поду: после `rollout restart deploy/gateway` его нужно перезапустить.

---

## 1. Что запущено в кластере

```powershell
kubectl get pods -n taskmanager
kubectl get services -n taskmanager
kubectl get deployments -n taskmanager
```

Ожидаемо: все поды `1/1 Running`, у task-service два пода, gateway — `NodePort`, остальные Service — `ClusterIP`.

```
NAME                                    READY   STATUS    RESTARTS   AGE
auth-service-7c4d596587-k5twc           1/1     Running   0          106s
gateway-5cdd8b64c9-jvqqf                1/1     Running   0          32s
notification-service-5bf6694c45-gcb5c   1/1     Running   0          106s
postgres-7854cb9f85-s9dgm               1/1     Running   0          11m
project-service-57d784f8f6-nsvt9        1/1     Running   0          106s
rabbitmq-7f68599fbc-5s84w               1/1     Running   0          4m26s
task-service-668fcd8b64-fw76v           1/1     Running   0          105s
task-service-668fcd8b64-xswqj           1/1     Running   0          105s
user-service-f865585bb-2mn4r            1/1     Running   0          105s

NAME                   TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)              AGE
auth-service           ClusterIP   10.104.150.222   <none>        8000/TCP             106s
gateway                NodePort    10.96.108.123    <none>        8000:31041/TCP       106s
notification-service   ClusterIP   10.109.152.92    <none>        8000/TCP             106s
postgres               ClusterIP   10.97.154.213    <none>        5432/TCP             11m
project-service        ClusterIP   10.105.52.226    <none>        8000/TCP             106s
rabbitmq               ClusterIP   10.101.178.74    <none>        5672/TCP,15672/TCP   4m26s
task-service           ClusterIP   10.108.161.250   <none>        8000/TCP             105s
user-service           ClusterIP   10.109.177.89    <none>        8000/TCP             105s

NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
auth-service           1/1     1            1           106s
gateway                1/1     1            1           106s
notification-service   1/1     1            1           106s
postgres               1/1     1            1           11m
project-service        1/1     1            1           106s
rabbitmq               1/1     1            1           4m26s
task-service           2/2     2            2           105s
user-service           1/1     1            1           105s
```

Пояснение: Deployment описывает желаемое число подов, Service даёт им постоянное имя и IP внутри кластера.

## 2. Логи пода

```powershell
kubectl get pods -n taskmanager -l app=task-service
kubectl logs <имя-пода-task-service> -n taskmanager --tail 20
```

Ожидаемо: строки uvicorn с запросами `GET /health` и `GET /ready` со статусом 200.

```
INFO:     10.244.0.1:55358 - "GET /ready HTTP/1.1" 200 OK
INFO:     10.244.0.1:55378 - "GET /health HTTP/1.1" 200 OK
...
```

Пояснение: эти запросы — пробы, которыми kubelet периодически проверяет контейнер.

## 3. Работа API через gateway

Проверка доступности (ожидаем 200 на все три):

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:8080/health
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:8080/ready
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:8080/ui/
```

Сценарий (PowerShell, `Invoke-RestMethod`):

```powershell
$B = "http://localhost:8080"
$n = Get-Random
# 1) регистрация двух пользователей -> 201, ответ {"id":..,"email":..}
$owner  = Invoke-RestMethod -Method Post "$B/api/auth/register" -ContentType "application/json" -Body (@{email="owner$n@example.com";  password="password123"} | ConvertTo-Json)
$worker = Invoke-RestMethod -Method Post "$B/api/auth/register" -ContentType "application/json" -Body (@{email="worker$n@example.com"; password="password123"} | ConvertTo-Json)
# 2) вход -> 200, access_token (JWT)
$t1 = (Invoke-RestMethod -Method Post "$B/api/auth/login" -ContentType "application/json" -Body (@{email="owner$n@example.com";  password="password123"} | ConvertTo-Json)).access_token
$t2 = (Invoke-RestMethod -Method Post "$B/api/auth/login" -ContentType "application/json" -Body (@{email="worker$n@example.com"; password="password123"} | ConvertTo-Json)).access_token
$h1 = @{Authorization = "Bearer $t1"}; $h2 = @{Authorization = "Bearer $t2"}
# 3) проект -> 201; добавить второго пользователя в участники -> 201
$p = Invoke-RestMethod -Method Post "$B/api/projects" -Headers $h1 -ContentType "application/json" -Body '{"name":"K8s demo"}'
Invoke-RestMethod -Method Post "$B/api/projects/$($p.id)/members" -Headers $h1 -ContentType "application/json" -Body (@{user_id=$worker.id} | ConvertTo-Json) | ConvertTo-Json -Compress
# 4) задача с исполнителем worker -> 201
Invoke-RestMethod -Method Post "$B/api/tasks" -Headers $h1 -ContentType "application/json" -Body (@{project_id=$p.id; title="Deploy to k8s"; assignee_id=$worker.id} | ConvertTo-Json) | ConvertTo-Json -Compress
# 5) через 1-2 секунды у worker появляется уведомление task.assigned
Start-Sleep 2; Invoke-RestMethod "$B/api/notifications" -Headers $h2 | ConvertTo-Json -Compress
```

Без `ConvertTo-Json` PowerShell печатает разные объекты одной таблицей и часть полей пропадает.

Реальный результат (выполнялось через curl; PowerShell-вариант выше тоже проверен и дал те же ответы):

```
POST /api/auth/register  -> {"id":9,"email":"owner14581@example.com"}   [HTTP 201]
POST /api/auth/register  -> {"id":10,"email":"worker14581@example.com"} [HTTP 201]
POST /api/auth/login     -> access_token для обоих                      [HTTP 200]
POST /api/projects       -> {"id":3,"name":"K8s demo","description":null,"owner_id":9}
POST /api/projects/3/members -> {"user_id":10,"role":"member"}          [HTTP 201]
POST /api/tasks          -> {"id":3,"project_id":3,"title":"Deploy to k8s","description":null,"status":"todo","assignee_id":10,"creator_id":9} [HTTP 201]
GET  /api/notifications (worker) ->
[{"id":3,"type":"task.assigned","message":"You were assigned to task 'Deploy to k8s'","task_id":3,"project_id":3,"is_read":false,"created_at":"2026-12-03T22:31:13.375256"}] [HTTP 200]
```

Пояснение: запрос идёт gateway → task-service → событие в RabbitMQ → notification-service, и всё это по DNS-именам Service внутри кластера.

## 4. Масштабирование

```powershell
kubectl scale deployment task-service --replicas=3 -n taskmanager
kubectl get pods -n taskmanager -l app=task-service
```

Ожидаемо: три пода task-service.

```
task-service-668fcd8b64-fr65m   1/1     Running   0          11s
task-service-668fcd8b64-fw76v   1/1     Running   0          2m19s
task-service-668fcd8b64-xswqj   1/1     Running   0          2m19s
```

```powershell
kubectl scale deployment task-service --replicas=2 -n taskmanager
kubectl get pods -n taskmanager -l app=task-service
```

Ожидаемо: снова два пода (лишний удалён).

Пояснение: task-service хранит данные в PostgreSQL, а не в поде, поэтому его реплики взаимозаменяемы; Service делит запросы между ними.

## 5. Самовосстановление

### 5.1 task-service

```powershell
kubectl delete pod <имя-одного-пода-task-service> -n taskmanager
kubectl get pods -n taskmanager -l app=task-service
```

Ожидаемо: сразу появляется новый под с другим именем (сначала `0/1`, через ~10 с `1/1`).

```
pod "task-service-668fcd8b64-fw76v" deleted from taskmanager namespace
task-service-668fcd8b64-96qs4   0/1     Running   0          1s
task-service-668fcd8b64-xswqj   1/1     Running   0          2m26s
... через 10 секунд:
task-service-668fcd8b64-96qs4   1/1     Running   0          11s
```

Пояснение: ReplicaSet видит 1 под вместо 2 и создаёт недостающий; `0/1` — пока readinessProbe не прошла.

### 5.2 auth-service (данные на PVC)

```powershell
kubectl delete pod <имя-пода-auth-service> -n taskmanager
kubectl rollout status deploy/auth-service -n taskmanager
# логин пользователем, зарегистрированным ДО удаления пода
Invoke-RestMethod -Method Post "$B/api/auth/login" -ContentType "application/json" -Body (@{email="owner$n@example.com"; password="password123"} | ConvertTo-Json)
```

Ожидаемо: новый под, логин возвращает 200 и токен; повторная регистрация того же email — 409.

```
pod "auth-service-7c4d596587-k5twc" deleted from taskmanager namespace
auth-service-7c4d596587-bqmgd   1/1     Running   0          11s
POST /api/auth/login (owner14581)  [HTTP 200]
POST /api/auth/register (owner14581) {"detail":"Email already registered"} [HTTP 409]
```

Пояснение: файл `/app/data/auth.db` лежит на PersistentVolumeClaim `auth-data`, который живёт отдельно от пода.

## 6. Как Kubernetes проверяет здоровье

```powershell
kubectl describe pod -l app=auth-service -n taskmanager
```

Ожидаемые строки:

```
    Limits:
      cpu:     300m
      memory:  256Mi
    Requests:
      cpu:      50m
      memory:   96Mi
    Liveness:   http-get http://:8000/health delay=15s timeout=1s period=10s #success=1 #failure=3
    Readiness:  http-get http://:8000/ready delay=10s timeout=1s period=5s #success=1 #failure=3
    Mounts:
      /app/data from data (rw)
    ClaimName:  auth-data
```

Пояснение: после 3 неудачных liveness-проверок контейнер перезапускается; при неудачной readiness под временно убирается из Service.

Для RabbitMQ проба — команда внутри контейнера:

```
Liveness:   exec [rabbitmq-diagnostics -q ping] delay=60s timeout=10s period=30s #success=1 #failure=3
Readiness:  exec [rabbitmq-diagnostics -q ping] delay=20s timeout=10s period=10s #success=1 #failure=3
```

## 7. Итоговое состояние

```powershell
kubectl get pods,svc,deploy,pvc -n taskmanager
```

```
NAME                 STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
auth-data            Bound    pvc-8f077d45-95e7-40e8-9577-decf61ded705   256Mi      RWO            standard
notifications-data   Bound    pvc-fed12e2d-fbcf-4169-90cb-2877f826a7db   256Mi      RWO            standard
postgres-data        Bound    pvc-b247f649-2fff-4e47-afa1-7dab6eda0821   1Gi        RWO            standard
projects-data        Bound    pvc-a21ecc22-00ac-4f16-b06c-bc75dc02e21b   256Mi      RWO            standard
users-data           Bound    pvc-c2223126-6e2f-4b8f-80ce-0b7430ad3138   256Mi      RWO            standard
```

Пояснение: все PVC `Bound` — Minikube автоматически создал тома через StorageClass `standard`.
