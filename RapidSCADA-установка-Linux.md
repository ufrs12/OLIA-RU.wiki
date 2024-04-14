1. Скачиваем дистрибутив c [официального сайта](https://rapidscada.ru/)  
`wget https://rapidscada.ru/download/rapidscada_6.2.1_linux_ru.zip` (версия может отличаться)  
2. Устанавливаем распаковщик  
`sudo apt install unzip`  
3. Распаковываем архив (версия может отличаться)
`unzip rapidscada_6.1.5_linux_ru.zip`  
4. Устанавливаем ASP.NET CORE 6.0   
`sudo apt install aspnetcore-runtime-6.0`  
5. Устанавливаем RapidSCADA (версия может отличаться)  
`sudo dpkg -i rapidscada_6.1.5-1_all.deb`  
6. Создаем папку для логов  
`sudo mkdir /var/log/scada`  
7. Заходим в файл  
`sudo nano /etc/fstab`  
 Добавляем в него строку кавычек  
"tmpfs /var/log/scada tmpfs defaults,noatime,size=100m 0 0" 
8. Обновляем apt  
`sudo apt update`  
И устанавливаем nginx  
`sudo apt install nginx`  
9. Ставим сертификат  
`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt`  
10. Меняем файл в `/etc/nginx/sites-available/default` на тот, который распаковался из архива дистрибутива в папку nginx. В варианте с графическим интерфейсом, проще заменить содержимое, т.к. с правами на замену будет рамс.  
Правим его если надо...  
`sudo nano /etc/nginx/sites-available/default` 
