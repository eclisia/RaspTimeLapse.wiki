# Settings of Raspberry
Because, the final project will have not access to Keyboard/Display, all the setup configuration has been done with **headless** way.

First, get the last Raspbian OS and write it on SDCard with BalenaEtcher.
Then, open the _**Boot**_ directory SDCard in order to modify some files : it will enable:
* the SSH connection
* the Wifi automatic connection to your home Internet LAN

## Create a ssh file
Create a single ssh file (without extension).
Then paste it on Boot directory of the SDCard.
### Create Wifi configuration file
Create a simple file named : _**wpa_supplicant.conf**_
This file shall contains the following instructions:

```batch
country=fr
update_config=1
ctrl_interface=/var/run/wpa_supplicant
network={
    scan_ssid=1
    ssid="my_internet_box"
    psk="my_wpa_"
}
```

Then paste it on the root of Boot directory.

## Start the Raspberry
Unmount the SD card from the computer and install it inside the Raspberry & plug it/ power it.

Atfer few minutes, the rapsberry it up.
To check its IP, two ways : 
1. rely on the DNS feature : `ping raspberry-local -4` on terminal
2. check the IP from the Admin GUI of your Internet Lan box.

Update totally the system : update, upgrade, etc. and add package you need (or uninstall).
```
sudo apt update
sudo apt full-upgrade
```

## Enable Camera module
From the hardware interface of Raspberry, you need to enable the camera module : `sudo raspi-config`
Then in "Interface" menu, activate Camera (and VNC if you want remote desktop)

# The code

# Tips & Tools :)
## Backup of Raspberry
https://projetsdiy.fr/sauvegarder-cloner-carte-sd-raspberry-pi/