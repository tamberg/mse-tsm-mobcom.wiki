## Buy
* https://www.adafruit.com/product/4516 (~29$, w/ sensors)
## Code
### Arduino
#### Setup (step-by-step)
* https://learn.adafruit.com/adafruit-feather-sense/arduino-support-setup

#### Setup (for experts)
* Preferences > Additional Boards Manager URL: ```https://www.adafruit.com/package_adafruit_index.json```
* Tools > Board > Boards Manager... > Adafruit nRF52
* Linux only:
    <pre>$ sudo apt-get install python3
  $ pip3 install --user adafruit-nrfutil
  $ adafruit-nrfutil version
  adafruit-nrfutil version 0.5.3.post12</pre>
  If the modem manager interferes with adafruit-nrfutil, try
  <pre>$ sudo bash -c "systemctl stop ModemManager&&systemctl disable ModemManager"</pre>
* Tools > Board > Adafruit Feather Bluefruit Sense
* Tools > Port > ...

#### Libraries
* Library: https://github.com/adafruit/Adafruit_nRF52_Arduino ([.zip](https://github.com/adafruit/Adafruit_nRF52_Arduino/releases/latest))
* Example: File > Examples > Adafruit BLE Libraries for Bluefruit52 > ...

#### Troubleshooting
* If you get _Error loading Python lib_ on older versions of MacOS:
    * build _adafruit-nrfutil_ from source, see https://github.com/adafruit/Adafruit_nRF52_Arduino/issues/184#issuecomment-423879874
* If you get a _Couldn't find a Board on the selected port_ error:
    * Double-click the nRF52840 reset button to mount ```/Volumes/NRF52BOOT```
    * Check _Tools > Port_ again, often the board shows up again, if not continue below.
* If the nRF52840 USB does not show up in _Tools > Port_ anymore:
    * Double-click the nRF52840 reset button to mount ```/Volumes/NRF52BOOT```
    * Check _Tools > Port_ again, often the board shows up again, if not continue below.
    * Try to update the bootloader, 
the following steps are from https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/update-bootloader
    * Download the latest DFU firmware, e.g. [feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.9/feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip)
    * On MacOS, using [adafruit-nrfutil-macos](https://github.com/adafruit/Adafruit_nRF52_nrfutil/releases/download/%24%28APPVEYOR_REPO_TAG_NAME%29/adafruit-nrfutil-macos), type<pre>
$ ls /dev/cu.*
$ ./adafruit-nrfutil-macos --verbose dfu serial --package feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip -p /dev/cu.usbmodem<ABCD> -b 115200 --singlebank --touch 1200</pre>
    * On Windows, using [adafruit-nrfutil.exe](https://github.com/adafruit/Adafruit_nRF52_nrfutil/releases/latest), type<pre>
$ adafruit-nrfutil.exe --verbose dfu serial --package feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip --port COM<XY> -b 115200 --singlebank --touch 1200</pre>
* If you get _Error compiling for board Adafruit Feather Bluefruit Sense_:
    * If the log contains something like _adafruit-nrfutil.exe file does not exist_
    * Add an exclusion for the _adafruit-nrfutil.exe_ file to your anti virus scanner, as shown [here](https://github.com/tamberg/mse-tsm-mobcom/issues/7).
* If, on Linux, you get an upload failed message with error _/dev/ttyACM0 permission denied_:
    * Make sure your user has enough permissions to access /dev/ttyACM0
    * Check permissions of /dev/ttyACM0: ls -alh /dev/ttyACM0
    * Add your user to the corresponding group (e.g. Arch Linux uucp) or change permissions of /dev/ttyACM0

#### Language
* https://www.arduino.cc/reference/en/

## Pinout
<img title="CC BY-SA adafruit.com" src="https://live.staticflickr.com/65535/51584407938_2bd05e600e_b.jpg"/>

* Based on https://github.com/adafruit/Adafruit-Feather-nRF52840-Sense-PCB/blob/master/Adafruit%20Feather%20nRF52840%20Sense%20pinout.pdf
* See also https://learn.adafruit.com/adafruit-feather-sense/pinouts


### I2C Addresses
Sensor|I2C address|IRQ pin
:---|:---|:---
APDS9960|0x39|36
BMP280|0x77|-
LIS3MDL|0x1C|-
LSM6DS33|0x6A|3
SHT30|0x44|-

See also [onboard sensors](https://github.com/tamberg/mse-tsm-mobcom/wiki/Feather-nRF52840-Sense-Onboard-Sensors) and [actuators](https://github.com/tamberg/mse-tsm-mobcom/wiki/Feather-nRF52840-Sense-Onboard-Actuators).

## Resources
* https://learn.adafruit.com/adafruit-feather-sense
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather ([.pdf](https://cdn-learn.adafruit.com/downloads/pdf/introducing-the-adafruit-nrf52840-feather.pdf))
* https://www.nordicsemi.com/Products/Low-power-short-range-wireless/nRF52840
* https://www.bluetooth.com/specifications/%20bluetooth-core-specification/bluetooth5
* https://www.arm.com/products/silicon-ip-cpu/cortex-m/cortex-m4
* https://learn.adafruit.com/adafruit-feather/feather-specification
* https://github.com/adafruit/Adafruit-nRF52-Bluefruit-Feather-PCB (PCB design files)
* https://github.com/adafruit/Fritzing-Library/ (for documentation of breadboard projects)