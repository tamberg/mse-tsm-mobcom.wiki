## Blue status LED
This little blue LED, labeled Conn, works as a connectivity status LED in Arduino, and is user-controllable using pin D4 in Arduino.

## Charge status LED
The little LED, labeled CHG, below the USB connector is the charge status LED. When no battery is connected, it flashes. When a battery is connected and charging, the LED is steady amber.

## Red status LED
This little red LED, labeled D13, works as a status LED in the bootloader. Otherwise, it is controllable using code by using pin 13 or LED_BUILTIN in Arduino.

## NeoPixel
The addressable RGB NeoPixel LED is used as a status LED by the bootloader and CircuitPython, but is also controllable using code. Control it using pin D8 in Arduino.