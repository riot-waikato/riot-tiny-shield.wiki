Current Bluetooth module must be configured using nRFgo Studio. This only runs on Windows so can be found on the Rugged Laptop rather than the Linux lab computers.

nRFgo Studio automatically generates "services.h" which will configure the Bluetooth module. You shouldn't change this auto-generated file.

Unfortunately, the module settings cannot be changed quickly because there is significant overhead in changing Bluetooth module settings. Because of this, the current settings include redundant Bluetooth characteristics -- for example, there are multiple characteristics which transmit light sensor measurements in different ways such as TRANSMIT, TRANSMIT-ACK and SET.

The module has been discontinued and the newer versions can be changed programmatically and this removes that particular problem.

# Settings

The RIOT project base UUID is 74b1-xxxx-6134-4da9-abe8-bc9e3833e943. The 'xxxx' portion will be different for each characteristic. The UUID was randomly generated but should be the same throughout the project.

0000: Ambient Light Sensor Service Profile  
0001: Sequence Number  
0002: Device ID  
0003: Light Measurement