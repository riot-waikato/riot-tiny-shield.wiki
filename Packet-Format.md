The TinyShield transmits lux data via the UART and/or Bluetooth LE.

Bluetooth LE performs its own error checking but UART does not.

UART messages are separated by NL characters.

Message format for a light measurement packet:

<data_type> <device_id> <lux_value> <seq_num> <checksum> <\NL>"

data_type: 1 byte  
device_id: 2 bytes  
lux_value: 4 bytes (float)  
seq_num: 4 bytes  
checksum: 4 bytes

The same values are sent via Bluetooth but the low-level packet format is handled by the Bluetooth firmware.