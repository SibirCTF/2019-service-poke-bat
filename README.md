# poke_bat

Pokemon battle service for SibirCTF 2019.

Что можно:
 - сохранять покемонов с приватным и публичным идентификатором
 - просматривать таблицу сохраненных покемонов
 - сражаться с чужими покемонами и получать комментарий победителя

Технологии:
 - C++17
 - Apache Thrift
 - MySQL
 - libconfig
 - Docker Compose

Уязвимости:
 - SQL Injection: запросы к MySQL собираются строковой конкатенацией через `private_id`, `comment`, `pub_id` и поля покемона
 - Signature Forgery: подпись покемона считается без инициализированной соли, поэтому ее можно пересчитать для произвольных характеристик

Запуск:
```sh
$ cd vuln-service
$ docker-compose up
```

Сервис слушает `3990/tcp`.

Checker
=======

checker.py

Checker input params
--------------------

```sh
$1 = HOST
$2 = CMD
$3 = ID
$4 = FLAG
```

Example checker call
--------------------

```sh
#!/bin/bash

echo "TEST PUT"
./checker.py 127.0.0.1 put testuser 123e4567-e89b-12d3-a456-426655440000

echo "TEST CHECK"
./checker.py 127.0.0.1 check testuser 123e4567-e89b-12d3-a456-426655440000
```

Exit codes
----------
```text
104 - DOWN
103 - MUMBLE
102 - CORRUPT
101 - SUCCESS
```
