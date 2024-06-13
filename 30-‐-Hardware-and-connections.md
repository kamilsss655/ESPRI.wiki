<br>

[<img align="right" width="270" src="https://github.com/kamilsss655/ESPRI/assets/148579604/8953f6ab-02af-43ee-af09-0419a5870126">](https://github.com/kamilsss655/ESPRI/wiki)

# What is an ESP

The ESP32 is a Dual-Core Wi-Fi Dual-Mode Bluetooth SoC (System-On-a-Chip). An SoC is an integrated circuit (IC) that combines all the components of a computer or electronic system into the package of a single chip. 

[<img align="right" width="270" src="https://github.com/kamilsss655/ESPRI/assets/148579604/913db29f-6d8b-4cb9-a562-acf455044af4">](https://github.com/kamilsss655/ESPRI/wiki)
It can contain digital, analog, hybrid and RF functions on a single substrate.

This **E**spressif **S**ystems **P**rocessor  (ESP32) has Dual-Core Wi-Fi Dual-Mode Bluetooth SoC (System-on-Chip) is a single 2.4GHz Wi-Fi® and Bluetooth® combo chip designed for mobile, wearable electronics, and Internet-of-Things (IoT) applications.



Full information about the ESP in [this document](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)

For ESPRI-project we use the development board "ESP32 WeMos LOLIN32 Lite". 

<img width="800" src="https://github.com/kamilsss655/ESPRI/assets/148579604/f908eaae-dfe4-4c52-8993-e4f60f9390d8" hspace="30">

* Processors:
  * CPU: Xtensa dual-core (or single-core) 32-bit LX6 microprocessor, operating at 160 or 240 MHz and performing at up to 600 [DMIPS](https://en.wikipedia.org/wiki/Dhrystone)
  * Ultra low power (ULP) co-processor
* Memory: 520 KiB SRAM
<img align="right" width="400" src="https://github.com/kamilsss655/ESPRI/assets/148579604/2dc3a6eb-9a2e-4973-9a0e-787acdbd5855">

* Wireless connectivity:
  * Wi-Fi: [802.11](https://en.wikipedia.org/wiki/IEEE_802.11) b/g/n
  * Bluetooth: v4.2 BR/EDR and BLE (shares the radio with Wi-Fi)
* Peripheral interfaces:
  * 12-bit [SAR ADC](https://en.wikipedia.org/wiki/Successive_approximation_ADC) up to 18 channels
  * 2 × 8-bit [DACs](https://en.wikipedia.org/wiki/Digital-to-analog_converter)
  * 10 × touch sensors ([capacitive sensing](https://en.wikipedia.org/wiki/Capacitive_sensing) GPIOs)
  * 4 × [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus)
  * 2 × [I²S](https://en.wikipedia.org/wiki/I%C2%B2S) interfaces
  * 2 × [I²C](https://en.wikipedia.org/wiki/I%C2%B2C) interfaces
  * 3 × [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver/transmitter)
  * [SD](https://en.wikipedia.org/wiki/Secure_Digital)/[SDIO](https://en.wikipedia.org/wiki/Secure_Digital#SDIO_cards)/[CE-ATA](https://en.wikipedia.org/wiki/CE-ATA)/[MMC](https://en.wikipedia.org/wiki/MultiMediaCard)/[eMMC](https://en.wikipedia.org/wiki/MultiMediaCard#eMMC) host controller
  * SDIO/SPI slave controller
  * [Ethernet](https://en.wikipedia.org/wiki/Ethernet) MAC interface with dedicated DMA and [IEEE 1588 Precision Time Protocol](https://en.wikipedia.org/wiki/Precision_Time_Protocol) support
  * [CAN bus](https://en.wikipedia.org/wiki/CAN_bus) 2.0
  * Infrared remote controller (TX/RX, up to 8 channels)
  * Motor [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation)
  * LED [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation) (up to 16 channels)
  * [Hall effect sensor](https://en.wikipedia.org/wiki/Hall_effect_sensor)
  * Ultra low power analog pre-amplifier
* Security:
  * IEEE 802.11 standard security features all supported, including WFA, WPA/WPA2 and [WAPI]
  * Secure boot
  * Flash encryption
  * 1024-bit OTP, up to 768-bit for customers
  * Cryptographic hardware acceleration: [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard), [SHA-2](https://en.wikipedia.org/wiki/SHA-2), [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)), [elliptic curve cryptography](https://en.wikipedia.org/wiki/Elliptic_curve_cryptography) (ECC), [random number generator](https://en.wikipedia.org/wiki/Random_number_generator) (RNG)
* Power management:
  * Internal [low-dropout regulator](https://en.wikipedia.org/wiki/Low-dropout_regulator)
  * Individual power domain for RTC
  * 5μA deep sleep current
  * Wake up from GPIO interrupt, timer, ADC measurements, capacitive touch sensor interrupt
* **Battery management**
  * Connector type: PH-2 2.0mm, for 3.7v battery (like 18650)

* Full schematic: [schematic_wemos_lolin32_lite_v1.0.1.pdf](https://github.com/kamilsss655/ESPRI/files/14932971/schematic_wemos_lolin32_lite_v1.0.1.pdf)

<br>

# ESPRI - PCB
A _**new Version 2.2 PCB**_ is designed for the ESP32 [see here](https://github.com/kamilsss655/ESPRI/wiki/30-%E2%80%90-Hardware-and-connections/_edit#v2-board)

Text below is for original version V1

> **Note**: We are not sure if we are able to maintain V1-board within the firmware
>
> Any help to that issue would be welcome

## V1 board

### Schematic (V1)

<img width="800" src="https://github.com/kamilsss655/ESPRI/assets/148579604/2eeb689f-adb9-41bd-98e2-97b85c0a379b" hspace="30">

* Schematic in high resolution [ESPRI-schematic.pdf](https://github.com/kamilsss655/ESPRI/blob/main/hardware/v1/schematic.pdf)
* LED on ESPRi is on pin 19. LED on ESP-Lolin is pin 22
* Value of C7 is changed to 100nF (and not 100uF. See [Issue #29](https://github.com/kamilsss655/ESPRI/issues/29))

<br>

### Connections (V1)
A closer look at the ESPRI-pcb schematic and the Settings

<img width="300" src="https://github.com/kamilsss655/ESPRI/assets/148579604/febb0505-8f5d-4862-aecf-0407bc8f45a1" hspace="30">
<img width="250" src="https://github.com/kamilsss655/ESPRI/assets/148579604/e888805b-fe9b-45df-8e4c-0435333004af" hspace="30">

<br>

### Board layout (V1)

#### Rotate Orientation C1,C4,C6,C7
See [Issue #23](https://github.com/kamilsss655/ESPRI/issues/23) "_Orientation of ALL 100uF Tantalum Chip Capacitors should be rotated_"
> * See RED marked corrections (in picture below)
> * For new orders _just use the corrected files below_

**TIP:** If you are going to use the [solder guide for the connectors](https://github.com/kamilsss655/ESPRI/wiki/30-%E2%80%90-Hardware-and-connections#solder-guide), do _**not place C7 yet**_

<img width="300" src="https://github.com/kamilsss655/ESPRI/assets/148579604/38387c5c-c8d2-4965-b610-4c9301ffc1c5" hspace="30">
<img width="220" src="https://github.com/kamilsss655/ESPRI/assets/148579604/61fd3e08-768c-404f-ac5d-4f5163af923a" hspace="30">

* The ESPRI-board can be connected on top of the ESP-board

<br>

* Below the corrected PCB in colour **BLACK** just like ESP ;-)

<img width="300" src="https://github.com/kamilsss655/ESPRI/assets/148579604/fb322c03-9de1-4b8e-b8ec-05b54de941df" hspace="30">
<img width="220" src="https://github.com/kamilsss655/ESPRI/assets/148579604/61fd3e08-768c-404f-ac5d-4f5163af923a" hspace="30">

<br>

<br>

#### Value of C7 should be 100nF
* Value of C7 should be **100nF** (and not 100uF. See [Issue #29](https://github.com/kamilsss655/ESPRI/issues/29)) _C7 capacity is too big_
  * To fix this you can replace C7 capacitor with **2 x 220nF** capacitors of 1205 size connected in series. Of course there are multiple ways to approach this (as 110 nF). However this is what I have personally done on my boards.
  * Or use an old-fashioned capacitor and bend the wires to size (see the second picture the Blue 104 capacitor)
  * In the CPL and BOM files (below) C7 is replaced into C145085 ? It is **1uF capacitor** with _same footprint_, so that would fit directly and make more sense I think.

<img width="300" src="https://github.com/kamilsss655/ESPRI/assets/148579604/cd8dd586-1a26-416d-b945-060c8c960477" hspace="30">

<img width="300" src="https://github.com/kamilsss655/ESPRI/assets/148579604/f55a47b7-76f3-488c-ac36-176de94e9e84" hspace="30">

<br>

<br> 

#### ESPRi V1 assembled

<img width="600" src="https://github.com/kamilsss655/ESPRI/assets/148579604/aec56ea4-c88a-44e5-a57e-4ecab0d6f913" hspace="30">

* ESPRi-pcb in front and ESP32-Lolin behind 

> **Note**: in this dated photo, C7 is wrong value of 100uF

<br>

# V2 board

This moment development is at V2.2 board

## What's new 

Some of the notable changes

* uSD card support. 
   * this will allow to store samples and recordings in the range of GBs instead of 2.5MB as it is now
   * garbage collection (needed to make free space for new files) of the SPIFFS filesystem was quite slow (12-20seconds per recording) so this will likely get rid of that issue
   * the uSD card power is controlled from ESP so the device will still remain battery friendly as the ESP can turn off power to the card during deep sleep

* 2 touch buttons
* 2 LEDs (green and red)
* Vbat+ pin to solder battery wire in order to measure battery voltage of the ESP
   * power for the voltage divider is controlled from the ESP, so this can be enabled only when needed and disabled during deep sleep keeping the deep sleep current low
* added HPF for the audio output to improve audio quality when there is no sound
* fixed early versions issue of audio input capacitor value being too high
* tantalum capacitors are basic/proffered JLCPCB parts
* overall signal integrity improvements in the form of better layout and grounding vias

<br>

### Schematic (V2)

<img width="800" src="https://github.com/kamilsss655/ESPRI/assets/148579604/907a4ed7-a1b5-42b8-be56-74cf137041fe" hspace="30">

* Schematic in high resolution [ESPRI-schematic.pdf](https://github.com/kamilsss655/ESPRI/blob/main/hardware/v2/schematic.pdf)

<br>

### Connections (V2)

<img width="450" src="https://github.com/kamilsss655/ESPRI/assets/148579604/d3d22b2d-be29-404b-a19e-5fbfa431371d" hspace="30">
<img width="250" src="https://github.com/kamilsss655/ESPRI/assets/148579604/eb8d44e3-d576-4490-ab3c-2c4913eac612" hspace="30">

<br>

### Board layout (V2)

<img width="300" src="https://github.com/kamilsss655/ESPRI/assets/148579604/60f1ed2c-fe25-4152-8882-1b3d08885f79" hspace="30">
<img width="220" src="https://github.com/kamilsss655/ESPRI/assets/148579604/61fd3e08-768c-404f-ac5d-4f5163af923a" hspace="30">

* The ESPRI-board can be connected on top of the ESP-board

<br>

# How2 order PCB

See [here](https://github.com/kamilsss655/ESPRI/tree/main/hardware) and download the correct files for **V1 or V2** board design

You need the 
* PCB-design as **gerber file** as PCB fabrication
* **BOM** (Bill of Materials)
* **CPL** (Component Placement List) 

> [!NOTE]
> **V1 board**
> * [Issue #23](https://github.com/kamilsss655/ESPRI/issues/23) is fixed in the files.
> * ESP32_lolin (U1) and Ext-power-connector (J1) are not included in the files
> * Value of C7 should be **100nF** (and not 100uF. See [Issue #29](https://github.com/kamilsss655/ESPRI/issues/29)) and explaination above
> * In the CPL and BOM files C7 is replaced into C145085 ? It is **1uF capacitor** with _same footprint_, so that would fit directly

> [!TIP]
> **V1 board**
> * If you are going to use the [solder guide for the connectors](https://github.com/kamilsss655/ESPRI/wiki/30-%E2%80%90-Hardware-and-connections#solder-guide), do _**not place C7 yet**_

* Go to [jlcpcb.com](https://cart.jlcpcb.com/quote) and `Add gerber file` **gerbers.zip**
* Select PCB Thickness **1.2** mm (that is what I recommend with the TRS connectors I used)
* Select _PCB Color_ to your liking (Select **Black** to match ESP Lolin board :) 
* Select _Remove Order Number_ to **Specify a location**
* Scroll below and Check **PCB Assembly** (Shift it to the right)
* PCBA Type "**Economic**"
* Assembly Side "**Bottum Side**"
* Tooling Holes "**Added by JLCPCB**"
* Check and Press Confirm
* You can have a look at Top and Bottum (Remark: presentation error, TEXT of Bottum seems to be _morrired_)
* Press `Next`
* Click `Add BOM File` and upload **BOM.csv**
* Click `Add CPL File` and upload **CPL.csv** 
* Press `Process BOM & CPL`
* Press `Continue` 
* Look Through components, see if something is missing or problematic. 
* Press `Next`
* Select **Bottum** view and check everything looks roughly good (rotations are already baked-in and should be correct). 
* Press `Next`
* Select and fill in some _**Product Description**_ and Press `Save to Cart`
* This gives you 5 (or more) SMD assembled ESPRI-boards. The only thing left to do is soldering on the TRS connectors (see next chapters below)
* The total bill is less than US$ 25 for 5 pieces plus tax and shipping from China.
* Press `Secure Checkout` and select shipping and payment method

> [!TIP]
> * Before paying look at `Shipping Method` for the desired method: _Global Standard Direct Line_ is the **cheapest**
> * Before ordering. Check for [COUPONS](https://jlcpcb.com/coupon-center?from=end)

<br>

# Solder guide
This is a handy tool to solder the 2.5 and 3.5 mm plugs on the ESPRI board

Design is from the AIOC-project and that is why the ESPRI PCB has the same PCB dimension

<img width="250" src="https://github.com/kamilsss655/ESPRI/assets/148579604/c945666c-67d9-4640-929c-0bd789ee41ab" hspace="30">

<br>

# How to solder the connectors
See the [How2 assemble at AIOC](https://github.com/skuep/AIOC#how-to-assemble) for solderings tip of the connectors

> [!TIP]
> To be able to use the soldering guide
> 
> * Remove the 2 lugs from the tool. Intended to align the AIOC PCB
> * Do not solder/ place C7 yet. In photo below the capacitors `C1,C4,C6 and C7` will be soldered after soldering the connectors

<img width="600" src="https://github.com/kamilsss655/ESPRI/assets/148579604/12306cd6-6585-48f0-b112-ca273163df27" hspace="30">

<br>

## Print it yourself or order online
* Download the 3D-print-file `k1-aioc-solder-guide.stl` [here](https://github.com/skuep/AIOC/blob/master/3d/k1-aioc-solder-guide.stl)

* At top right you see the button <img width="200" src="https://github.com/kamilsss655/ESPRI/assets/148579604/75a39226-1768-4e2c-8d54-036bdc81f454" hspace="30">

* Go2 https://jlc3dp.com/3d-printing-quote and select the file k1-aioc-solder-guide.stl

> [!TIP]
> Before paying look at `Shipping Method` for the desired method: _Global Standard Direct Line_ is the cheapest

