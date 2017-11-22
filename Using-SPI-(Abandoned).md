Using SPI to communicate between the Arduino and the ESP8266 was evaluated but I2C was chosen instead.

## Summary

### Cons
* More connections required (four plus GND).
* The SparkFun thing does not have an easy way to attach to the CS pin.
* The Arduino library only supports Master mode.

## Resources

* [SparkFun Tutorial](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi)
* [Arduino SPI Library Documentation](https://www.arduino.cc/en/Reference/SPI)
* [NodeMCU SPI Library Documentation](https://nodemcu.readthedocs.io/en/master/en/modules/spi/)

## Pins (Arduino)

SS - IO10 

MOSI - IO11 

MISO - IO12 

SCK - IO13

## Pins (ESP8266)

Unlike most pins on the ESP8266 Thing, these pins are NOT labelled.

MISO - 12 

MOSI - 13

SCLK - 14 (labelled SCL) 

CS - 15 (PROBLEM: On the Sparkfun Thing this is not brought out to a pin in the header, but can be seen if you look at the bottom of the board)