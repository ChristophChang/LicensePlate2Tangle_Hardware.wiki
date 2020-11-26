# How to build the IOTA enabled parking sign

## Order the parts
Of course before you can start assembling the parts and getting the software installed,
you have to order the parts.

The bill of materials, will give you an overview what components you need and 
a rough cost estimate about the hardware:

You can find our list here: 
[Bill of materials (BOM)](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/Order-the-parts)

The prices and links to the online store, might not be representative for your region.
If so, you can always look for alternative electronic dealers.

## Get your hardware running
Connecting the hardware should be straight forward, by using our installation guide
for connecting the required pins.

So we recommend to proceed in this order
1. Check if the NUCLEO board jumpers are attached correctly
2. Mount the I-NUCLEO-LRWAN1 LoRaWAN hat on the board
3. Connect the UART pins for communication with the LRWAN1 board
4. Connect the HC-SR04 to the NUCLEO board 
5. Connect the Waveshare 4.2 epaper dispay to the board
6. Connect your hardware with an USB cable to your computer

8. [Get the software and run it on the device](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/Get-the-software-running)


## Check if the NUCLEO board jumpers are attached correctly
![parking_sign_pinout](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/hw_pinout.png)

## Check if the NUCLEO board jumpers are attached correctly


## Mount the I-NUCLEO-LRWAN1 LoRaWAN hat on the board
For development the NUCLEO boards have a builtin JTAG debugger, 
in case you are developing your own code and want to understand what the programm 
is actually doing or even debug more complex error behavior.

The NUCLEO boards will also be detected as USB storage device, therefore you can 
just put your .bin files in the storage and the ST-Link will automatically download
your code to the microcontroller.

With the USB connection you also have a terminal to get information about internal
states, even without using the debugger.

You simply need to 

https://www.putty.org/


## Connect the UART pins for communication with the LRWAN1 board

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

## Connect the HC-SR04 to the NUCLEO board 

Ultrasonic distance detector HC-SR04

**CN7 NUCLEO**|**STM32 Pins**|**HC-SR04 Pins**
:-----:|:-----:|:-----:
12|+3,3V|VCC +3,3V
2|PC11|Trigger
4|PD2|Echo
8|GND|GND


## Connect the Waveshare 4.2 epaper dispay to the board
The Waveshare 4.2 is a 400x300 pixel, 4.2inch E-Ink display module, using a SPI interface.

**CN7**|**STM32 Signal**|**STM32 Pins**|**Waveshare Pins**|**Color**|**Description**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
16| | |VCC|grey|3.3V
19| | |GND|brown|GND
3|SPI3\_MOSI|PA12|DIN|blue|SPI MOSI
1|SPI3\_SCK|PA5|CLK|yellow|SPI SCK
17|SPI3\_NSS|PA15|CS|orange|SPI chip select (Low active)
35| |PC2|DC|green|Data/Command control pin (High for data, and low for command)
37| |PC3|RST|white|External reset pin (Low for reset)
21| |PB7|BUSY|purple|Busy state output pin (Low for busy) 


## Connect your hardware with an USB cable to your computer
For using the onboard ST-JTAG debugger get and install the driver for the ST-LINK:

STSW-LINK009
https://www.st.com/en/development-tools/st-link-v2.html#tools-software