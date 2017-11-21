## Current Protocol

Uses the UART interface.

At 1 second intervals, the Arduino sends data packets to the ESP8266.

The ESP8266 will send these packets by Wifi if that is available. If no Wifi connection is available it will immediately send a NACK ("-"). Otherwise, it will attempt to send the data over Wifi. If it is successful an ACK is returned ("+"), while if it times out then a NACK is returned.

NACKs include a reason field.

The ESP8266 will also check that the packet was received without error. If the checksum is incorrect it will send a NACK and the Arduino will try to resend.


## Protocol (Under Investigation)

Using a Master-Slave interface (either SPI or I2C), although this could be adapted for the UART.

The ESP8266 acts as Master in the interaction and only requests data when it is connected to Wifi. The Arduino detects when the ESP is silent and sends via Bluetooth if this is happening.

Pros:
* The Arduino is not sending data wastefully when the ESP is not connected to a Wifi AP.
* Using either SPI or I2C would be more accurate than UART (because of clock signal).