# Guideline
## Settings of Raspberry
Because, the final project will have not access to Keyboard/Display, all the setup configuration has been done with **headless** way.

First, get the last Raspbian OS and write it on SDCard with BalenaEtcher.
Then, open the _**Boot**_ directory SDCard in order to modify some files : it will enable:
* the SSH connection
* the Wifi automatic connection to your home Internet LAN

### Create a ssh file
Create a single ssh file (without extension).
Then paste it on Boot directory of the SDCard.
### Create Wifi configuration file
Create a simple file named : _**wpa_supplicant.conf**_
This file shall contains the following instructions:
''' 
>    country=fr
>    update_config=1
>    ctrl_interface=/var/run/wpa_supplicant
>    network={
>        scan_ssid=1
>        ssid="Livebox-7DFC"
>        psk="xAY6oVdkkWqwfjfxEe"
>        }
'''