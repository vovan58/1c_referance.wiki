## Сервисы Linux Server для работы с 1С и особенности
### ssh - sshd
### HASP
<details>

<summary>Cервер времени ntp</summary>
[Как установить, изменить время и часовой пояс в CentOS 7, 8](https://serveradmin.ru/ustanovka-nastroyka-i-sinhronizatsiya-vremeni-v-centos/?ysclid=m6tp6vla3z931293380)

[Установка и настройка NTP-сервера chrony на Rocky Linux / CentOS](https://www.dmosk.ru/miniinstruktions.php?mini=ntp-server-centos&ysclid=m6tp6y2bi6458669625) - и установка клиента в Windows!!!

[Синхронизация времени по NTP](https://help.ubuntu.ru/wiki/%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE_%D0%BF%D0%BE_ubuntu_server/%D1%81%D0%B5%D1%82%D1%8C/ntp)

[NTP сервер на Linux Ubuntu](https://www.dmosk.ru/miniinstruktions.php?mini=ntp-server-ubuntu&ysclid=m6tqbbuyy2569800075)

</details>

<details>

<summary>Cервер ИБП nut</summary>
[Настройка с нуля сервиса управления ИБП Network UPS Tools (NUT) для управления локально подключенным ИБП](https://habr.com/ru/articles/443736/) - the best

[Настройка ИБП на Linux](https://ghost.im/posts/linux-ups/)

[UPSMON-PRO Linux](https://upsmonpro.com/)

[Настройка Network UPS Tools на Ubuntu Server 22.04](https://wiki.enchtex.info/howto/ubuntu/ubuntu22.04_nut_standalone)

</details>

### PostgreSQL - (PostgresPro)
### Apache 
### nginx
### сервер 1С
### фиктивный X-сервер (для работы с конфигуратором в пакетном режиме)
### X2Go сервер для удаленного графического доступа к серверу


## Рабочие материалы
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
[Команды Linux от Selectel](https://slc.tl/commands)
[Red Hat](https://slc.tl/redhat)