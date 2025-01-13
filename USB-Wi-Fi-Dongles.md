This is a list of Wi-Fi dongles that have been tested with ev3dev-stretch. Please add any device you may have. Please use the name listed by running `lsusb`, including the the USB vendor id and product id (the part that looks like 0000:0000).

# READ BEFORE YOU BUY!!!

Manufacturers may change the chipset in a dongle without changing the name on the package. Don't buy a dongle based on the name alone, it may not work! The numbers that really matters are the USB Vendor ID and Product ID (VID/PID). These are the numbers below that look like `0846:9030`.

Users have reported that new models of the popular Edimax EW-7811Un have a new USB ID **V2** (`7392:b811`) and no longer works out of the box. See [this issue](https://github.com/ev3dev/ev3dev/issues/1457) for more in formation and a link to a workaround.

The ASUS N10 Nano also appears to have switched to a different USB ID.

# Officially Supported Dongles

* `0846:9030 NetGear, Inc. WNA1100 Wireless-N 150 [Atheros AR9271]`
  * This is the "officially supported" adapter for the official LEGO firmware.
* `7392:7811 Edimax Technology Co., Ltd EW-7811Un 802.11n Wireless Adapter [Realtek RTL8188CUS]`
  * This adapter is also mentioned as compatible with the official LEGO firmware on the LEGO Education website.
* `0bda:8176 Realtek Semiconductor Corp. RTL8188CUS 802.11n WLAN Adapter`
  * At one time, there was [a Dexter Industries branded](https://www.dexterindustries.com/shop/wifi-dongle-for-raspberry-pi/) dongle available - their version has EP-N85008GS printed on the device itself.
  * As of 2024, there is a Netis branded "WF2120 Wireless N150 Nano USB Dongle" available on Amazon that uses this same USB ID.
  * The same chip is also present in "LogiLink WL0084A REV.A v.2.0 Nano".
  * It is not officially supported by LEGO, but is known to work with the official firmware since it uses the same chipset as the Edimax.

Built-in Wi-Fi on the Raspberry Pi 3 is also supported.

# Known Working Dongles

* `2357:0109 TP-Link TL WN823N RTL8192EU`
    * IMPORTANT: To enable the correct driver, you have to edit `/etc/modprobe.d/ev3.conf` and enable the blocklisted `rtl8xxxu` driver. See [this issue](https://github.com/ev3dev/ev3dev/issues/1610#issuecomment-1940015110). 

* `0b05:17ba ASUSTek Computer, Inc. N10 Nano 802.11n Network Adapter [Realtek RTL8192CU]`
  * This is the ASUS USB-N10 Nano adapter, similar to the Edimax

* `0bda:8172 Realtek Semiconductor Corp. RTL8191SU 802.11n WLAN Adapter`
  * This is a dongle with external antenna. 
    Text printed on the dongle:  IEEE802.11N 300M Wireless USB adapter

* `148f:5370 Ralink Technology, Corp. RT5370 Wireless Adapter`
  * This is a very small dongle with no identification

* `13b1:002f Linksys AE1000 v1 802.11n [Ralink RT3572]`
  * Although it doesn't work in EV3-G, it works in EV3Dev.

* `2001:3a02 D-Link Corp. DWL-G132 [Atheros AR5523]`
  * This is pretty big

* `2001:331b D-Link Corp. DWA-121 rev B1`
  * Very small and cheap device.
  * Supported by the rtl8188eu driver, but isn't detected yet by the driver supplied with the ev3dev-stretch beta.

    Workaround:  
    Create a new udev rule  
    `sudo nano /etc/udev/rules.d/99-dwa121.rules`  
    And add the following line:  
    `ACTION=="add", ATTRS{idVendor}=="2001", ATTRS{idProduct}=="331b", RUN+="/sbin/modprobe 8188eu" RUN+="/bin/sh -c 'echo 2001 331b > /sys/bus/usb/drivers/r8188eu/new_id'"`

* `1385:4250 Netgear, Inc WG111T`
  * This is also pretty big

* `0bda:0179 Realtek Semiconductor Corp. RTL8188ETV Wireless LAN 802.11n Network Adapter`

* `148f:7601 Ralink Technology, Corp. MT7601U Wireless Adapter`


# Known NOT Working Dongles

* `0df6:0079 Sitecom Europe B.V.`
  * This is a Sitecom model WLA-3001 v1001 (small print on the USB connector) Device is recognized, but no driver loaded.

# Additional Information

There is a list of Linux Wi-Fi drivers [here](https://wireless.wiki.kernel.org/en/users/drivers). If you have a device on this list and it doesn't seem to be working, let us know. We may just need to turn on the driver in the kernel configuration.