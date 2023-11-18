| Type            |PLC Address    |Modbus Address|Size   |Range    |Access|RAM     |
|-----------------|:-------------:|:------------:|:-----:|:-------:|:----:|:------:|
|Output Coils     |%QX0.0 – %QX0.7|0 – 7         |1 bit  |0 or 1   | RW   |1 byte  |
|Input Contacts   |%IX0.0 – %IX0.7|0 – 7         |1 bit  |0 or 1   | R    |1 byte  |
|Input Registers  |%IW0 – %IW5    |0 – 5         |16 bits|0 – 65535| R    |12 bytes|
|Holding Registers|%QW0 – %QW2    |0 – 2         |16 bits|0 – 65535| RW   |6 bytes |
