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
## Настройка
[Особенности использования PostgreSQL (сайт ИТС)](https://its.1c.ru/db/metod8dev#browse:13:-1:3190:3197)

[Настройки PostgreSQL для работы с 1С:Предприятием. Часть 1 ](https://kb.1c.ru/articleView.jsp?id=23)

[Настройки PostgreSQL для работы с «1С:Предприятие». Часть 2](https://kb.1c.ru/articleView.jsp?id=91)

## Документация
[Документация PostgreSQL и Postgres Pro](https://postgrespro.ru/docs)
