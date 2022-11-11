Here you will only find information about the configuration of the parameters, but not about the basic structure of the network. You can find this information under [Network connection](Manual-Network-connection), [Webserver](Manual-Webserver) and [Rest server](Manual-Rest-server).

Connection to the network offers the following advantages:
* Management of devices and measurement data via the company network or via the internet. Dashboards or process automation or integration into your business solution ...
* Automatic and high-precision synchronization of time and date
* Install updates directly from the internet

> Please note that network configurations can only be carried out in consultation with your IT or network administrator.

![Picture](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2012%20-%20github.png)
* 1 - Previous screen
* 2 - (De)activate the wired network (LAN)
* 3 - LAN configuration
* 4 - (De)activate connection to the company network via WLAN (WIFI)
* 5 - WIFI configuration
* 6 - (De)activate the _**Korrostop4.0**_ provides WLAN (ACCESS POINT)
* 7 - ACCESS POINT configuration
* 8 - (De)activate the _**Korrostop4.0**_ WEB server (provides measured data as WEB page)
* 9 - (De)activate the _**Korrostop4.0**_ server (provides measurement data via a REST interface over HTTP)
* 10 - (De)activate self-designed WEB pages stored on SD card. (currently not available)
* 11 - server (provides measurement data via a REST interface over HTTP)

> If WEB server is enabled, the REST server must also be enabled.

### You can access the following screen via '* 3 - LAN configuration':

![Picture](https://github.com/easymetal/Korrostop4.0-EN/blob/master/Images/pgNetworkLAN_small.jpg)
* 1 - Previous screen
* 2 - Host name (accessibility of this device via the LAN network interface)
* 3 - If an IP address is entered here, a fixed IP is used instead of a dynamic one (DNS server). **See also note at the end of this page! **
* 4 - See also note at the end of this page! 
* 5 - Network mask (only for fixed IP address)

### You can access the following screen via '* 5 - WIFI configuration':

![Picture](https://github.com/easymetal/Korrostop4.0-EN/blob/master/Images/pgNetworkWIFI_small.jpg)
* 1 - Previous screen
* 2 - Host name (accessibility of this device via the LAN network interface)
* 3 - WiFi SSID (name)
* 4 - WiFi password
* 5 - If an IP address is entered here, a fixed IP is used instead of a dynamic one (DNS server). **See also note at the end of this page!**
* 6 - Gateway (only for fixed IP address)
* 7 - Network mask (only for fixed IP address)
* 8 - Automatic search of all accessible WiFi networks

### You can access the following screen via '* 8 - Automatic search of all available WiFi networks':

![Picture](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2014%20-%20github.png)
* 1 - Previous screen
* 2 - List of WiFi networks found 
    * 3 - Name 
    * 4 - Encryption method
    * 5 - Signal strength (e.g. here: -83 is further away and with a weaker signal than -64)
* 6 - Scroll one page up the list
* 7 - Select a WiFi network and return to the previous screen (will be taken over in SSID)
* 8 - Scroll one page down the list
* 9 - Consecutive number
* 10 - Number of WiFi networks in this list

### You can access the following screen via '* 7 - ACCESS POINT configuration':

![Picture](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/network%20-%20github.png)
* 1 - Previous screen
* 2 - Host name (accessibility of this device via the individual ACCESS POINT)
* 3 - WiFi SSID (name)
* 4 - WiFi SSID (name)
* 5 - Authentication methods for individual ACCESS POINT
* 6 - If an IP address is entered here, a fixed IP is used instead of a dynamic one (DNS server). **See also note at the end of this page!**
* 7 - Gateway (only for fixed IP address)
* 8 - Network mask (only for fixed IP address)

> **Fixed IP addresses can cause interference with all the computers in the entire network. The configuration of fixed IP addresses is only permitted upon approval from your in-house IT department!** Exception: the individual ACCESS POINT - is its own network.

> Please note that when setting a **fixed IP address, the gateway and the net mask** must also be changed.

> **Information on device name or host name**
> 
> On delivery, the serial number (IT subject: MAC address) with the prefix **KS4_** is used (by leaving this field empty). The device name can be changed. (E.g. to the name of the EDM machine) This name is also used for accessibility via the network (IT subject: hostname). It is possible to overwrite the name for each network channel.