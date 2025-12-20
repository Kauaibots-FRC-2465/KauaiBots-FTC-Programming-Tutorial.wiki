Once you have connected the to the robot via Wi-Fi and ADB, send the project to the robot:

* Make sure the robot is selected as the current device on the Device Dropdown in the center of the Andriod Studio title bar.
  * If ADB connect hasn't worked, you will see "No Devices" in the device dropdown.  Turn the robot off and on and try to reconnect.
* Make sure `TeamCode` is selected as the current build configuration (to the right of the device you just set).
* Click the green Play button to the right of the build configuration.

<img width="336" height="29" alt="image" src="https://github.com/user-attachments/assets/2f23bb58-b012-4554-a4fa-40ac5dc4b029" />

If you get a message saying the robot couldn't be found, you'll need to turn the robot off, back on, wait for Wi-Fi, and reconnect using ADB to try again.

If you get the message, "Successfully deployed" at the bottom of the screen, then congratulations!  You just sent your first program to the robot.