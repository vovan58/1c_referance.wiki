
## Предварительные установки

[Установка OpenJDK на Linux](https://www.dmosk.ru/miniinstruktions.php?mini=openjdk-install)

[Центр загрузок Axiom JDK](https://axiomjdk.ru/pages/downloads/#/java-17-lts)

[Приемы быстрой работы в EDT/Git](https://infostart.ru/1c/articles/1657584/)

[edt-plugin](https://github.com/topics/edt-plugin)

[1C:EDT plugins](https://github.com/marmyshev/edt-plugins?tab=readme-ov-file)

[Установка и настройка git для edt](https://github.com/vovan58/1c_referance/wiki/Git-%D0%B4%D0%BB%D1%8F-EDT-%E2%80%90-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0)

[Внедрение поддержки конфигурации поставщика в проект на EDT](https://infostart.ru/1c/articles/1978759/)

[Настроить групповую разработку (ИТС)](https://its.1c.ru/db/edtdoc#content:10054:hdoc) :

[Курс Mastering Git](https://sky.pro/courses/git)
 
## О групповой разработке 
[Организация командной разработки в 1C:EDT - расширенная часть](https://vkvideo.ru/video-198342647_456239185?t=5s)

Git-flow и git от Atlassian : [Обучающие материалы](https://www.atlassian.com/ru/git/tutorials)

[Рабочий процесс Gitflow Workflow](https://www.atlassian.com/ru/git/tutorials/comparing-workflows/gitflow-workflow)

trunk -based разработка
[Магистральная разработка ](https://www.atlassian.com/ru/continuous-delivery/continuous-integration/trunk-based-development)

GitLab flow : [https://docs.gitlab.com/topics/gitlab_flow.html](https://docs.gitlab.com/topics/plan_and_track/)






### Какой git-сервис выбрать?

Поможет таблица [Сравнение хостингов для проектов свободного программного обеспечения](https://ru.wikipedia.org/wiki/%D0%A1%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5_%D1%85%D0%BE%D1%81%D1%82%D0%B8%D0%BD%D0%B3%D0%BE%D0%B2_%D0%B4%D0%BB%D1%8F_%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%BE%D0%B2_%D1%81%D0%B2%D0%BE%D0%B1%D0%BE%D0%B4%D0%BD%D0%BE%D0%B3%D0%BE_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%BD%D0%BE%D0%B3%D0%BE_%D0%BE%D0%B1%D0%B5%D1%81%D0%BF%D0%B5%D1%87%D0%B5%D0%BD%D0%B8%D1%8F)

Если в репозитарии хранятся большие файлы то необходимо использовать Git LFS ([Git LFS](https://github.com/1C-Company/GitConverter/wiki/Git-LFS))

Веб интерфейс Git  Gitea [Gitea и ее безопасность](https://habr.com/ru/companies/otus/articles/836838/)

### Какой протокол использовать?
[4.1 Git на сервере - Протоколы](https://git-scm.com/book/ru/v2/Git-%D0%BD%D0%B0-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B5-%D0%9F%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB%D1%8B) - выбираем протокол **ssh**

### Ветки 
главная / основная ветка - **master**

ветка конфигурации поставщика (1с) - **vendor**

ветка разработки конфигурации (дополнений) - **develop**

для исправления багов для каждого исправления создается ветка в **bugfix**_nnn_ 

## Сборочный конвейер
Пример конвейера описан [здесь](https://infostart.ru/1c/articles/1657584/)

Конвейер написан на [Исполнителе](https://github.com/vovan58/1c_referance/wiki/%D0%A1%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%B8%D0%BA-%D0%BF%D0%BE-1%D0%A1#1%D1%81-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C)
 
### Алгоритм
Получить из Git последнюю версию проекта из ветки develop и обновить им тестовую базу TEST-SERV\Proto. При этом предполагаем, что в базе могут быть пользователи, работу которых нужно завершить.
Таким образом все действия в простейшем варианте можно разделить на:

1. Установка блокировки работы пользователей в базе TEST-SERV\Proto и ожидание завершения работы.

Здесь можно использовать запуск приложения: 
```
export DISPLAY=:99; /opt/1cv8/x86_64/8.3.21.1644/1cv8c ENTERPRISE /S TEST-SERV\\Proto /N UserName / P Password /UC UpdateDB /С "ЗавершитьРаботуПользователей, , , Сообщение=Блокировка установлена по причине обновления информационной базы, КодРазрешения=UpdateDB, ОжиданиеМин=2"
```
где UpdateDB - код разблокировки, 8.3.21.1644 каталог версии 1С предприятия. Предполагается, что прикладное решение использует БСП версии не ниже 3.1.5. И ранее интерактивно была хоть раз запущена вручную блокировка работы пользователей с указанием варианта COM или RAS. Для исполнения команды нужен виртуальный или реальный GUI команда export DISPLAY=:99; перенаправляет вывод на виртуальный дисплей Xvfb. 

    Получение из Git в папке проекта EDT последней версии требуемой ветки
```
/home/user/git/GreatProject$git checkout develop
/home/user/git/GreatProject$git pull
```
Это лишь один из вариантов, предполагающий, что текущий каталог: /home/user/git/GreatProject$ - это корневой каталог проекта git, характерный признак корневого каталога проекта Git - наличие подкаталога .git

    Преобразование файлов проекта EDT в формат файлов конфигурации 1С XML
```
/home/user/git/GreatProject$ring edt workspace export --project MainPrj --workspace-location /tmp/ws --configuration-files /tmp/conf
```
Где MainPrj - папка, содержащая проект EDT (ключевые признаки каталога проекта вложенные каталоги .project, src, DT-INF) внутри проекта Git, /tmp/conf - каталог в который утилита разместит результирующие XML файлы конфигурации 1С.

    Загрузка новой конфигурации в тестовую базу
```
/opt/1cv8/x86_64/8.3.21.1644/ibcmd.exe infobase config import /tmp/conf --dbms=PostgreSQL --db-server=TEST-SRV --db-name=Proto --db-user=postgres --db-pwd=PG_PWD --user=UserName --password=Password
/opt/1cv8/x86_64/8.3.21.1644/ibcmd.exe infobase config apply --force --dbms=PostgreSQL --db-server=TEST-SRV --db-name=Proto --db-user=postgres --db-pwd=PG_PWD --user=UserName --password=Password
```
Где PG_PWD - пароль пользователя postgres, UserName и Password пароли пользователя с административными привилегиями в ИБ.

    Снятие блокировки пользователей
```
export DISPLAY=:99; /opt/1cv8/x86_64/8.3.21.1644/1cv8c ENTERPRISE /S TEST-SERV\\Proto /N UserName / P Password /UC UpdateDB /С "РазрешитьРаботуПользователей"
```
Некоторые задачи из этого списка можно исполнять параллельно, тем самым сэкономить время сборки, например пока устанавливается блокировка в п.1 Можно смело исполнять п. 2,3 но к моменту загрузки новых файлов в конфигурацию в п 4. п.1 должен уже закончится. 

Естественно нужно не забыть удалить временные файлы и на этом можно было бы закончить, но по факту такая сборка не будет очень удачным решением и вот почему - читаем дальше.

для обновления тестовых и эталонных ИБ использовать CFU. Поэтому в отличии от примера в предыдущего раздела полученные на 3м шаге XML 1C должны загрузиться в новую пустую файловую базу (уже практически доказано, что файловая база собирается быстрее всего). Из которой нужно будет сделать файл поставки относительно первоначальной конфигурации. Для этого конфигурации всех тестовых баз всегда держим "на замке", в таком случае, конфигурацию можно выгрузить и сохранить как основу, для создания CFU, т.е. вам не нужно хранить предыдущую версию CF, которой создавалась ИБ. Таким образом, сначала из XML собирается абсолютно пустая файловая база, из которой потом создаются файлы поставки: CFU, а в качестве базового релиза подставляется та самая предыдущая конфигурация, которую нужно отдельно собрать.




