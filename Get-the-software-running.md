# Get the software running

## Quickstart in 5 steps

1. Get an mbed account: https://os.mbed.com/
2. Drag the repository in the ARM Mbed compiler 
3. Build the software and download it
4. Drag and drop the .bin file for programming
5. Have fun 


### Import the github repository: https://github.com/ChristophChang/LicensePlate2Tangle_Hardware
![mbed import](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/sw_mbed.png)

### Compile. After the build an automatic download is started.
![mbed compile](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/sw_mbed_compile.png)


## Trouble shooting with the terminal 
For troubleshooting start a terminal with: \
* BAUD: 115 200
* 8N1 

You can get the terminal software here:
https://www.putty.org/

![Lora TTN gateway connection](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/hw_lora_connection.png)


## Additional configurations

### * After your TTN registration, you have to modify your boardmap.h by adding your LoRaWAN App EUI and App Key and build it again.

### * With the mbed compiler you can also use another board than the NUCLEO 152RE. The board can be simply switched with the Mbed online compiler.
