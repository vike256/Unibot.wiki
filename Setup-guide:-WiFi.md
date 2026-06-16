# Setup guide: WiFi

## Download and install Arduino IDE

[Guide: Download and install Arduino IDE](/vike256/Unibot/wiki/Guide#download-and-install-arduino-ide)

## Wi-Fi setup

Both the PC and board need to be on the **same Wi-Fi network**.

- In `wifi.ino`, change `ssid` and `password` to match your home/work Wi-Fi
- Click `Upload`

## Check board IP

- Power on the board (via USB or battery)
- Find the IP address:
  - Check your **router admin page** (usually `192.168.1.1` or `192.168.0.1`)
  - Or run `arp -a` in Windows Command Prompt
  - Or use a network scanner like Advanced IP Scanner
- The IP may reset every time the board reconnects. Remember to update `microcontroller_ip` in `config.ini` if it changes.

## Alternative: Windows Mobile Hotspot

If you don't have a shared Wi-Fi network, use Windows Mobile Hotspot:

- Set up Windows Mobile hotspot
  - Set your own Wi-Fi name and password
  - Set band to 2.4 GHz

![Image](https://camo.githubusercontent.com/0947c2683657c33cc7d5680865cf84d3d4297a0c42cc42bb9a23bd2b65edad1f/68747470733a2f2f692e696d6775722e636f6d2f47686830616b612e706e67)

- Set up sharing with your main connection:
  - Turn on Windows Mobile hotspot
  - Go to `Control Panel\Network and Internet\Network Connections`
  - Go to your main network's properties
  - Go to `Sharing`
  - Turn on `Allow other network users to connect through this computer's Internet connection`
  - Select your Wi-Fi hotspot from the dropdown
  - Click `OK`

![Image](https://camo.githubusercontent.com/b93e7160a39a79bfd45bcd642a677f824fc6c1dbf90b31fca2190cfd39650282/68747470733a2f2f692e696d6775722e636f6d2f6b48583030424e2e706e67)

- In `wifi.ino`, change `ssid` and `password` to match the hotspot
- Click `Upload`
- Open Mobile hotspot settings
- You should see the board and its IP in the connected devices

## Config

Set `type = socket` in the `[communication]` section of `config.ini`.

Set `microcontroller_ip` to the board's IP address.

## Run Unibot

[Guide: Run Unibot](/vike256/Unibot/wiki/Guide#run-unibot)
