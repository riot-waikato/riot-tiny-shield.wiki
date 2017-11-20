We are using TinyShield products. Product numbers are included so if the links stop working the exact product can be found.

* ASM2001-R-L: https://tinycircuits.com/products/tinyduino-processor-board

* ASD2811-R: https://tinycircuits.com/collections/sensors/products/ambient-light-tinyshield

* ASD2113-R: https://tinycircuits.com/collections/discontinued/products/bluetooth-low-energy-nordic-tinyshield

* ASD2009-R-T: [PROTO BOARD](https://tinycircuits.com/collections/proto-boards/products/proto-board-tinyshield)

    This product has been discontinued but we do not have new hardware yet.

* ASD2101-R: https://tinycircuits.com/collections/communication/products/usb-tinyshield

## Communication with ESP8266 Thing

The TinyShield UART produces 5V signals but the ESP8266 Thing uses 3.3V. To safely connect the two devices some [additional circuitry](https://iot-playground.com/blog/2-uncategorised/17-esp8266-wifi-module-and-5v-arduino-connection) is required.

It does not appear that any lasting damage occurs if the devices are directly connected. However, if the Bluetooth module on the TinyShield goes to sleep at any point while the two devices are connected, the device will freeze. The TinyShield also cannot be restarted while they are connected, as it will not boot up completely. This causes significant problems during testing.

Adding additional circuitry solves these problems but there is a further issue where the UART communication is mangled. Due to this problem being resolved while multimeter probes were connected between ground and the UART Rx for the ESP Thing this appears to be a capacitance issue. This issue has not been satisfactorily resolved but the following may help: 
* Using an oscilloscope to observe the wave form at the TinyShield Tx pin and the ESP thing Rx pin to see if there is noticeable distortion. 
Making the TinyShield send 0x55 on the UART will produce a uniform wave form that will be easier to observe than the actual RIOT program. This will produce a wave that is half the frequency of the UART connection.
* Measuring the capacitance of the multimeter probes that inadvertently fixed the problem and adding a capacitor of the same size to the circuit. This requires a second multimeter, and the first should be set to measure voltage, as this was the same setting that was used when connecting to the circuit.
