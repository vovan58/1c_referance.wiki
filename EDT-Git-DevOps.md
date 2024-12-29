[Приемы быстрой работы в EDT/Git](https://infostart.ru/1c/articles/1657584/)

  ## Какой git-сервис выбрать?

Поможет таблица [Сравнение хостингов для проектов свободного программного обеспечения](https://ru.wikipedia.org/wiki/%D0%A1%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5_%D1%85%D0%BE%D1%81%D1%82%D0%B8%D0%BD%D0%B3%D0%BE%D0%B2_%D0%B4%D0%BB%D1%8F_%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%BE%D0%B2_%D1%81%D0%B2%D0%BE%D0%B1%D0%BE%D0%B4%D0%BD%D0%BE%D0%B3%D0%BE_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%BD%D0%BE%D0%B3%D0%BE_%D0%BE%D0%B1%D0%B5%D1%81%D0%BF%D0%B5%D1%87%D0%B5%D0%BD%D0%B8%D1%8F)

Если в репозитарии хранятся большие файлы то необходимо использовать Git LFS ([Git LFS](https://github.com/1C-Company/GitConverter/wiki/Git-LFS))

Веб интерфейс Git  Gitea [Gitea и ее безопасность](https://habr.com/ru/companies/otus/articles/836838/)

  ## Какой протокол использовать?
[4.1 Git на сервере - Протоколы](https://git-scm.com/book/ru/v2/Git-%D0%BD%D0%B0-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B5-%D0%9F%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB%D1%8B) - выбираем протокол **ssh**

  ## Ветки 
главная / основная ветка - **master**

ветка конфигурации поставщика (1с) - **vendor**

ветка разработки конфигурации (дополнений) - **develop**

для исправления багов для каждого исправления создается ветка в **bugfix**_nnn_ 

  ## Сборочный конвейер
Пример конвейера описан [здесь](https://infostart.ru/1c/articles/1657584/)

Конвейер написан на [Исполнителе](https://github.com/vovan58/1c_referance/wiki/%D0%A1%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%B8%D0%BA-%D0%BF%D0%BE-1%D0%A1#1%D1%81-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C) 



