# Лабораторная работа 7 (часть 2). Kubernetes

**Студент:** Бримкулов Узан  
**Группа:** COMSE-24  
**Дата:** 29.11.2026  
**Окружение:** Ubuntu (WSL2), Docker Desktop с интеграцией WSL2, minikube, kubectl.

## Шаг 0. Подготовка

Проверил Deployment, Service и Pod-ы командой `kubectl get deployment,service todo-backend` и `kubectl get pods -l app=todo-backend`. Через `kubectl port-forward deployment/todo-backend 5000:5000` проверил `/health`: ответ HTTP 200 OK, `{"status":"ok"}`, две реплики готовы.

![Скриншот 1 — состояние кластера и HTTP 200](images/01-health.png)

## Шаги 1–2. ConfigMap и Secret

Создал `k8s/configmap.yaml` с DB_HOST=postgres, DB_PORT=5432, DB_NAME=todo и LOG_LEVEL=info. Secret `todo-secret` создал отдельно командой `kubectl create secret generic`; в репозиторий предназначен только шаблон `k8s/secret.example.yaml` с CHANGE_ME. Декодировал значение из base64, на скриншоте символы пароля скрыты.

![Скриншот 2 — ConfigMap, Secret и скрытый пароль](images/02-config-secret.png)

## Шаг 3. envFrom и перезапуск

Подключил ConfigMap и Secret к Deployment через `envFrom`. После изменения LOG_LEVEL на debug и применения ConfigMap в работающем контейнере осталось info; после `kubectl rollout restart deployment/todo-backend` и завершения обновления стало debug.

![Скриншот 3 — info, info, debug](images/03-env-restart.png)

## Шаг 4. Liveness и Readiness

Добавил две HTTP-проверки `/health` на порту 5000. При временной замене пути readiness на `/wrong` новый Pod `todo-backend-5c9f9d574c-v2zgw` был Running, но 0/1; две готовые реплики продолжали работать. В сохранённых событиях этого Pod видна ошибка readiness с HTTP 404. Затем вернул `/health`.

![Скриншот 4а — новый Pod не готов](images/04a-readiness.png)

![Скриншот 4б — событие Readiness probe failed, HTTP 404](images/04b-events.png)

## Шаг 5. Масштабирование

Выполнил `kubectl scale deployment/todo-backend --replicas=3` и записал `replicas: 3` в манифест. На первом снимке три Pod уже готовы, один старый ещё завершает работу; финальная проверка после обновления показывает ровно три Pod 1/1 Running и три адреса в EndpointSlice: 10.244.0.13, 10.244.0.14, 10.244.0.15.

![Скриншот 5а — результат масштабирования](images/05a-scale.png)

![Скриншот 5б — три готовых Pod и три адреса при итоговой проверке](images/05b-endpoints.png)

## Шаг 6. Rolling update и откат

Настроил стратегию RollingUpdate (`maxSurge: 1`, `maxUnavailable: 0`), собрал образ `todo-backend:1.1` с дополнительным полем version в `/health` и обновил Deployment через `kubectl set image`. Затем указал несуществующую версию 9.9: новый Pod получил ImagePullBackOff / ErrImagePull, а три готовые реплики версии 1.1 остались Running. В истории видны ревизии 7 (1.1) и 8 (9.9). Выполнил `kubectl rollout undo deployment/todo-backend` и получил успешное завершение rollout. Манифест синхронизировал с версией 1.1; итоговый `/health` вернул `{"status":"ok","version":"1.1"}`.

![Скриншот 6 — история ревизий, неудачное обновление и откат](images/06-rollback.png)

## Ответы на вопросы для защиты

1. **Почему после изменения ConfigMap значение в контейнере не поменялось?** Переменные окружения из envFrom задаются при старте контейнера. Я выполнил rollout restart, после чего новые Pod получили LOG_LEVEL=debug.
2. **Почему Secret нельзя хранить в Git?** Base64 — кодирование, а не шифрование; значение можно легко декодировать. В Git следует хранить только шаблон без действующего пароля.
3. **Что случилось при readinessProbe на /wrong?** Проверка получила HTTP 404, Pod остался Running, но не Ready и не получал обычный трафик Service. Readiness не перезапускает контейнер, а liveness на /health продолжала работать.
4. **Почему неудачное обновление до 9.9 не должно было прервать обслуживание?** При maxUnavailable=0 три готовые реплики 1.1 оставались доступны, пока новая не могла запуститься. Непрерывный поток запросов отдельно не измерялся.
5. **Почему scale не добавил ревизию, а set image добавил?** Scale меняет число реплик, но не шаблон Pod. Set image меняет шаблон Pod, поэтому Deployment создаёт новую ревизию.

## Вывод

На практике проверил передачу настроек в контейнеры, разницу между readiness и liveness, ручное масштабирование и механизм обновления Deployment. Убедился, что изменение переменных окружения требует перезапуска Pod, а при неудачном обновлении можно вернуться к рабочей версии. Бонусное задание HPA не выполнялось.
