## Current Protocol

Uses the UART interface.

At 1 second intervals, the Arduino sends data packets to the ESP8266.

The ESP8266 will send these packets by Wifi if that is available. If no Wifi connection is available it will immediately send a NACK ("-"). Otherwise, it will attempt to send the data over Wifi. If it is successful an ACK is returned ("+"), while if it times out then a NACK is returned.

NACKs include a reason field.

The ESP8266 will also check that the packet was received without error. If the checksum is incorrect it will send a NACK and the Arduino will try to resend.


## Protocol (In Development)

Using the I2C protocol, the ESP8266 acts as Master and the Arduino acts as Slave.

In intervals of one second, only if the ESP has reason to believe that it can transmit measurement data, a request is sent to the Arduino. This prevents transmission from the Arduino when the ESP is not connected to a Wifi AP, which would drain the battery unnecessarily.

### Details

The ESP checks that it has wireless connectivity above a given threshold to a RIOT AP. If this is true, a request for fresh data is sent to the Arduino.

INITIAL DATA REQUEST: The response packet contains light measurement data, device number, sequence number, and a checksum.

DATA ACKNOWLEDGEMENT: The ESP validates the checksum and either sends a message that the data was received, or another request for data.

DATA FORWARDING STATUS: The ESP then attempts to forward the data to the Wifi AP. A status message is sent to the Arduino indicating success or failure. If successful, the data can be safely discarded. If unsuccessful, the data should be sent via Bluetooth if possible.

Remaining Questions: Measuring a second may be slightly different on Arduino and ESP. How can the Arduino determine that the request is not coming?
* The ESP could send a message when it is disconnected from Wifi -- but this should never be relied upon as the ESP may have run out of battery, etc.
* 