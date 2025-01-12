## Информация о дисках
Подробно диски и их точки монтирования : `lsblk`

Очень подробно (с типом файловой системы, UUID, точкой монтирования): 
```
lsblk -io KNAME,TYPE,SIZE,MODEL,FSTYPE,UUID,MOUNTPOINT
```
Просмотр разделов `fdisk -l`

Подключенные диски, разделы, заполненность, точки монтирования `df -h`

[Смотрим список дисков Linux](https://losst.pro/smotrim-spisok-diskov-linux)
[Топ-11 эффективных методов перечисления/показа разделов в Linux](https://recoverit.wondershare.com.ru/partition-tips/linux-list-partitions.html)

## Монтирование дисков

Что смонтировано : `mount`

1. Открыть окно терминала. В большинстве дистрибутивов Linux это можно сделать, нажав Ctrl + Alt + T. [2](https://tr-page.yandex.ru/translate?lang=en-ru&url=https%3A%2F%2Fwww.wikihow.com%2FLinux-How-to-Mount-Drive)

1. Запустить команду lsblk -lf, чтобы найти путь к диску. Она выведет запись для каждого диска, подключённого к системе. Нужно обратить внимание на значение столбца «ИМЯ» нового диска (например, sdc или sdc1) и тип файловой системы (например, ext4, vfat). [2](https://tr-page.yandex.ru/translate?lang=en-ru&url=https%3A%2F%2Fwww.wikihow.com%2FLinux-How-to-Mount-Drive)

3. Создать новый каталог для точки монтирования. Например, использовать sudo mkdir /media/myflashdrive, чтобы создать каталог с именем myflashdrive в /media. [2](https://tr-page.yandex.ru/translate?lang=en-ru&url=https%3A%2F%2Fwww.wikihow.com%2FLinux-How-to-Mount-Drive)

4. Использовать команду mount для монтирования диска в новый каталог. Синтаксис — mount /dev/имя_драйва <новая точка монтирования>. Например, если диск /dev/sdc1 и нужно смонтировать его в /media/myflashdrive, используется sudo mount /dev/sdc1 /media/myflashdrive. [2](https://tr-page.yandex.ru/translate?lang=en-ru&url=https%3A%2F%2Fwww.wikihow.com%2FLinux-How-to-Mount-Drive)

5. Смонтировать диск навсегда (необязательно). Если не нужно монтировать диск каждый раз при входе в Linux, можно добавить запись для него в /etc/fstab, чтобы он монтировался автоматически. Это будет полезно, если вы установили новый внутренний диск.[[1]](https://translated.turbopages.org/proxy_u/en-ru.ru.8a0b4c6a-6783ad4b-85037423-74722d776562/https/www.wikihow.com/Linux-How-to-Mount-Drive#_note-1) Не делайте этого для съемных дисков — если диск не подключен во время загрузки, ваша система вообще не загрузится.

* Откройте файл /etc/fstab в [текстовом редакторе](https://translated.turbopages.org/proxy_u/en-ru.ru.8a0b4c6a-6783ad4b-85037423-74722d776562/https/www.wikihow.com/Create-and-Edit-Text-File-in-Linux-by-Using-Terminal), таком как [Vim](https://translated.turbopages.org/proxy_u/en-ru.ru.8a0b4c6a-6783ad4b-85037423-74722d776562/https/www.wikihow.com/Vim-How-to-Delete-Lines) или Nano.
*     Добавьте строку в файл, используя этот синтаксис:
*         /dev/sdc1 /media/myflashdrive ext4 defaults 0 0
*         Замените "ext4" типом файловой системы, который вы нашли с lsblk -lf ранее.
*         [Сохраните файл и выйдите из него](https://translated.turbopages.org/proxy_u/en-ru.ru.8a0b4c6a-6783ad4b-85037423-74722d776562/https/www.wikihow.com/Save-Linux-Files).



## Права и владельцы
[Команда chmod Linux](https://losst.pro/komanda-chmod-linux?pplrurl=1) - права

[Команда chown Linux](https://losst.pro/komanda-chown-linux) - владельцы



