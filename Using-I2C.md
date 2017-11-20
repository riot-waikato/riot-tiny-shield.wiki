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