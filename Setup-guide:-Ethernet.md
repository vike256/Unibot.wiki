# Setup guide: Ethernet

## Download and install Arduino IDE

[Guide: Download and install Arduino IDE](/vike256/Unibot/wiki/Guide#download-and-install-arduino-ide)

## Setup

1. Connect the ethernet shield to the same network as your PC (Ethernet cable from the shield to either the PC or your router)
2. Connect the board to your PC with an USB cable
3. Open `Unibot/src/microcontroller/ethernet/ethernet.ino` in Arduino IDE
4. Go to `Tools > Board` and select the board you are using
5. Go to `Tools > Port` and select the correct port
6. In `ethernet.ino` change `mac` to your ethernet shield's MAC address
7. Change `ip` to the same as your IP but replace the last value with a value that is not being used in the network
8. Click `Upload`

## Config

Set `type = socket` in the `[communication]` section of `config.ini`.

Set `microcontroller_ip` to the board's IP address.

## Run Unibot

[Guide: Run Unibot](/vike256/Unibot/wiki/Guide#run-unibot)
