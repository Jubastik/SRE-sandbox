# ЛР 1. HA Postgres Cluster

Выполнил Гордеев Артем, K3339

## Задача

Развернуть и настроить высокодоступный кластер Postgres

## Подготовка манифестов

Dockerfile:

```Dockerfile
FROM postgres:15
# Ставим нужные для Patroni зависимости
RUN apt-get update -y && \
apt-get install -y netcat-openbsd python3-pip curl python3-psycopg2 python3-venv iputils-ping
# Используем виртуальное окружение, доустанавливаем, собственно, Patroni
RUN python3 -m venv /opt/patroni-venv && \
/opt/patroni-venv/bin/pip install --upgrade pip && \
/opt/patroni-venv/bin/pip install patroni[zookeeper] psycopg2-binary
# Копируем конфигурацию для двух узлов кластера Patroni
COPY postgres0.yml /postgres0.yml
COPY postgres1.yml /postgres1.yml
ENV PATH="/opt/patroni-venv/bin:$PATH"

USER postgres
#CMD не задаем, т.к. все равно будем переопределять его далее в compose
```

docker-compose.yml:

```yaml
services:
  pg-master:
    build: .
    container_name: pg-master
    restart: always
    hostname: pg-master
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      PGDATA: '/var/lib/postgresql/data/pgdata'
    expose:
      - 8008
    ports:
      - 5433:5432
    volumes:
      - pg-master:/var/lib/postgresql/data
    command: patroni /postgres0.yml
  pg-slave:
    build: .
    container_name: pg-slave
    restart: always
    hostname: pg-slave
    expose:
      - 8008
    ports:
      - 5434:5432
    volumes:
      - pg-slave:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      PGDATA: '/var/lib/postgresql/data/pgdata'
    command: patroni /postgres1.yml
  zoo:
    image: confluentinc/cp-zookeeper:7.7.1
    container_name: zoo
    restart: always
    hostname: zoo
    ports:
      - 2181:2181
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
  haproxy:
    image: haproxy:3.0
    container_name: postgres_entrypoint
    ports:
      - 5432:5432
      - 7000:7000
    depends_on:
      - pg-master
      - pg-slave
      - zoo
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg

volumes:
  pg-master:
  pg-slave:
```

postgres0.yml:

```yaml
scope: my_cluster # Имя нашего кластера
name: postgresql0 # Имя ноды
restapi: # Адреса ноды
  listen: pg-master:8008
  connect_address: pg-master:8008
zookeeper:
  hosts:
    - zoo:2181 # Адрес Zookeeper
bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 10485760
    master_start_timeout: 300
    synchronous_mode: true
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
      wal_level: replica
      hot_standby: "on"
      wal_keep_segments: 8
      max_wal_senders: 10
      max_replication_slots: 10
      wal_log_hints: "on"
      archive_mode: "always"
      archive_timeout: 1800s
      archive_command: mkdir -p /tmp/wal_archive && test ! -f /tmp/wal_archive/%f && cp %p /tmp/wal_archive/%f
  pg_hba:
    - host replication replicator 0.0.0.0/0 md5
    - host all all 0.0.0.0/0 md5
postgresql:
  listen: 0.0.0.0:5432
  connect_address: pg-master:5432 # Адрес ноды
  data_dir: /var/lib/postgresql/data/postgresql0 # Место хранения данных первой ноды
  bin_dir: /usr/lib/postgresql/15/bin
  pgpass: /tmp/pgpass0
  authentication:
    replication: # логопасс для репликаци
      username: replicator
      password: reppass
    superuser: # админский логопасс
      username: postgres
      password: postgres
  parameters:
  unix_socket_directories: '.'
watchdog:
  mode: off
tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: false
```

postgres1.yml:

