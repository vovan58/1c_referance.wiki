## Получение postgresql для 1С

С сайта 1С : [PostgreSQL](https://releases.1c.ru/project/AddCompPostgre)

Ссылка для получения PostgresPro [https://1c.postgres.ru/](https://1c.postgres.ru/)

## Установка
Установка 15 релиза :
Используйте инструкции для установки postgreSQL для 1с. Обратите внимание, что команды должны выполняться от пользователя с правами суперпользователя.

```
wget https://repo.postgrespro.ru/1c/1c-15/keys/pgpro-repo-add.sh
sh pgpro-repo-add.sh
```

Если наш продукт единственный Postgres на вашей машине и вы хотите
сразу получить готовую к употреблению базу:

`yum install postgrespro-1c-15`


Если у вас уже установлен другой Postgres и вы хотите чтобы он
продолжал работать параллельно (в том числе и для апгрейда с более
старой major-версии):

```
yum install postgrespro-1c-15-contrib
/opt/pgpro/1c-15/bin/pg-setup initdb
/opt/pgpro/1c-15/bin/pg-setup service enable
/opt/pgpro/1c-15/bin/pg-setup service start
```

## Установка 16 релиза PostgresPro на Ubuntu
<details>
Продукт

Postgres Pro Standard 16
Поддерживаемые конфигурации: версии операционной системы и архитектуры
```
ubuntu 20.04: aarch64, x86_64
ubuntu 22.04: aarch64, x86_64
ubuntu 24.04: aarch64, x86_64
ubuntu 24.10: x86_64
```
Инструкции по установке
```
wget https://repo.postgrespro.ru/std/std-16/keys/pgpro-repo-add.sh
sh pgpro-repo-add.sh
```
Если наш продукт единственный Postgres на вашей машине и вы хотите сразу получить готовую к употреблению базу:
```
apt-get install postgrespro-std-16
```
Если у вас уже установлен другой Postgres и вы хотите чтобы он продолжал работать параллельно (в том числе и для апгрейда с более старой major-версии):
```
apt-get install postgrespro-std-16-contrib
/opt/pgpro/std-16/bin/pg-setup initdb
/opt/pgpro/std-16/bin/pg-setup service enable
/opt/pgpro/std-16/bin/pg-setup service start
```
Если вы хотите создать базу пригодную для использования с продуктами 1С:
```
apt-get install postgrespro-std-16-contrib
/opt/pgpro/std-16/bin/pg-setup initdb --tune=1c
/opt/pgpro/std-16/bin/pg-setup service enable
/opt/pgpro/std-16/bin/pg-setup service start
```
В состав Postgres Pro Standard входят многочисленные дополнительные компоненты, которые могут быть установлены с помощью apt-get после установки собственно Postgres
Компоненты
```
hypopg-std-16 1.4.1
hypopg-std-16-test 1.4.1
libbacktrace 1.0
mamonsu 3.5.9
odbc-postgrespro-std-16 17.00.0002
oracle-fdw-std-16 2.7.0
oracle-fdw-std-16-test 2.7.0
orafce-std-16 4.13.5
pg-filedump-std-16 17.1
pg-portal-modify-std-16 0.3.4
pg-probackup-std-16 2.8.5
pg-repack-std-16 1.5.1
pg-repack-std-16-test 1.5.1
pgbouncer 1.23.1
pgpro-controldata 17.1.0
pgpro-pgbadger 11.6
pgpro-pwr-std-16 4.7
pgpro-stats-std-16 1.8.0
pgvector-std-16 0.7.4
pgvector-std-16-test 0.7.4
pldebugger-std-16 1.1.5
postgrespro-std-16 16.6.1
postgrespro-std-16-client 16.6.1
postgrespro-std-16-contrib 16.6.1
postgrespro-std-16-devel 16.6.1
postgrespro-std-16-docs 16.6.1
postgrespro-std-16-docs-ru 16.6.1
postgrespro-std-16-libs 16.6.1
postgrespro-std-16-plperl 16.6.1
postgrespro-std-16-plpython3 16.6.1
postgrespro-std-16-pltcl 16.6.1
postgrespro-std-16-server 16.6.1
postgrespro-std-16-test 16.6.1
tds-fdw-std-16 2.0.4
freetds 1.3.3
freetds-libs 1.3.3
libunwind 1.3.1
libunwind-devel 1.3.1
perl-IO-Tty 1.16
perl-IPC-Run 0.99
plv8-std-16 3.2.3
postgrespro-std-16-jit 16.6.1
hypopg-std-16-dbgsym 1.4.1
odbc-postgrespro-std-16-dbgsym 17.00.0002
orafce-std-16-dbgsym 4.13.5
pg-filedump-std-16-dbgsym 17.1
pg-portal-modify-std-16-dbgsym 0.3.4
pg-probackup-std-16-dbgsym 2.8.5
pg-repack-std-16-dbgsym 1.5.1
pgbouncer-dbgsym 1.23.1
pgpro-controldata-dbgsym 17.1.0
pgpro-stats-std-16-dbgsym 1.8.0
pgvector-std-16-dbgsym 0.7.4
pldebugger-std-16-dbgsym 1.1.5
postgrespro-std-16-client-dbgsym 16.6.1
postgrespro-std-16-contrib-dbgsym 16.6.1
postgrespro-std-16-dev-dbgsym 16.6.1
postgrespro-std-16-libs-dbgsym 16.6.1
postgrespro-std-16-plperl-dbgsym 16.6.1
postgrespro-std-16-plpython3-dbgsym 16.6.1
postgrespro-std-16-pltcl-dbgsym 16.6.1
postgrespro-std-16-server-dbgsym 16.6.1
tds-fdw-std-16-dbgsym 2.0.4
postgrespro-std-16-jit-dbgsym 16.6.1
oracle-fdw-std-16-dbgsym 2.7.0
plv8-std-16-dbgsym 3.2.3
libaio1 0.3.115
liblz4-1_7 131
liblz4-devel 131
libsybdb5 1.1.36
```
</details>

## Настройка
[Особенности использования PostgreSQL (сайт ИТС)](https://its.1c.ru/db/metod8dev#browse:13:-1:3190:3197)

[Настройки PostgreSQL для работы с 1С:Предприятием. Часть 1 ](https://kb.1c.ru/articleView.jsp?id=23)

[Настройки PostgreSQL для работы с «1С:Предприятие». Часть 2](https://kb.1c.ru/articleView.jsp?id=91)

[Подключение сервером 1С к PostgreSQL на нестандартном порту](http://www.gilev.ru/adr1cpg/)

[Подключение ИБ 1С через unix-сокет PostgreSQL](http://www.gilev.ru/unixsocket/)

## Бэкапы

[Резервное копирование PostgreSQL (Моск)](https://www.dmosk.ru/miniinstruktions.php?mini=postgresql-dump)

## Регламентные операции
[Настройка регламентов PostgreSQL](http://www.gilev.ru/pgreglament/)

## Документация

[Документация PostgreSQL и Postgres Pro](https://postgrespro.ru/docs)
