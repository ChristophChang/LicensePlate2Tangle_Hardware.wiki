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


## Parking Sign Pinout
![parking_sign_pinout](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/hw_pinout.png)


## Connect the UART pins for communication with the LRWAN1 board
The I-NUCLEO-LRWAN1 board uses these communication interfaces
* UART : Mainly for controlling the LoRa module
* I2C : For reading the sensor data chips: temperature, humidity, pressure, acceleration and magnetic field

The LRWAN1 board UART pins are by default not connected to the NUCLEO microcontroller, this would 
require additional 0 ohm resistors. Also the terminal would not be usable in this case.

So instead of using the usart for the USB terminal, we use the free USART pin on UART1:

**CN10 NUCLEO**|**STM32 Pins**|**Signal**| |**CN10 to LRWAN1**|**Arduino Connector**|**Signal**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
21|PA9|UART1 TxD|<->|35|D1|LPUART RxD
33|PA10|UART1 RxD|<->|37|D0|LPUART TxD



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