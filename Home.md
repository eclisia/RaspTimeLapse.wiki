# Introduction 
Small project to implement a TimeLapse feature inside a random Raspberry.
Nothing else that a concatenation a numerous information from official documentation & tutorial

# Project feature & resume
## First version
Only implementation of TimeLapse feature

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
###