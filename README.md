# Лекция: Репликация MySQL  
Разработка проекта

## Задание:
Домашнее задание. Настроить репликацию MySQL

**Цель:**  
Научиться настраивать репликацию MySQL Source - Replica и отслеживать ее состояние.

## Описание / Пошаговая инструкция выполнения домашнего задания:
Необходимо запустить репликацию двух серверов MySQL по топологии Source-Replica.

Требуется:

- запустить и показать работу асинхронной репликации на основе GTID
- загрузить данные на Source-сервер
- Replica должен быть в режиме `read-only`

**Задание со звездочкой:**
- запустить Replica сразу с начальными данными
- настроить выборочную репликацию — исключить несколько БД или таблиц

---

## Выполнено

### 1. Подготовлена структура проекта

Создана папка проекта со следующей структурой:

```
mkdir -p ~/mysql-repl/source/conf.d
mkdir -p ~/mysql-repl/source/init
mkdir -p ~/mysql-repl/replica/conf.d
```


2. Создан docker-compose.yml
```
version: '3.8'

services:
  mysql-source:
    image: mysql:8.0
    container_name: mysql-source
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: password
    ports:
      - "3307:3306"
    volumes:
      - ./source/conf.d:/etc/mysql/conf.d
      - ./source/init:/docker-entrypoint-initdb.d
      - mysql_source_data:/var/lib/mysql
    networks:
      - mysqlnet

  mysql-replica:
    image: mysql:8.0
    container_name: mysql-replica
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: password
    ports:
      - "3308:3306"
    volumes:
      - ./replica/conf.d:/etc/mysql/conf.d
      - mysql_replica_data:/var/lib/mysql
    depends_on:
      - mysql-source
    networks:
      - mysqlnet

volumes:
  mysql_source_data:
  mysql_replica_data:

networks:
  mysqlnet:
```


3. Настроен Source

Файл source/conf.d/my.cnf:
```
[mysqld]
server-id=1
log_bin=mysql-bin
binlog_format=ROW
gtid_mode=ON
enforce_gtid_consistency=ON
log_replica_updates=ON
skip_name_resolve=ON
```


4. Настроен Replica

Файл replica/conf.d/my.cnf:
```
[mysqld]
server-id=2
log_bin=mysql-bin
binlog_format=ROW
gtid_mode=ON
enforce_gtid_consistency=ON
log_replica_updates=ON
skip_name_resolve=ON
```


5. Подготовлен init SQL для Source

Файл source/init/01-init.sql:
```
CREATE USER IF NOT EXISTS 'repl'@'%' IDENTIFIED BY 'replpass';
GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;
```

6. Запуск контейнеров
```
cd ~/mysql-repl
docker-compose up -d
docker ps
```


7. Подготовка Source

Подключение к Source:
```
docker exec -it mysql-source mysql -uroot -ppassword
```
Создание тестовой базы и данных:
```
CREATE DATABASE IF NOT EXISTS appdb;
USE appdb;

CREATE TABLE IF NOT EXISTS test_data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO test_data(name) VALUES ('row_1'), ('row_2');
SELECT * FROM test_data;
```

Проверка GTID и пользователя репликации:
```
SHOW VARIABLES LIKE 'gtid_mode';
SHOW MASTER STATUS;
SHOW GRANTS FOR 'repl'@'%';
```


8. Настройка Replica

Подключение к Replica:
```
docker exec -it mysql-replica mysql -uroot -ppassword
```

Очистка старой конфигурации и настройка репликации:
```
STOP REPLICA;
RESET REPLICA ALL;

CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='mysql-source',
  SOURCE_PORT=3306,
  SOURCE_USER='repl',
  SOURCE_PASSWORD='replpass',
  SOURCE_AUTO_POSITION=1;

START REPLICA;
SHOW REPLICA STATUS\G
```

В результате получено:

- Replica_IO_Running: Yes
- Replica_SQL_Running: Yes
- Auto_Position: 1


9. Проверка передачи данных

На Source:
```
docker exec -it mysql-source mysql -uroot -ppassword

USE appdb;
INSERT INTO test_data(name) VALUES ('row_3'), ('row_4');
SELECT * FROM test_data;
```


На Replica:
```
docker exec -it mysql-replica mysql -uroot -ppassword

USE appdb;
SELECT * FROM test_data;
```

Строки row_3 и row_4 успешно появились на Replica.


10. Проверка режима read_only

На Replica выполнена проверка:
```
SHOW VARIABLES LIKE 'read_only';
SHOW VARIABLES LIKE 'super_read_only';
```

Попытка выполнить запись:
```
USE appdb;
INSERT INTO test_data(name) VALUES ('should_fail');
```

Запись не выполняется, что подтверждает режим только для чтения.


11. Задание со звездочкой: запуск Replica с начальными данными

На Source сделан дамп базы:

```
docker exec mysql-source mysqldump -uroot -ppassword \
  --single-transaction \
  --set-gtid-purged=ON \
  --databases appdb > appdb.sql
```


Так как дамп был создан с параметром --set-gtid-purged=ON, его корректная загрузка возможна только в чистую Replica без пересечения GTID_EXECUTED.

Replica была пересоздана с нуля, после чего дамп с начальными данными был загружен до запуска репликации:
```
docker rm -f mysql-replica
docker volume rm mysql-repl_mysql_replica_data
docker-compose up -d mysql-replica

docker exec -i mysql-replica mysql -uroot -ppassword < appdb.sql
```

После этого была включена репликация через SOURCE_AUTO_POSITION=1.


12. Задание со звездочкой: выборочная репликация

Для исключения системных баз в конфиг Replica могут быть добавлены параметры:
```
replicate-ignore-db=mysql
replicate-ignore-db=sys
```

Для исключения отдельной таблицы:
```
replicate-ignore-table=appdb.logs
```

После изменения конфигурации требуется перезапустить Replica:
```
docker-compose restart mysql-replica
```

Итог

В рамках домашнего задания:

- подняты два MySQL-сервера по схеме Source-Replica
- настроена асинхронная репликация на основе GTID
- создан пользователь репликации
- устранена ошибка аутентификации пользователя repl
- выполнена передача данных с Source на Replica
- Replica переведена в режим read-only
- показан вариант запуска Replica с начальными данными
- показан вариант выборочной репликации
  
