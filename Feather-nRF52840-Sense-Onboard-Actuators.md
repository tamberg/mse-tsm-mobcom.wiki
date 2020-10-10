# Overview
The [Feather nRF52840 Sense](./Feather-nRF52840-Sense) has a number of onboard actuators.

# LED
## Pinout
### Amber LED
Amber LED, labeled *CHG*, is the charge status LED, flashing if no battery is present, steady if a battery is charging.

### Blue LED
Blue LED, labeled *Conn*, is the connectivity status LED, and is user-controllable using pin D4 in Arduino.

### Red LED
Red LED, pin D13 or LED_BUILTIN in Arduino.

## Code
### Arduino
* https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/ (built-in)
* Example: File > Examples > Basics > Blink (replace LED_BUILTIN with GPIO number)

# NeoPixel RGB LED
## Pinout
PIN_NEOPIXEL, which is [defined as](https://github.com/adafruit/Adafruit_nRF52_Arduino/blob/master/variants/feather_nrf52840_sense/variant.h#L47) digital pin 8.

## Code
### Arduino
* Library: Sketch > Include Library > Manage Libraries... > **Adafruit_NeoPixel** > Install
* Example: File > Examples > Adafruit_NeoPixel > ...

## Resources
* https://github.com/adafruit/Adafruit_NeoPixel w/ [examples](https://github.com/adafruit/Adafruit_NeoPixel/tree/master/examples)
* https://learn.adafruit.com/adafruit-feather-sense/pinouts#neopixel-and-status-leds-3058306-27