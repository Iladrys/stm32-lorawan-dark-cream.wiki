# STM32 LoRa
This project uses Nucleo STM32L152RE dev boards with USI STM32 LoRa Expansion (I-NUCLEO-LRWAN1) shields and a BME280 sensor.

## Idea
The idea is to use a Nucleo with a LoRa shield and the BME280 temperature, humidity and pressure sensor to gather weather data and send them to another Nucleo wirelessly. Then, the other Nucleo will share the data over UART (with a computer or another embedded system).

## Hardware tests in ArduinoIDE
The hardware has been tested by using an Arduino example for LoRa ping pong. To recreate:

- Install Arduino IDE (we used 1.8.19)
- Follow [these instructions](https://github.com/stm32duino/wiki/wiki/Getting-Started) to set up the STM32 boards (but choose the Nucleo L152RE instead)
- Install the `STM32duino I-NUCLEO-LRWAN1` library
- From `File->Examples->STM32duino I-NUCLEO-LRWAN1` select `LoRaPingPong`
- Modify the code: change `HardwareSerial SerialLora(D0, D1);` to `HardwareSerial SerialLora(D2, D8);` and make necessery hardware modifications as below:

![image](https://user-images.githubusercontent.com/37670054/199607570-53d4c148-e2e6-481e-8a26-3cd50144f5a8.png)


- Flash one Nucleo with `bool master = true`, and the other one with `false`
- Wire up and test it 
![298120824_1088848811792068_5626581219510290545_n](https://user-images.githubusercontent.com/37670054/199451512-1c949fc1-3028-40ae-bb9f-02223693cbd0.png)

## Hardware tests in STM32CubeIDE
We started an example project using STM32CubeIDE to confirm that Nucleo 64 board works correctly. The object of the program was to control the LED and make it blink for one minute.

## BME280 sensor
The only [library](https://github.com/adafruit/Adafruit_BME280_Library) for BME280 that we found was for ArduinoIDE. We have tried to compile it within STM32CubeIDE (dedicated software for STM boards). Unfortunately, it led us to compile the whole Arduino core.

## STM32 caveats
We have tried to use the I-CUBE-LRWAN software expansion from ST, but did not succeed. More on that [here](Trying-to-make-I-CUBE-LRWAN-work).