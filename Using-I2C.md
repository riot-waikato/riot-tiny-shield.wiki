This feature is under investigation and has not been implemented yet.

Reasons for investigating:
* Maybe the communication between ESP8266 and Arduino will not be garbled because I2C has a clock signal.
* If "official" messages between the devices are sent over I2C, the Serial can be used for debugging.
* According to [this article](https://learn.sparkfun.com/tutorials/i2c) it can work between devices with different voltage levels.

## Pins
### Arduino TinyShield
Pin A4 - SDA (data) 

Pin A5 - SCL (clock)

### ESP8266 Thing
SDA and SCL pins are clearly marked on the board.

# Results of Some Experimentation

The basic Arduino libraries are inadequate because if data is requested from the ESP8266 it blocks until it is received. At the hardware level, there is an interrupt that could be caught while the program continues but the Arduino library blocks instead -- which is unacceptable for this project.

The NodeMCU library may only support running in the Master role. Perhaps it could request data every second when it is able to send via Wifi but not having the option does limit design choices.

## Other Options

Use an alternative non-blocking Wire library for the Arduino.