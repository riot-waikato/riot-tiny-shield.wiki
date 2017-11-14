## Problems uploading a program

### Message says "avrdude: stk500_getsync() attempt 1 of 10: not in sync: resp=0x66"

This is the most common problem that occurs when uploading a program. It can be caused by many things so the steps that might fix it are listed in order of complexity:
1. Switch TinyShield off and on again.
1. Unplug USB programmer and plug it in again, preferably trying a new USB port.
1. Check that upload protocol is compatible (AVRISP mk II or Arduino as ISP should work).
1. Restart Eclipse or Arduino Studio.

If you are able to upload a basic example via Arduino Studio but are having trouble doing so in Eclipse, in Arduino Studio select File -> Preferences and select "Show verbose output during: " for both compilation and upload. The correct settings and command line arguments for the board will be displayed. This can be compared with the avrdude command which is run from within Eclipse.

### An Example avrdude command
    avrdude -C<avrdude-conf-file> -v -patmega328p -carduino -P<usb-port> -b57600 -D -Uflash:w:/tmp/arduino_build_87629/Blink.ino.hex:i

The actual command will be a lot longer because the avrdude executable and configuration files will be the full paths.

