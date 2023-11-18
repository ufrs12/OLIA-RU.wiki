| Type            |PLC Address    |Modbus Address|Size   |Range    |Access|
|-----------------|:-------------:|:------------:|:-----:|:-------:|:----:|
|Output Coils     |%QX0.0 – %QX0.7|0 – 7         |1 bit  |0 or 1   | RW   |
|Input Contacts   |%IX0.0 – %IX0.7|0 – 7         |1 bit  |0 or 1   | R    |
|Input Registers  |%IW0 – %IW5    |0 – 5         |16 bits|0 – 65535| R    |
|Holding Registers|%QW0 – %QW2    |0 – 2         |16 bits|0 – 65535| RW   |
