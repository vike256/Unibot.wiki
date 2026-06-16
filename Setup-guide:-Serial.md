# Setup guide: Serial

## Download and install Arduino IDE

[Guide: Download and install Arduino IDE](/vike256/Unibot/wiki/Guide#download-and-install-arduino-ide)

## Upload ino file

1. Connect the board to the PC
2. Open `Unibot/src/microcontroller/serial/serial.ino` in Arduino IDE
3. Go to `Tools > Board` and select the board you are using
4. Go to `Tools > Port` and select the correct port
5. Click `Upload`

## Config

Set `type = serial` in the `[communication]` section of `config.ini`.

Set `com_port` to your board's COM port number.

## Run Unibot

[Guide: Run Unibot](/vike256/Unibot/wiki/Guide#run-unibot)