```yaml
scope: my_cluster # Имя нашего кластера
name: postgresql1 # Имя ноды
restapi: # Адреса ноды
  listen: pg-slave:8008
  connect_address: pg-slave:8008
zookeeper:
  hosts:
    - zoo:2181 # Адрес Zookeeper
bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 10485760
    master_start_timeout: 300
    synchronous_mode: true
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
      wal_level: replica
      hot_standby: "on"
      wal_keep_segments: 8
      max_wal_senders: 10
      max_replication_slots: 10
      wal_log_hints: "on"
      archive_mode: "always"
      archive_timeout: 1800s
      archive_command: mkdir -p /tmp/wal_archive && test ! -f /tmp/wal_archive/%f && cp %p /tmp/wal_archive/%f
  pg_hba:
    - host replication replicator 0.0.0.0/0 md5
    - host all all 0.0.0.0/0 md5
postgresql:
  listen: 0.0.0.0:5432
  connect_address: pg-slave:5432 # Адрес ноды
  data_dir: /var/lib/postgresql/data/postgresql1 # Место хранения данных
  bin_dir: /usr/lib/postgresql/15/bin
  pgpass: /tmp/pgpass1
  authentication:
    replication: # логопасс для репликаци
      username: replicator
      password: reppass
    superuser: # админский логопасс
      username: postgres
      password: postgres
  parameters:
  unix_socket_directories: '.'
watchdog:
  mode: off
tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: false
```

> Порты 8008 и 5432 вынесены в разные директивы, expose и ports. По сути, если записать 8008 в ports, то он тоже станет
> exposed. В
> чем разница?

ports связывает порт внутри контейнера с портом физического компьютера,
в то время как expose задумывался для открытия порта
только для других контейнеров в той же Docker сети.
Однако, в современных версиях Docker Compose контейнеры в одной сети могут
общаться друг с другом по любым портам. Так что в нашем случае это просто деларирование, как EXPOSE в Dockerfile.

> При обычном перезапуске композ-проекта, будет ли сбилден заново образ?

Нет

> А если предварительно отредактировать файлы postgresX.yml?

нет

> А если содержимое самого Dockerfile?

нет

> Почему?

Сборка это ресурсоемкая операция. Docker Compose стремится привести систему к желаемому состоянию кратчайшим путем. Если
образ уже существует, с точки зрения Compose состояние "образ готов" выполнено.

## Запуск и проверка репликации данных

**Успешный запуск docker-compose:**

![img](img/img.png)

**Проверка, что pg в первом контейнере стал лидером:**

![img](img/img_1.png)

**Проверка, что pg во втором контейнере стал репликой:**

![img](img/img_2.png)

**Проверка, что zookeeper успешно запустился:**

![img](img/img_3.png)

**Успешное подключение к мастеру:**

![img](img/img_4.png)

**Успешное подключение к реплике:**

![img](img/img_5.png)

**Создание таблицы на мастере:**

![img](img/img_6.png)

**Проверка наличия таблицы на реплике:**

![img](img/img_7.png)

**Проверка, что реплика работает в режиме readonly:**

![img](img/img_8.png)

**Успешное подключение через HAProxy к мастеру:**

![img](img/img_9.png)

## Проверка отказоустойчивости

**Принудительно отключаем мастер:**

![img](img/img_10.png)

**Реплика принимает на себя роль мастера:**

![img](img/img_11.png)

**HAProxy перенаправляет запросы на нового мастера. На нем успешно создается новая табличка:**

![img](img/img_12.png)

**Восстанавливаем старый мастер:**

![img](img/img_13.png)

**Старый мастер становится репликой нового мастера:**
![img](img/img_15.png)

**Проверяем наличие таблиц на старом мастере:**

![img](img/img_14.png)

## Вывод

В ходе работы был успешно развернут отказоустойчивый кластер PostgreSQL. Использование Patroni в связке с ZooKeeper
позволило автоматизировать процесс перевыборов лидера при отказе, а HAProxy обеспечил прозрачное для пользователя
переключение между узлами. Кластер сохраняет работоспособность и целостность данных даже при выходе из строя одного из
серверов БД. Однако приходится платить за это избыточностью данных.
