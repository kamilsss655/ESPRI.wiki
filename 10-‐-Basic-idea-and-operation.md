[<img align="left" width="175" src="https://github.com/kamilsss655/ESPRI/assets/148579604/83de214a-4714-4007-989e-d879d178eb4d">](https://github.com/kamilsss655/ESPRI/wiki/90-%E2%80%90-Updates-on-this-Manual)
<br>
[<img align="right" width="270" src="https://github.com/kamilsss655/ESPRI/assets/148579604/8953f6ab-02af-43ee-af09-0419a5870126">](https://github.com/kamilsss655/ESPRI/wiki)

<br>

# ESPRI
ESPRI (ESP Radio Interface) project providing extended functionalities to ham radios. 

<br>

<br>

## Block diagram
<img width="700" src="https://github.com/kamilsss655/ESPRI/assets/148579604/052acb2e-83a6-4268-8527-4f5b48c3f5c1" hspace="10" >


The main goal of this project is to extend functionalities of ham radios with addition of a small PCB board that contains ESP32 microcontroller.

As such following features would be enabled:

* time domain scrambling (based on the [HEKTOR 128](http://jtxp.org/tech/hektor_en.htm) project)
* custom digital modes (modulated and demodulated by the ESP chip)
  * more advanced messaging
    * could be served as webpage by the esp chip itself
    * or have a mobile client as Meshtastic
* wireless UART connection to the radio
* turning any radio into IoT device via JSON API served from the ESP

The physicial inteface layer between the ESPRI and the host radio will be through the Kenwood connector.

The audio input and output (for the means of time domain scrambling) would be through the Kenwood connector.

