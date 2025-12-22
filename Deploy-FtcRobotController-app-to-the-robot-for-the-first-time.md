Once you have connected the to the robot via Wi-Fi and ADB, send the project to the robot:

<img width="425" height="39" alt="image" src="https://github.com/user-attachments/assets/e5dda5a5-404c-4aba-b4d6-19c12b6e39fc" />

* Select the robot as current device on the Device Dropdown in the center of the Andriod Studio title bar.
* Make sure `TeamCode` is selected as the current build configuration (to the right of the device you just set).
* Click the green Play button to the right of the build configuration.

Sometimes ADB will fail to connect or drop an existing connection, in which cas you will need to turn the robot off and on, wait for the Wi-Fi to connect, and then do an ADB connect again.  You will know this if:
* You see "No Devices" in the device dropdown.
* If you get a message saying the robot couldn't be found when trying to deploy.

If you get the message, "Successfully deployed" at the bottom of the screen, then congratulations!  You just sent your first program to the robot.