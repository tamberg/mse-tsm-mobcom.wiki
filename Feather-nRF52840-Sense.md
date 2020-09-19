## Buy
* https://www.adafruit.com/product/4516 (~29$, w/ sensors)
## Code
### Arduino
#### Setup (step-by-step)
* https://learn.adafruit.com/adafruit-arduino-ide-setup/windows-driver-installation
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/arduino-bsp-setup
#### Setup (for experts)
* https://github.com/adafruit/Adafruit_Windows_Drivers/releases/latest
* Preferences > Additional Boards Manager URL: ```https://www.adafruit.com/package_adafruit_index.json```
* Tools > Board > Boards Manager... > Adafruit nRF52
* Linux only:
    <pre>$ sudo apt-get install python3
  $ pip3 install --user adafruit-nrfutil
  $ adafruit-nrfutil version
  adafruit-nrfutil version 0.5.3.post12</pre>
  If the modem manager interferes with adafruit-nrfutil, try
  <pre>$ sudo bash -c "systemctl stop ModemManager&&systemctl disable ModemManager"</pre>
* Tools > Board > Adafruit Bluefruit nRF52840 Feather Express
* Tools > Port > ...

#### Libraries
* Library: https://github.com/adafruit/Adafruit_nRF52_Arduino ([.zip](https://github.com/adafruit/Adafruit_nRF52_Arduino/releases/latest))
* Example: File > Examples > Adafruit BLE Libraries for Bluefruit52 > ...

#### Troubleshooting
* If you get _Error loading Python lib_ on older versions of MacOS, build _adafruit-nrfutil_ from source: https://github.com/adafruit/Adafruit_nRF52_Arduino/issues/184#issuecomment-423879874
* If the nRF52840 USB does not show up in _Tools > Port_ anymore, try to update the bootloader:
https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/update-bootloader
    * Double-click the nRF52840 reset button to mount ```/Volumes/NRF52BOOT```
    * Download the latest DFU firmware, e.g. [feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.9/feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip)
    * On MacOS, using [adafruit-nrfutil-macos](https://github.com/adafruit/Adafruit_nRF52_nrfutil/releases/download/%24%28APPVEYOR_REPO_TAG_NAME%29/adafruit-nrfutil-macos), type<pre>
$ ls /dev/cu.*
$ ./adafruit-nrfutil-macos --verbose dfu serial --package feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip -p /dev/cu.usbmodem<ABCD> -b 115200 --singlebank --touch 1200</pre>
    * On Windows, using [adafruit-nrfutil.exe](https://github.com/adafruit/Adafruit_nRF52_nrfutil/releases/latest), type<pre>
$ adafruit-nrfutil.exe --verbose dfu serial --package feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip --port COM<XY> -b 115200 --singlebank --touch 1200</pre>

#### Language
* https://www.arduino.cc/reference/en/

## Pinout
* https://learn.adafruit.com/adafruit-feather-sense/pinouts
<img title="CC BY-SA adafruit.com" src="https://cdn-shop.adafruit.com/970x728/4516-13.jpg"/>

### I2C Addresses
Sensor|I2C address|IRQ pin
:---|:---|:---
APDS9960|0x39|36
BMP280|0x77|-
LIS3MDL|0x1C|-
LSM6DS33|0x6A|3
SHT30|0x44|-

## On-board Sensors
### Gyro + Accel: LSM6DS33
This sensor is a 6-DoF IMU accelerometer + gyroscope. The 3-axis accelerometer, can tell you which direction is down towards the Earth (by measuring gravity) or how fast the Feather Sense is accelerating in 3D space. The 3-axis gyroscope that can measure spin and twist. Pair with a triple-axis magnetometer to create a 9-DoF inertial measurement unit that can detect its orientation in real-space thanks to Earth's stable magnetic field. Sensor is I2C on standard pins, address 0x6A and IRQ pin on digital pin 3

### Magnetometer: LIS3MDL
Sense the magnetic fields that surround us with this handy triple-axis magnetometer (compass) module. Magnetometers can sense where the strongest magnetic force is coming from, generally used to detect magnetic north, but can also be used for measuring magnetic fields. This sensor tends to be paired with a 6-DoF (degree of freedom) accelerometer/gyroscope to create a 9-DoF inertial measurement unit that can detect its orientation in real-space thanks to Earth's stable magnetic field. Sensor is I2C on standard pins, address 0x1C

### Light + Gesture + Proximity: APDS9960
Detect simple gestures (left to right, right to left, up to down, down to up are currently supported), return the amount of red, blue, green, and clear light, or return how close an object is to the front of the sensor. This sensor has an integrated IR LED and driver, along with four directional photodiodes that sense reflected IR energy from the LED. Since there are four IR sensors, you can measure the changes in light reflectance at each of the cardinal locations over time and turn those changes into gestures. Sensor is I2C on standard pins, address 0x39 and IRQ pin on digital pin 36

### Humidity: SHT30 - This sensor has an excellent ±2% relative humidity and ±0.5°C accuracy for most uses. Sensor is I2C on standard pins, address 0x44

### Temp + Pressure: BMP280
This sensor is a precision sensing solution for measuring barometric pressure with ±1 hPa absolute accuracy, and temperature with ±1.0°C accuracy. Because pressure changes with altitude, and the pressure measurements are so good, you can also use it as an altimeter with ±1 meter accuracy. It has a low altitude noise of 0.25m and a fast conversion time. Sensor is I2C on standard pins, address 0x77

### PDM Microphone sound sensor: MP34DT01-M
PDM sound sensor. In CircuitPython, board.MICROPHONE_DATA is PDM data, and board.MICROPHONE_CLOCK is PDM clock. In Arduino, D34 is PDM data, and D35 is PDM clock.

### User button
The button on the right is both usable by the bootloader and user-controllable. Address it in code using board.SWITCH in CircuitPython and D7 in Arduino.

## On-board Actuators
### NeoPixel
The addressable RGB NeoPixel LED is used as a status LED by the bootloader and CircuitPython, but is also controllable using code. Control it using board.NEOPIXEL in CircuitPython and D8 in Arduino.

### Red status LED
This little red LED, labeled D13, works as a status LED in the bootloader. Otherwise, it is controllable using code by addressing board.RED_LED in CircuitPython, and D13 in Arduino.

### Blue status LED
This little blue LED, labeled Conn, works as a connectivity status LED in Arduino, and is user-controllable in both Arduino and CircuitPython. Control it in code by addressing board.BLUE_LED in CircuitPython and D4 in Arduino.

### Charge status LED
The little LED, labeled CHG, below the USB connector is the charge status LED. When no battery is connected, it flashes. When a battery is connected and charging, the LED is steady amber.

## Resources
* https://learn.adafruit.com/adafruit-feather-sense
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather ([.pdf](https://cdn-learn.adafruit.com/downloads/pdf/introducing-the-adafruit-nrf52840-feather.pdf))
* https://www.nordicsemi.com/Products/Low-power-short-range-wireless/nRF52840
* https://www.bluetooth.com/specifications/%20bluetooth-core-specification/bluetooth5
* https://www.arm.com/products/silicon-ip-cpu/cortex-m/cortex-m4
* https://learn.adafruit.com/adafruit-feather/feather-specification
* https://github.com/adafruit/Adafruit-nRF52-Bluefruit-Feather-PCB (PCB design files)
* https://github.com/adafruit/Fritzing-Library/ (for documentation of breadboard projects)