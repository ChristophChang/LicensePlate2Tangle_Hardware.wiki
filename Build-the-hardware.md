# How to build your personal IOTA enabled parking sign


## Order the parts
In order 

see bill of materials (BOM)


## Get your hardware running
Before you start integrating all at once, I recommend to go step by step to ensure that 
every component is working as supposed. This will also help you quite a lot in case you
might have an error.


### Introducing the brain of the parking sign the STM NUCLEO
The nucleo board offers  

However for development the NUCLEO boards have a builtin JTAG debugger, 
in case you are developing your own code and want to understand what the programm 
is actually doing or even debug more complex error behavior.

The NUCLEO boards will also be detected as USB storage device, therefore you can 
just put your .bin files in the storage and the ST-Link will automatically download
your code to the microcontroller.

With the USB connection you also have a terminal to get information about internal
states, even without using the debugger.

You simply need to 

https://www.putty.org/

#### The terminal

The I-NUCLEO-LRWAN1 board uses these communication interfaces
* UART1 : Mainly for controlling the LoRa module
* I2C : For reading the sensor data chips: temperature, humidity, pressure, acceleration and magnetic field


1. A terminal is very cool (I would recommend this approach)
   UART1 can be used 
   Connect         

   D8   : UART1 TxD   <->  D8       connect         D1   <->
   PA10 : UART1 RxD   <->  D2       connect         D0   <->

2. I don't need a terminal 


In order to keep the UART for additional information, you will have to do the following configuration:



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


### Waveshare solar module



### Housing integration
