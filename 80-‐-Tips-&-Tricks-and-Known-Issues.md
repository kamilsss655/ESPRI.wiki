<br>

[<img align="right" width="270" src="https://github.com/kamilsss655/ESPRI/assets/148579604/8953f6ab-02af-43ee-af09-0419a5870126">](https://github.com/kamilsss655/ESPRI/wiki)

# Tips & Tricks

* Not Yet 

* Just ENJOY the hobby. Even at diner ;-)
<img width="300" src="https://github.com/kamilsss655/ESPRI/assets/148579604/175083a2-e827-4ae0-ae13-39a7dd0007a2" hspace="40" >

## NEW IP-address when connect to local network

This is NOT a BUG, but works a designed. 

When ESP is connected in your home network, it receives a new IP-address from your router/modem.

To find out this IP-address look at the logging... via `Console` that is available in  [`🗲ESP-launchpad🗲`](https://espressif.github.io/esp-launchpad/). 

- First press _Connect_ and select right _Com-port._ 
- Than select _Console_
- You might have to press **_Reset Device_** and **_Confirm_** in that screen, to restart ESP 
- read logging in Console-screen

There you can see under what `(new) ip-adress` the ESP is connected in `your home-network`

- Look for GREEN LINE with **esp_netif_handlers: sta ip:** 
or
- GREEN LINE with **HW/WIFI: got ip:**

You can also have a look in your router-modem.

p.s. 
- You can always reprogram the ESP, and try again
- Double check always Home SSID and Password

![Schermafbeelding 2024-05-20 201651](https://github.com/kamilsss655/ESPRI/assets/148579604/15a2d6d8-b1bd-4b83-982f-79fe136fc7b1)


# Known Issues

* Not Yet 