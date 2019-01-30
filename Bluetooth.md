### Getting Blueman to Work on Linux(especially Archlinux)

In Archlinux, you have to execute a few things before [Connecting to the Internet via Bluetooth](http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-bluetooth/).  
If you get exception error in blueman>Local Service, This page may help you solve it.
  
**cf.**  
[bluetooth(Arch)](https://wiki.archlinux.org/index.php/bluetooth)  
[blueman(Arch)](https://wiki.archlinux.org/index.php/Blueman)  
[blueman_issue#863](https://github.com/blueman-project/blueman/issues/863)  
    
1. Make sure that "btusb" kernel module is loded
2. Do ``$ pacman -Syy``
3. Install these packages:

    ```
    networkmanager
    bluez
    bluez-util
    bluez-tools
    blueman 
    netctl
    net-tools
    dnsmasq
    ```

    **NOTE**: According to blueman developer, blueman also supports `ip` command from `iproute2` package.

4. Follow [Connecting to the Internet via Bluetooth ](http://www.ev3dev.org/docs/tutorials/connecting-to-the-internet-via-bluetooth/) after 

Of course, welcome to revise! (by @aacco)