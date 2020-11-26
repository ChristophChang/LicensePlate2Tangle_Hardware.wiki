# Connect to the cloud

## The Things Network (TTN)
"The Things Network is a global community building an open-source and decentralized LoRaWAN network." \
https://www.thethingsnetwork.org/

## How to connect the LoRaWAN parking sign to the cloud 
To register your ParkingSign with TTN 
1. Create an account
2. Create an application
3. Add a device
4. Add an integration

## Create an application and add your device
An application includes the LoRaWAN registration an the connection e.g. to another server.

For creating an application 
1. Go to the TTN console: https://console.thethingsnetwork.org/
2. Add an application https://console.thethingsnetwork.org/applications
3. In the "Handler registration" select "**ttn-handler-eu**" for an european country
4. With Devices register your device
5. Add in the unique device ID (Similar to a MAC address. Can be obtained from your I-NUCLEO-LRWAN1 board.) \
The App Key and App EUI will be generated automatically. Choose Over the Air Authentication OTAA for 
the login handshake of your device and the TTN network.
6. Insert the App Key and App EUI in the "boardmap.h" file of your code and build your project.

![mbed import](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/ttn_device.png)

## Add an integration
To forward sensor data to the server and for receiving the license plate and endtime information of 
a booking a http/https integration module is used.

Add an integration and put the URL of your server in the URL field.
![mbed import](https://github.com/ChristophChang/LicensePlate2Tangle_Hardware/wiki/ttn_server_connection.png)


## Use your own gateway for testing
If no open LoRa gateway is available with your location you can always use your own
gateway and participate with your gateway in the open source network.

For testing we used the Dragino LoRa radio module (see BOM)

You can get the software for your shield here:
https://github.com/sourceclimber/LoRa_TTN_Raspberry/tree/master/lora_ttn_gw

If you set your application with "ttn-handler-eu" you should use this IP address to connect:
IP: 52.169.76.203  (since a bridge is involved and a DNS resolve doesn't give you the direct IP)

For the autostart you also have these lines to the /etc/rc.local 
The info on the lora_ttn_gw didn't work for us.

```sh
cd /path/to/lora_ttn_gw/
sh start_lora_ttn_gw.sh &
exit 0
```