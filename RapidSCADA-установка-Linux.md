Скачиваем дистрибутив c [официального сайта](https://rapidscada.ru/)  
`wget https://rapidscada.ru/download/rapidscada_6.2.1_linux_ru.zip` (версия может отличаться)  
`sudo apt install unzip` - устанавливаем распаковщик  
`unzip rapidscada_6.1.5_linux_ru.zip` - распаковываем архив (версия может отличаться)

`sudo apt install aspnetcore-runtime-6.0` - устанавливаем ASP.NET CORE 6.0  
`sudo dpkg -i rapidscada_6.1.5-1_all.deb` - устанавливаем RapidSCADA (версия может отличаться)  
`sudo mkdir /var/log/scada` - папка для логов  
`sudo nano /etc/fstab` - заходим в файл  
"tmpfs /var/log/scada tmpfs defaults,noatime,size=100m 0 0" - добавляем без кавычек  
`sudo apt update` - обновляем apt  
`sudo apt install nginx` - устанавливаем nginx  

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt` 

Меняем файл в /etc/nginx/sites-available/default на тот, который распаковался из архива дистрибутива в папку nginx  

`sudo nano /etc/nginx/sites-available/default` - правим если надо файл
