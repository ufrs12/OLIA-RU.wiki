## Устанавливаем
* [Ссылка на скачивание образа](https://ubuntu.com/download/server)
* При установке ставим флаг установить OpenSSH
## Настройка:
* В настройках ОС VirtualBox добавляем в меню "Сеть" в адаптере NAT пробрасываем порты 22 на 22, имя правила SSH
* Из командной строки Windows подключаемся подставив свое имя пользователя:
`ssh USERNAME@localhost`
* `sudo apt update`
* `sudo apt upgrade`

### Установка Midnight Commander
`sudo apt -y install mc`

### Установка net-tools
* `sudo apt install net-tools`
  
