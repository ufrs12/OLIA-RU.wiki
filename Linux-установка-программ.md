### Установка Midnight Commander
`sudo apt -y install mc`

### Установка net-tools
`sudo apt install net-tools`  

### Установка FTP
`sudo apt update`               - обновляем apt  
`sudo apt install vsftpd`       - устанавливаем  
`sudo systemctl status vsftpd`  - проверяем  
`sudo systemctl enable vsftpd`  - добавляем в атозагрузку  
 
Настройка FTP  
`sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.original` - делаем резервную копию файла конфигурации  
`sudo nano /etc/vsftpd.conf` - открываем файл конфигурации