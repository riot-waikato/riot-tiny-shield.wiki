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

# Clock Stretching / Baud Rate

The Arduino cannot respond as quickly as some devices expect. The ESP8266 requires some clock stretching settings to be changed before it can communicate. The Raspberry Pi Zero does not support clock stretching in its kernel currently, but can have its baud rate lowered to a rate that will allow communication.

## Raspberry Pi Zero

Enter the following option into /boot/config.txt:

    dtparam=i2c1_baudrate=32000

# Results of Some Experimentation

The basic Arduino libraries are inadequate because if data is requested from the ESP8266 it blocks until it is received. At the hardware level, there is an interrupt that could be caught while the program continues but the Arduino library blocks instead -- which is unacceptable for this project.

The NodeMCU library may only support running in the Master role. Perhaps it could request data every second when it is able to send via Wifi but not having the option does limit design choices.

I managed to get accurate transmission from the Arduino to the ESP when programming using the Arduino IDE and ESP Arduino libraries. However, the NodeMCU firmware doesn't really give enough control over the I2C protocol to implement the protocol. The Arduino I2C library doesn't seem to work alongside the NodeMCU library very well and unfortunately, there is very little description of what is happening under the hood of the NodeMCU I2C library so I do not know whether it is sending the correct signals to the Arduino to request data. A very detailed description of how the Arduino I2C library is [here](https://playground.arduino.cc/Main/WireLibraryDetailedReference).

I2C would seem like a very good option for communication between the boards accurately BUT neither of the libraries provides the control that I would like over the protocol. This control *is* possible but just not implemented in either Arduino or NodeMCU.

There are alternatives for the Arduino platform but NodeMCU is a problem, and given the continual frustrating issues I have with the ESP, it is tempting to rewrite that code in C to save on memory and to see if I can stop the watchdog timer resets.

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