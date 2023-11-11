## Setup specific guides
[[Serial|Setup-guide:-Serial]]  
[[Wi-Fi|Setup-guide:-WiFi]]  
[[Ethernet|Setup-guide:-Ethernet]]  
Not using any external hardware? Just continue reading this page.   

## Download and install Arduino IDE
❗ **THIS STEP IS ONLY REQUIRED IF YOU ARE USING EXTERNAL HARDWARE TO SEND MOUSE INPUT**
- Go to https://www.arduino.cc/en/software
- Download and install the latest Arduino IDE version (2.x.x)
- If you are using a board with a RP2040 chip (fe. Raspberry Pi Pico): [[RP2040 board setup for Arduino IDE|RP2040-board-setup-for-Arduino-IDE]]

## Config
### Communication
- `type` is the communication type used.  
    - `none` to use WinApi calls for mouse input
    - `driver` to use the Interception driver for mouse input (https://github.com/oblitum/Interception)
    - `serial` to use serial communication  
        - `com_port` is the COM port of your board
    - `socket` to use ethernet or Wi-Fi  
        - `ip` is the IP of your board
        - `port` is the port of your board

### Screen
- `detection_type` is the target detection type used
    - `pixel` detects target pixels on screen and aims at the nearest pixel  
    ❗ **PIXEL DETECTION USES THE PIXEL CLOSEST TO THE CENTER OF THE SCREEN TO AIM. DO NOT USE A CROSSHAIR THAT BLOCKS PIXELS IN THE CENTER OF THE SCREEN. TRIGGERBOT ONLY SHOOTS WHEN THE CENTER PIXEL IS THE TARGET COLOR.**  
![image(detection_type = pixel)](https://i.imgur.com/F8tkbtf.png)
    - `shape` detects shapes on screen and aims at the nearest shape  
![image(detection_type = shape)](https://i.imgur.com/C3e6Nb2.png)
- `upper_color` and `lower_color` are used for target detection 
    - See [[Finding target color range|Finding-target-color-range]] 
- `fov_x` and `fov_y` set the width and height of the target detection area that is in the center of the screen  
- `shape_aim_fov_x` and `shape_aim_fov_y` set the width and height of the aiming area when using `detection_type = shape`  
![image(shape_aim_fov_x/y)](https://i.imgur.com/kLQn3TT.png)
- `fps` is the target fps Unibot will run  
    - Lower this to lower CPU usage
    - This setting should not be higher than your monitor's refresh rate  
- `capture_method` sets the library used for screengrab
    - `dxcam` is the default and faster method
    - `mss` tends to be slower but is more compatible  
    ❗ **TRY SETTING THIS TO `mss` IF UNIBOT IS NOT WORKING**
    
- `auto_detect_resolution`
    - `true` to detect your monitors resolution automatically
    - `false` if auto detection is not working
        - `resolution_x` your resolution width
        - `resolution_y` your resolution height

### Aim
- `offset` moves the fov according to the offset  
![image(offset = 20)](https://i.imgur.com/nIaGJCM.png)  
Image: offset = 20
- `smooth` sets the value used for calculating smoothess for the aimbot  
    - Value should be between 0 and 1
- `speed` adjusts the mouse movement amount
    - This value depends on your hardware, dpi, and in-game sensitivity. Try to find a value that works for you
    - Decrease if aim is jittery
- `x_multiplier` divides the y-axis movement amount
- `aim_height` determines the vertical position of the aim  
    - Value should be between 0 and 1
    - Value `0.5` aims at the center of the target  
![image(aim_height = 0.9)](https://i.imgur.com/5EPqCI4.png)  
Image: aim_height = 0.9


### Recoil
- `mode` is the recoil method used
    - `move` for games where the bullet always hits the center of the screen
        - `recoilX` and `recoilY` set the move speed
    - `offset` for games where the recoil goes above crosshair
        - `recoilY` increases aiming offset when left button is pressed
        - `max_offset` is the maximum offset the recoil can have
        - `recover` sets how fast the recoil recovers when left button is not pressed

### Trigger
- `trigger_delay` delays the triggerbot click
    - `trigger_randomization` adds a randomized 0-_x_ ms delay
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
- `display_mode` sets the FOV area image used for debugging
    - `game` displays the normal image
    - `mask` displays targets in white on a black background


## Run Unibot
Requirements:
- Python (3.10 or higher)  
https://www.python.org/downloads/
- pip  
https://pip.pypa.io/en/stable/installation/

To setup Unibot:
- Open `Unibot` folder in terminal
- Use command `pip install -r requirements.txt`

To run Unibot:
- Run `run.bat`  
**Or** just run `Unibot/src/main.py` with Python