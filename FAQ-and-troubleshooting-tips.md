### I can't get it to work!!!
- Check the guide.
- For testing use a game that does not have an anti-cheat. Certain anti-cheats block weird mouse inputs.
- Check the debug display.

### Why does my mouse move when using triggerbot or rapid fire?
- You have mouse1 set as an aim key. Clicks made by the cheat trigger the aimbot on.

### Why is the aimbot jittery and circles around the target?
- Lower your speed.

### Do I need to spoof my board?
- Certain anti-cheats may blocks mouse input from external hardware such as Arduinos. "Spoofing" or changing the board's indentifiers may bypass that problem.

### Will I get banned using this?
- Yes. If it's against the game's rules to use these kind of tools, you will get banned if you get detected.

### I can't connect to the board!!! (ConnectionRefusedError: [WinError 10061])
- You probably have an already used IP in the .ino-file. You should not reuse the ethernet shield IP as the socket IP. Check the guide.

### I can't upload script!!! (Fatal error: pins_arduino.h: No such file or directory)
- Check that you have the right board and port selected in Arduino IDE. This can also happen if you did something wrong with boards.txt.

### OSError: exception: access violation writing 0xX
- From what I googled it seems like a issue with the DXCam library. Try switching capture_method to mss.
- Also someone mentioned that updating Python to 3.11.4 or newer fixed it.

### Aimbot aims between multiple targets
- A downside of colorbots.
- Can be mitigated by adjusting `detection_threshold` and color range.