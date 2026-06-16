# Guide

## Setup specific guides

- [Serial](/vike256/Unibot/wiki/Setup-guide%3A-Serial)
- [Wi-Fi](/vike256/Unibot/wiki/Setup-guide%3A-WiFi)
- [Ethernet](/vike256/Unibot/wiki/Setup-guide%3A-Ethernet)

Not using any external hardware? Just hop straight into updating the [config](#Config).

## Download and install Arduino IDE

❗ **THIS STEP IS ONLY REQUIRED IF YOU ARE USING EXTERNAL HARDWARE TO SEND MOUSE INPUT**

- Go to [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)
- Download and install the latest Arduino IDE version (2.x.x)
- If you are using a board with a RP2040 chip (fe. Raspberry Pi Pico): [RP2040 board setup for Arduino IDE](/vike256/Unibot/wiki/RP2040-board-setup-for-Arduino-IDE)

## Config

### Communication

- `type` is the input method used for mouse control.
  - `winapi` to use WinApi calls for mouse input
  - `interception_driver` to use the Interception driver for mouse input ([https://github.com/oblitum/Interception](https://github.com/oblitum/Interception))
  - `serial` to use serial communication with a microcontroller
  - `socket` to use ethernet or Wi-Fi with a microcontroller
- `microcontroller_ip` - IP address of the microcontroller (only for `socket`)
- `microcontroller_port` - Port number (only for `socket`)
- `com_port` - COM port number for serial communication (only for `serial`)

### Aim

- `screen_center_offset` moves the fov according to the offset  
  ![image(offset = 20)](https://camo.githubusercontent.com/9776e552c901b969971ca07b2a2b35ed2c64250cb2f6daffc39f93597c406a3b/68747470733a2f2f692e696d6775722e636f6d2f6e4961474a434d2e706e67)  
  Image: offset = 20
- `aim_smoothing_factor` sets the value used for calculating smoothess for the aimbot
  - Value should be between 0 and 1
- `speed` adjusts the mouse movement amount
  - This value depends on your hardware, dpi, and in-game sensitivity. Try to find a value that works for you
  - Decrease if aim is jittery
- `y_speed_multiplier` multiplies the speed for movements on the y-axis
- `aim_height` determines the vertical position of the aim
  - Value should be between 0 and 1
  - Value `0.5` aims at the center of the target  
    ![image(aim_height = 0.9)](https://camo.githubusercontent.com/46fc4133bafa621c02d6905650fa6aa97873bd1ea2f67b3f6ff7d58576471d18/68747470733a2f2f692e696d6775722e636f6d2f354550714349342e706e67)  
    Image: aim_height = 0.9

### Screen

- `group_close_target_blobs_threshold` sets the threshold used for detecting shapes on the screen  
  Image with `detection_threshold = 1, 1`  
  ![image(detection_threshold = 1, 1)](https://camo.githubusercontent.com/e82399868b8e5421b80a52c94ac690faea20098d0e31a905d7f65a0351a35eae/68747470733a2f2f692e696d6775722e636f6d2f4638746b6274662e706e67)  
  Image with `detection_threshold = 3, 3`  
  ![image(detection_threshold = 3, 3)](https://camo.githubusercontent.com/cfaa25bdf00081bc9cccd4793421620646a809bdb099673f790eec9742c28d25/68747470733a2f2f692e696d6775722e636f6d2f433365364e62322e706e67)
  
- `upper_color` and `lower_color` are used for target detection
  
  - See [Finding target color range](/vike256/Unibot/wiki/Finding-target-color-range)
- `capture_fov_x` and `capture_fov_y` set the width and height of the target detection area that is in the center of the screen
  
- `aim_fov_x` and `aim_fov_y` set the width and height of the aiming area  
  ![image(shape_aim_fov_x/y)](https://camo.githubusercontent.com/0184d1553919ae0b4efb257c0eefdd615318bd30836dc6b1d53d1e26cce1520b/68747470733a2f2f692e696d6775722e636f6d2f5276354e55556b2e706e67)
  
- `max_loops_per_sec` is the target "fps" Unibot will run
  
  - Lower this to lower CPU usage
  - Usually shouldn't be higher than your monitor's refresh rate
- `auto_detect_resolution`
  
  - `true` to detect your monitors resolution automatically
  - `false` if auto detection is not working
    - `resolution_x` your resolution width
    - `resolution_y` your resolution height

### Recoil

- `mode` is the recoil method used
  - `move` for games where the bullet always hits the center of the screen
    - `recoil_x` and `recoil_y` set the move speed
  - `offset` for games where the recoil goes above crosshair
    - `recoil_y` increases aiming offset when left button is pressed
    - `max_offset` is the maximum offset the recoil can have
    - `recover` sets how fast the recoil recovers when left button is not pressed

### Trigger

- `trigger_delay` delays the triggerbot click
  - `trigger_randomization` adds a randomized 0-*x* ms delay
- `trigger_threshold` is the value used to check if a target is close enough to the center of the screen.
  - Using values below 8 will have false positives when crosshair is close to a target.

### Rapid fire

- `target_cps` sets the maximum clicks per second

### Key binds

Keys are read as their keycode value ([Windows Virtual-Key Codes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes))

- `key_reload_config` reloads the config
  - F1 by default
- `key_toggle_aim` toggles aimbot
  - F2 by default
- `key_toggle_recoil` toggles recoil
  - F3 by default
- `key_exit` closes Unibot
  - F4 by default
- `key_trigger` activates the triggerbot while holding
  - Mouse5 by default
- `key_rapid_fire` activates rapid fire while holding
  - Mouse4 by default
- `aim_keys` sets aimbot on when any of the keys is pressed
  - `off` sets aimbot to be always on
  - Mouse1 and mouse2 by default

### Debug

- `enabled`
  - `true` enables debug mode
- `always_on`
  - `true` makes the debug display update even while aimbot and triggerbot are not in use
- `display_mode` sets the FOV area image used for debugging
  - `game` displays the normal image
  - `mask` displays targets in white on a black background
- `debug_fullscreen_capture`
  - `true` captures the entire screen for the debug overlay (expensive)
  - `false` shows only the FOV region (much faster, saves CPU/GPU)

## Run Unibot

- Install requirements `pip install -r requirements.txt`
- Run `main.py` just like you would run any other Python script

```bash
python main.py
```
