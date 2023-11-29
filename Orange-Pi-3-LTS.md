[Описание с официального сайта](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/orange-pi-3-LTS.html)  
[Ветка форума 4pda](https://4pda.to/forum/index.php?showtopic=1041048)  

### Настройка UART
`sudo apt-get install minicom`  
`minicom -s`

Для проверки замыкаем перемычкой RX и TX.  
`gpio serial /dev/ttyS3` - вводим команду  
Результат:  
`Out:   0:  ->   0`  
`Out:   1:  ->   1`  
`Out:   2:  ->   2`  
`Out:   3:  ->   3`  
`Out:   4:  ->   4`  
`Out:   5:  ->   5`  
`Out:   6:  ->   6`  
`...`
