<br>

[<img align="right" width="270" src="https://github.com/kamilsss655/ESPRI/assets/148579604/8953f6ab-02af-43ee-af09-0419a5870126">](https://github.com/kamilsss655/ESPRI/wiki)


# How2 program the ESP

First download latest ESPRI firmware release [here](https://github.com/kamilsss655/ESPRI/releases)

> [!TIP]
> You can flash the firmware by **Command prompt** (with [ESPTOOL](https://github.com/kamilsss655/ESPRI/wiki/40-%E2%80%90--How2-program-ESP#esptool)) or with **ONLINE web browser** (using [ESP-launchpad](https://github.com/kamilsss655/ESPRI/wiki/40-%E2%80%90--How2-program-ESP#online-tool) )

## ESPTOOL
To flash with `esptool.py` download latest version of  [Python here](https://www.python.org/downloads/) and install on your PC.

The command line is `esptool.py write_flash 0x0 espri.bin`

Now it is also possible to use an **ESPTOOL.exe** (_without installing Python_)
* The latest version can be downloaded [here on Github](https://github.com/espressif/esptool/releases)
* Documentation can be found [here on the website of Espressif](https://docs.espressif.com/projects/esptool/en/latest/esp32/)

I prefer you to use the online tool explained here below

## ONLINE tool
Flashing the firmware of the radio is so easy with the Online flash utility at `🗲FLASH WITH A BROWSER🗲`

For programming an ESP we have this very nice utility [`🗲ESP-launchpad🗲`](https://espressif.github.io/esp-launchpad/) (using online web browser)

* We do it in three steps

<img width="800" src="https://github.com/kamilsss655/ESPRI/assets/148579604/0e493367-5587-4d42-96cb-bf25c89b6b3b" hspace="40">

<br>

* Step 1 - Press `Connect` and select the COM port
  * When succesfull the _detected ESP-device_ is shown and word _Connect_ is changed to _Disconnect_
<img width="500" src="https://github.com/kamilsss655/ESPRI/assets/148579604/35f07d5e-49bb-4bd2-aed4-9f62c109b36b" hspace="40" >

* Step 2 - Check `console` output that ESP is communicating
<img width="500" src="https://github.com/kamilsss655/ESPRI/assets/148579604/52c9e32e-298f-49d2-90c9-178d0c499dd5" hspace="40" >

* Step 3 - Select `DIY` to flash the ESP
  * `Erase flash` is normally not needed and can be skipped
  * `Flash address` must be zerod; changed from `0x1000` to `0x0000`
  * `Select File` and select in browser the downloaded firmware file
  * `Program` is now selectable, so lets press it. 
  * The screen automatically switches from `DIY` to `Console` and start flashing the ESP
<img width="500" src="https://github.com/kamilsss655/ESPRI/assets/148579604/f66c2a8f-d364-4f7e-81b2-31615229baed" hspace="40" >

* Watch the screen until flashing is ready
  * `Reset Device` is now selectable, so lets press that and `Confirm`
  * ESPRI will now boot up. You can see that in the console logging

<br>

# How2 connect logging
Via USB-serial interface you can view the logging. Suggest to use `Console` functionality as explained above

If you see strange characters, check and change the baudrate under `Settings` to 921600

Settings cannot be changed for a connected device. Please disconnect the device and then change the settings

## Check firmware Version
To check if correct (new) firmware version is booting, analyse the logging at Console for this line

<img width="500" src="https://github.com/kamilsss655/ESPRI/assets/148579604/a8cb114e-b1c5-4d27-a894-6b1da8f61dea" hspace="40" >

<br>

<br>

# How2 connect WEB interface
## Initial via Access Point
By default the ESP can be accessed via its `Access Point` functionality. The ESP creates an own wifi network that can be accessed.
* Once flashed, _reset device_ and ESP boots
* Connect to WIFI access point **NOKIA-3K9N4H1** with password **mypassword**
* Go to **192.168.4.1**

## In Local (wifi) Network
* First access ESP via the wifi Access Point
* Go2 settings, WIFI
* Change `Station mode` to _Connect your local network_ 
<img width="500" src="https://github.com/kamilsss655/ESPRI/assets/148579604/237a5204-e37b-4dd6-9b37-f65c5038ebab" hspace="40" >

* Change the credential SSID and Password
* Presse `Submit` and `OK`
* Press `Reboot device` at Top Right



