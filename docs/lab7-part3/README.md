# Лабораторная работа 7, часть 3 — Неделя 10
## PostgreSQL на постоянном томе и Ingress для многосервисного приложения

**Студент:** Бримкулов Узан  
**Группа:** COMSE-24  
**Дата:** 03.12.2026  
**Окружение:** Ubuntu WSL2, Docker, Minikube v1.39.0, Kubernetes v1.37.0  
**Проект:** `todo-app`

## Цель
Проверить жизненный цикл данных PostgreSQL с постоянным томом и без него, подключение к Service по DNS, монтирование ConfigMap как файла и маршрутизацию HTTP-запросов через Traefik Ingress.

## Шаг 0. Подготовка
Проверил кластер: контекст `minikube`, узел Ready, backend первоначально 3/3. В `k8s/backend.yaml` установил `replicas: 2` и применил манифест. HPA отсутствовал. StorageClass `standard` использует `k8s.io/minikube-hostpath`, режим Immediate и политику Delete. Проверил, что объектов PostgreSQL до эксперимента не было (NotFound).

![Подготовка кластера](images/00-cluster.webp)

## Шаг 1. Secret
Создал `postgres-secret` с ключами POSTGRES_USER и POSTGRES_PASSWORD. Манифест PostgreSQL получает их через `envFrom.secretRef`. Значение пароля в отчёт и Git не включено. Отдельный снимок `kubectl describe secret` не предоставлен; успешный запуск базы и подключение клиента через Secret подтверждены далее.

## Шаг 2. PostgreSQL без постоянного тома
Создал `k8s/postgres.yaml` с Deployment (одна реплика, стратегия Recreate, образ postgres:18-alpine, readinessProbe через pg_isready) и Service ClusterIP на порту 5432. Создал таблицу notes, записал строку `hello from week 10` и прочитал её. После удаления Pod `postgres-54f6698d7c-8wxzs` появился `postgres-54f6698d7c-klttl`, достигший 1/1 Running. Повторный SELECT вернул `ERROR: relation "notes" does not exist`. Данные без постоянного тома исчезли.

![Скриншот 1 — потеря данных без тома](images/01-no-volume.webp)

## Шаг 3. PersistentVolumeClaim
Создал `k8s/postgres-pvc.yaml` с запросом 1 GiB, ReadWriteOnce. Получен PVC `postgres-data` в состоянии Bound, связанный с PV `pvc-20b82017-d962-4668-9421-27fdc3fb36bb`. PV выделен автоматически, StorageClass standard, Reclaim Policy Delete.

![Скриншот 2 — PVC и PV](images/02-pvc-pv.webp)

## Шаг 4. Сохранение данных
Подключил PVC к Deployment через `volumes.persistentVolumeClaim.claimName: postgres-data` и `volumeMounts.mountPath: /var/lib/postgresql` (путь для PostgreSQL 18+). После создания таблицы и вставки строки удалил Pod `postgres-558c76fdb8-fj9b7`. Новый Pod `postgres-558c76fdb8-vx2hl` стал Ready; SELECT вернул ту же строку.

![Скриншот 3 — данные после удаления Pod](images/03-persistence.webp)

Удалил Deployment. PVC остался Bound, а старый Pod находился в Terminating на промежуточном снимке. После повторного применения манифеста Deployment успешно запустился, SELECT снова вернул строку. На узле Minikube обнаружен каталог `/tmp/hostpath-provisioner/default/postgres-data/18`.

![Данные после пересоздания Deployment](images/03b-deployment.webp)

## Шаг 5. DNS Service
Запустил временные клиентские Pod-ы `psql-client` и `psql-client2`, передав PGPASSWORD через `secretKeyRef` вместо открытого пароля. Первый запрос через короткое имя `postgres` вернул строку таблицы notes. Второй запрос через `postgres.default.svc.cluster.local` вернул время сервера `2026-12-03 16:48:58.61622+00`. Оба Pod-а достигли фазы Succeeded. Это подтверждает подключение к Service из другого Pod-а без знания IP базы.

![Скриншот 4 — SQL-запросы через DNS](images/04-dns.webp)

## Шаг 6. Frontend
Создал `k8s/web.yaml` с ConfigMap `web-html`, Deployment `web` (nginx:alpine) и Service ClusterIP на порту 80. ConfigMap смонтирован в `/usr/share/nginx/html` в режиме только для чтения. Pod запустился 1/1 Running; команда ls показала `index.html`.

![Запуск frontend](images/05-web.webp)

## Шаг 7. Traefik
Проверил Minikube v1.39.0. Аддоны ingress и traefik первоначально выключены. Включил traefik, дождался завершения rollout. Pod 1/1 Running, IngressClass `traefik` (default), Service типа LoadBalancer с EXTERNAL-IP pending.

![Версия Minikube и аддоны](images/06-addons.webp)

![Запуск Traefik](images/07-traefik.webp)

## Шаг 8. Ingress
Создал `k8s/ingress.yaml` с классом traefik и правилами `/todos` (Prefix) → todo-backend:5000, `/health` (Exact) → todo-backend:5000, `/` (Prefix) → web:80. При прямом обращении к IP Minikube `192.168.49.2` получил timeout. Использовал локальный проброс `kubectl port-forward -n kube-system svc/traefik 8080:80`, после чего проверил маршруты через `127.0.0.1:8080`.

