# LoRa WAN STM 32
This is a fork of the [STM LoRa](https://github.com/piotrs112/stm32-lorawan/wiki#stm32-lora) of the Internet of Things project. The instructions for the board and communication setup are on [README](https://github.com/piotrs112/stm32-lorawan/blob/main/README.md) of the original project repo.

## Functionality of previous instances
The main functionality of the project involves gathering of the sensor data - temperature and pressure - by the slave board and transmitting it to the master through LoRa. The packets are sent every 5s and the data is then written to serial port for the ease of viewing. The communication functions in master-slave mode only.

## Dark cream additions
The dark cream team created a [new branch](https://github.com/Iladrys/stm32-lorawan-dark-cream/tree/pio) of the project, in which the revised version is commited into. Every file mentioned is included in this branch

### Change of programming enviroment
The first change one can notice is a completely revised file structure and enviroment. The new version is coded using PlatformIO extension for VSCode and has been entirely translated to the version of C++ that does not use .ino format of the Arduino IDE. It now has a platformio.ini file, that is used to configure the extension and a vscode folder that has its information. 

### Main file structure
All source files of the project now exist in src folder of the new branch. There are files needed for the sensor configuration - [bme280_sensor.cpp](https://github.com/Iladrys/stm32-lorawan-dark-cream/blob/pio/src/bme280_sensor.cpp) and its [header file](https://github.com/Iladrys/stm32-lorawan-dark-cream/blob/pio/src/bme280_sensor.h), lora related functions in [lora.cpp](https://github.com/Iladrys/stm32-lorawan-dark-cream/blob/pio/src/lora.cpp) and the [main loop](https://github.com/Iladrys/stm32-lorawan-dark-cream/blob/pio/src/main.cpp).

LoRa files consist of initializattio function, send message and receive message functionality. 
The sensor files connect and read data from them.

### Two way communication
The Master now sends the data request, realized by a hardware interrupt (button press), in the form of number 4. The slave then responds by sending the sensor readings back to the Master. 
