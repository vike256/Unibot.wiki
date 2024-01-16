### I can't get it to work!!!
- Check the guide.
- For testing use a game that does not have an anti-cheat. Certain anti-cheats block weird mouse inputs.
- Check the debug display.

### Aim assist turns on when using triggerbot or rapid fire
- You have mouse1 set as an aim key, therefore clicks made by the cheat will trigger the aim assist on.  

### Jittery aim
- Jittering is a combination of low framerate and a high speed variable in the config  
- A high speed in the config will also cause the aim to circle around the target  

### Do I need to spoof my board?
- Certain anti-cheats may blocks mouse input from external hardware such as Arduinos. "Spoofing" or changing the board's indentifiers may bypass that problem.

### Will I get banned from X game by using this?
- Yes, if it's against the game's rules to use these kind of tools.  

### ConnectionRefusedError: [WinError 10061]
- You probably have an already used IP in the .ino-file.  

### Fatal error: pins_arduino.h: No such file or directory
- Check that you have the right board and port selected in Arduino IDE. This can also happen if you did something wrong with boards.txt.

### OSError: exception: access violation writing 0xX
- From what I googled it seems like a issue with the DXCam library. Try switching capture_method to mss.
- Also someone mentioned that updating Python to 3.11.4 or newer fixed it.

### Aimbot aims between multiple targets
- A downside of colorbots.
- Can be mitigated by adjusting `detection_threshold` and color range.