![Прямой доступ по IP — timeout](images/08-timeout.webp)

![Успешные запросы через port-forward](images/09-port-forward.webp)

| Путь | Фактический результат |
|---|---|
| `/` | HTTP 200, HTML ToDo - Week 10 от Nginx |
| `/health` | HTTP 200, `{"status":"ok","version":"1.1"}` |
| `/todos` | HTTP 200, JSON-список задач |
| `/todosX` | HTTP 404, сервер Werkzeug/Flask |

![Скриншот 5 — Ingress и три успешных HTTP-запроса](images/10-ingress-http.webp)

После POST с title `week 10` повторные запросы к `/todos` возвращали разные результаты: запросы 3 и 5 — `[]`, запросы 4 и 6 — `[ {"done":false,"id":1,"title":"week 10"} ]`. Это согласуется с раздельной памятью двух backend Pod-ов. Код ответа на сам POST на предоставленных снимках не виден; наличие созданной задачи подтверждено последующими GET. Backend ещё не интегрирован с PostgreSQL.

Для `/todosX` методичка ожидает 404 от Nginx, однако фактически ответ пришёл от Flask: это видно по заголовку Server: Werkzeug/3.1.9 Python/3.12.16. Наблюдение соответствует посимвольному сопоставлению префикса `/todos` в используемой конфигурации Traefik. Не выдаю ожидаемый ответ методички за фактический результат.

![Повторные запросы, 404 и состояние ресурсов](images/11-routing.webp)

В браузере Windows по `localhost:8080/` открылась страница frontend. `/health` проверен через curl; отдельный браузерный снимок этого пути не предоставлен.

![Frontend в браузере Windows](images/12-browser.webp)

## Шаг 9. Политика Delete
После завершения всех проверок удалил Deployment и Service PostgreSQL. PVC и PV ещё были Bound. Сохранил имя PV и удалил PVC `postgres-data`. После этого `kubectl get pvc` и `kubectl get pv` не показали ресурсов. На узле Minikube каталог `/tmp/hostpath-provisioner/default/postgres-data` отсутствует (`No such file or directory`). Это подтверждает удаление тома и его каталога данных при политике Delete. YAML-манифесты сохраняются для повторного развёртывания.

![Удаление PVC, PV и каталога данных](images/13-delete.webp)

## Контрольные вопросы

**1. Почему на шаге 2 таблица пропала, а на шаге 4 — нет?**  
На шаге 2 данные находились в непостоянном хранилище Pod-а. При удалении Pod-а новый экземпляр получил чистое хранилище. На шаге 4 данные находились на PV, подключённом через PVC; новый Pod подключил тот же том.

**2. Кто создал PV на шаге 3 и как называется этот механизм?**  
PV автоматически создал provisioner `k8s.io/minikube-hostpath` класса standard по заявке PVC. Механизм называется динамическим предоставлением томов (dynamic provisioning).

**3. Что произойдёт с данными, если удалить Deployment? А если удалить PVC?**  
Удаление Deployment удаляет управляемые Pod-ы, но не отдельный PVC. Повторное развёртывание может подключить тот же том и прочитать данные. При удалении PVC с политикой Delete provisioner удаляет PV и связанное хранилище; в нашем эксперименте исчез также каталог данных.

**4. Зачем Deployment базы данных стратегия Recreate?**  
При изменении шаблона Deployment старые Pod-ы удаляются перед созданием новых. Для одиночной PostgreSQL это уменьшает риск одновременной работы двух экземпляров с одним каталогом данных при обновлении. ReadWriteOnce ограничивает запись одним узлом, а не обязательно одним Pod-ом.

**5. Почему Service базы данных имеет тип ClusterIP, а не NodePort?**  
База нужна внутренним клиентам кластера, поэтому достаточно стабильного внутреннего IP и DNS. NodePort дополнительно открывал бы порт на узлах, что в этом сценарии не требуется.

**6. Почему запрос /todosX попал во frontend, а не в backend?**  
По правилам Kubernetes Ingress Prefix сравнивает сегменты пути: `/todos` не должен совпадать с `/todosX`, поэтому по методичке запрос должен выбрать `/` и получить 404 от Nginx. В нашем фактическом эксперименте Traefik направил его в backend (404 от Werkzeug). Это отличие реализации сопоставления префикса от ожидаемого сегментного поведения; оно зафиксировано на скриншоте.

**7. Почему списки задач в цикле из 6 запросов различаются и как это исправит PostgreSQL?**  
Две реплики backend хранят задачи в независимой оперативной памяти. Запросы распределяются между ними, поэтому одна реплика знает о созданной задаче, а другая — нет. Если обе реплики будут читать и записывать задачи в одну PostgreSQL через Service, у них появится общее постоянное хранилище. Одного развёртывания базы недостаточно: нужно изменить код backend для работы с ней.

## Вывод
На практике проверил потерю данных без постоянного тома, сохранение данных после удаления Pod и Deployment, динамическое выделение PV и последствия удаления PVC. Настроил внутреннее подключение PostgreSQL по DNS, frontend с ConfigMap и единый HTTP-вход через Traefik. Подтвердил различие данных между репликами backend. Бонусы (StatefulSet и маршрутизация по Host) не выполнялись.
