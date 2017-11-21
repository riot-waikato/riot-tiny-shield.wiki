This feature is under investigation and has not been implemented yet.

Reasons for investigating:
* Maybe the communication between ESP8266 and Arduino will not be garbled because I2C has a clock signal.
* If "official" messages between the devices are sent over I2C, the Serial can be used for debugging.
* According to [this article](https://learn.sparkfun.com/tutorials/i2c) it can work between devices with different voltage levels.

## Resources

[Sparkfun I2C Tutorial](https://learn.sparkfun.com/tutorials/i2c)

## Pins
### Arduino TinyShield
Pin A4 - SDA (data) 

Pin A5 - SCL (clock)

### ESP8266 Thing
SDA and SCL pins are clearly marked on the board.

## External Circuitry

Clock and data lines should have a pull-up resistor equipped.

Fortunately, [the ESP Thing already includes this](https://learn.sparkfun.com/tutorials/esp8266-thing-hookup-guide/hardware-overview) (look for I2C PU), but the Arduino does not. Therefore, if another module is attached to the Arduino instead, extra resistors may be required.

Another consequence of this is that the logic-high level will be the 3.3V that the Thing uses, rather than the 5V that the Arduino uses. This SHOULD be high enough to register as HIGH on the Arduino but actual testing will be required.

# Results of Some Experimentation

The basic Arduino libraries are inadequate because if data is requested from the ESP8266 it blocks until it is received. At the hardware level, there is an interrupt that could be caught while the program continues but the Arduino library blocks instead -- which is unacceptable for this project.

The NodeMCU library may only support running in the Master role. Perhaps it could request data every second when it is able to send via Wifi but not having the option does limit design choices.

## Other Options

Use an alternative non-blocking Wire library for the Arduino.

# Troubleshooting

## Messages are not being received by the ESP from the Arduino correctly.

**Example Scenario:** Test string "hello " is being requested from the Arduino. However, the message received by the ESP is not what is expected. (In case above, message was the bytes [52, 255, 255, 255, 255, 255].)

### Solution

Change the clock stretch limit so that the ESP is more patient with the Arduino.

In the example above the following line solved the problem:

    Wire.setClockStretchLimit(40000);

[Reference](https://forum.arduino.cc/index.php?topic=336543.0)