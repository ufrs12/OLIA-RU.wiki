
## Установка
[Инструкция с официального сайта](https://autonomylogic.com/docs/installing-openplc-runtime-on-linux-systems/)

`sudo apt-get install git`  

`git clone https://github.com/thiagoralves/OpenPLC_v3.git`  

`cd OpenPLC_v3`

`./install.sh linux`
  
В браузере пишем:  
`http://localhost:8080/`
 
## Настройки
* `sudo ufw allow 502` - открываем порт ModbusTCP
* Если ставили в VirtualBox, то в сети NAT пробрасываем порты 8080 на 8080, имя правила OpenPLC

`sudo gpasswd --add alexey dialout`

## Запуск
Запуск:  
`sudo systemctl start openplc`  

Проверка:  
`sudo systemctl status openplc`
