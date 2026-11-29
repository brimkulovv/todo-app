# Лабораторная работа 7 (часть 1). ToDo backend в minikube

**Студент:** Бримкулов Узан  
**Группа:** COMSE-24  
**Дата:** 29.11.2026  
**Окружение:** Windows, Ubuntu (WSL2), Docker Desktop с интеграцией WSL2, minikube (Docker driver), kubectl.

## Задание 1. Запуск minikube

Команды: `minikube start --driver=docker`, `minikube status`, `kubectl cluster-info`, `kubectl get nodes -o wide`, `kubectl get pods -n kube-system`.

В кластере один узел `minikube` в статусе `Ready` (Kubernetes v1.37.0). Компоненты control plane: `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`. Все системные Pod-ы на скриншоте работают.

![Скриншот 1 — узел и системные Pod-ы](lab7-images/01-cluster.png)

## Задание 2. Pod без Deployment

Создал манифест `k8s/pod.yaml` с образом `nginx:1.27`. Выполнил `kubectl apply -f k8s/pod.yaml`, `kubectl describe pod nginx-test`, `kubectl get pods`, `kubectl delete pod nginx-test` и повторно `kubectl get pods`.

После удаления Pod не появился снова: он был создан напрямую, без контроллера, который поддерживал бы нужное количество реплик.

![Скриншот 2 — Pod до и после удаления](lab7-images/02-pod.png)

## Задание 3. Deployment и Service

Использовал существующий ToDo backend. Dockerfile находится в корне репозитория, поэтому образ собрал командой `docker build -t todo-backend:1.0 .`, затем загрузил его в кластер через `minikube image load todo-backend:1.0`.

Создал `k8s/backend.yaml` с Deployment на две реплики и Service типа NodePort. Выполнил `kubectl apply -f k8s/backend.yaml` и `kubectl get all`. Оба Pod-а в статусе Running (1/1), Deployment и ReplicaSet — 2/2. Порт приложения — 5000, выделенный NodePort — 32326.

![Скриншот 3 — Deployment, Service и два Pod-а](lab7-images/03-deployment.png)

Через `minikube service todo-backend --url` получил локальный адрес `http://127.0.0.1:38093`. При обращении к `/health` в браузере backend вернул `{"status":"ok"}`. Адрес действовал во время работы локального туннеля.

![Скриншот 4 — ответ backend в браузере](lab7-images/04-health.png)

## Задание 4. Самовосстановление

В первом терминале запустил `kubectl get pods -w`, во втором удалил Pod командой `kubectl delete pod todo-backend-5868775c7-5bmth`.

Имя нового Pod отличается от старого: `todo-backend-5868775c7-tkzbw` вместо `todo-backend-5868775c7-5bmth`. ReplicaSet, управляемый Deployment, создал новый Pod для восстановления двух реплик. В задании 2 такого контроллера не было. Новый Pod перешёл в Running, а старый на момент скриншота ещё завершал работу (Terminating).

![Скриншот 5 — автоматическое восстановление Pod](lab7-images/05-recovery.png)

## Вывод

Развернул ToDo backend в локальном кластере Kubernetes с двумя репликами и Service типа NodePort. Проверил доступ к backend через браузер и на практике увидел, что Deployment через ReplicaSet восстанавливает удалённый Pod, в отличие от Pod, созданного напрямую.
