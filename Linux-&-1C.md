
[Linux - начинающим. Установка и первоначальная настройка Ubuntu 22.04 LTS для сервера](https://interface31.ru/tech_it/2022/10/linux-nachinayushhim-ustanovka-i-pervonachal-naya-nastroyka-ubuntu-2204-lts-dlya-servera.html)

[Настройка сети на Ubuntu](https://sysadminium.ru/adm_serv_linux-network_setup_on_ubuntu/?ysclid=m5ipd054au551833734) - важна правильная установка на файлы netplan - доступ на чтение запись исполнение закрыт всем, кроме владельца.

[Настройка сети Netplan в Ubuntu](https://losst.pro/nastrojka-seti-netplan-v-ubuntu)

[Ventoy — мультизагрузка образов OS с преферансом и куртизанками](https://habr.com/ru/companies/ruvds/articles/584670/)

[Как установить рабочий стол (GUI) на Ubuntu Server](https://wiki.merionet.ru/articles/kak-ustanovit-rabochij-stol-gui-na-ubuntu-server?ysclid=m5is90sfup531800749)

[Установка графической оболочки XFCE на Ubuntu](https://timeweb.cloud/docs/unix-guides/install-xfce-gui-ubuntu)

[Как установить и настроить X2Go (XFCE) через SSH на Ubuntu 22.04](https://vaiti.io/kak-ustanovit-i-nastroit-x2go/)

[Установка сервера 1С + PostgreSQL на Linux Ubuntu](https://www.dmosk.ru/miniinstruktions.php?mini=1c-ubuntu&ysclid=m5mn1g5d40363461197)
Здесь есть особенность - порт haspd Ubuntu 22.04 - 1947. Необходимо настроить firewall :
```
sudo netstat -ntlp | grep LISTEN 
sudo ufw allow 22
sudo ufw status
sudo ufw app list
sudo ufw enable
sudo ufw status verbose
sudo ufw allow 1947
sudo ufw status verbose
```
[Установка драйверов HASP в линукс](http://www.gilev.ru/hasplinux/?ysclid=m5sqmc7bja75890110)

[Команда xargs Linux](https://losst.pro/komanda-xargs-linux) - конвеер с аргументами!!!
