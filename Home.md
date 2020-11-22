# Welcome to the LicensePlate2Tangle Parking Sign wiki!

If you ever wanted to build your own awesome private parking sign to allow others to use and pay for your parking spot,
while you are at work, this might be for you.



## Overview


1. Get the materials
2. Build your your parking sign
3. Get the software and run it on the NUCLEO



### The brain of the parking sign - STM NUCLEO


### LoRaWAN radio even for far ditances

For the LoRaWAN connction the STM I-NUCLEO-LRWAN1 shield is used to communicate with a LoRaWAN gateway.

[Airtime Calculator](https://avbentem.github.io/airtime-calculator/ttn/eu868)



## Installation Guide - How to setup your parking sign

![parking_sign_pinout](https://github.com/ChristophChang/LicensePlate2Tangle_ParkingSign/blob/main/resources/parking_sign_pinout.png)


### I-NUCLEO-LRWAN1



![i_nucleo_lrwan1](https://www.st.com/bin/ecommerce/api/image.PF264564.en.feature-description-include-personalized-no-cpn-medium.jpg)


### EPaper Display - WaveShare 4.2
![Waveshare 4.2](https://www.waveshare.com/w/thumb.php?f=4.2inch-e-paper-module-5.jpg&width=300)

The Waveshare 4.2 is a 400x300 pixel, 4.2inch E-Ink display module, using a SPI interface.


**CN7**|**STM32 Signal**|**STM32 Pins**|**Waveshare Pins**|**Color**|**Description**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
16| | |VCC|grey|3.3V
19| | |GND|brown|GND
3|SPI3\_MOSI|PC12|DIN|blue|SPI MOSI
1|SPI3\_SCK|PC10|CLK|yellow|SPI SCK
17|SPI3\_NSS|PA15|CS|orange|SPI chip select (Low active)
35| |PC2|DC|green|Data/Command control pin (High for data, and low for command)
37| |PC3|RST|white|External reset pin (Low for reset)
21| |PB7|BUSY|purple|Busy state output pin (Low for busy) 

https://www.waveshare.com/wiki/4.2inch_e-Paper_Module



https://github.com/USIWP1Module/USI_I-NUCLEO-LRWAN1


### Ultrasonic distance detector HC-SR04


**CN7 NUCLEO**|**STM32 Pins**|**HC-SR04 Pins**
:-----:|:-----:|:-----:
12|+5V|VCC +5V
2|PC11|Trigger
4|PD2|Echo
8|GND|GND




## Refernces

If you you want to use the I-NUCLEO-LRWAN1 board with Mbed OS, checkout my mbed port:
https://os.mbed.com/users/ChrisChang/code/I-NUCLEO-LRWAN1-mbedPort/