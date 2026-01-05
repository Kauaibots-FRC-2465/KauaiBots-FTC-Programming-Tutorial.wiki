Once you have connected the to the robot via Wi-Fi and ADB, send the project to the robot:

* Select "REV Robotics Control Hub v1.0" as current device on the Device Dropdown in the center of the Android Studio title bar.
* Make sure `TeamCode` is selected as the current build configuration (to the right of the device you just set).
* Click the green "restart" button to the right of the build configuration.

<img width="425" height="39" alt="image" src="https://github.com/user-attachments/assets/e5dda5a5-404c-4aba-b4d6-19c12b6e39fc" />

In the build window (with the blue hammer icon selected at bottom left), you should see the message `BUILD SUCCESSFUL` followed by a series of messages at the bottom right, (e.g.: `Launching on devices`).  Once fully deployed, you should get a `Install successfully finished ...` popup at the bottom.

<img width="912" height="243" alt="image" src="https://github.com/user-attachments/assets/882d8b18-311a-4bdd-b937-794cf59ca947" />

<img width="350" height="62" alt="image" src="https://github.com/user-attachments/assets/f13678b2-975a-484f-858f-87fc559593dd" />


Sometimes ADB will fail to connect or drop an existing connection, in which case you will need to turn the robot off and on, wait for the Wi-Fi to connect, and then do an ADB connect again.  You will know this if:
* You see "No Devices" in the device dropdown.
* If you get a message saying the robot couldn't be found when trying to deploy.

If you get the message, "Successfully deployed" at the bottom of the screen, then congratulations!  You just sent your first program to the robot.