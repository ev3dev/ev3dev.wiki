### This page is for blueman, bluetooth manager.
In Archlinux, you have to execute a few things before [Connecting to the Internet via Bluetooth ](http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-bluetooth/).

cf.[bluetooth](https://wiki.archlinux.org/index.php/bluetooth)
1. Make sure that "btusb" kernel module is loded
2. Do ``$ pacman -Syy``
3. Install these packages:

````
networkmanager
bluez
bluez-util
bluez-tools
blueman 
netctl
net-tools
dnsmasq
````

4. Follow [Connecting to the Internet via Bluetooth ](http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-bluetooth/) after 

If you cannot connect, let me know.