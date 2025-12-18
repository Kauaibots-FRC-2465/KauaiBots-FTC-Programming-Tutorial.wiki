In order to **build** the **FtcRobotController** program from the source files and **deploy** them to your robot, you must connect to the robot via WiFi and run the Android Debug Bridge program.  If you are setting up a new robot, you'll need to [configure its Control Hub](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/managing_control_hub/Managing-a-Control-Hub.html#) before you can connect to it.

Since we will want to use the internet at the same time we are working with the robot, it's best to use an external Wi-Fi adapter to connect to the robot.

* Make sure your USB Wi-Fi adapter is installed.
* In the bottom right corner, click the Wi-Fi icon.
* Click the blue right arrow next to the Wi-Fi name.
* Click the drop box and select the second Wi-Fi adapter.  It is usually named something like Wi-Fi 2.
* Select the Wi-Fi that for the robot you are connecting to, in this case `20311-RC`
* Click **Automatically connect** to save time in the future.
* Enter the Wi-Fi password `Voyagers`
* After connecting, you will get an **Internet unavailable** message for the connection.  This is normal.
* In the bottom left corner of Android Studio, click the **terminal** (console) button.  It looks like <img width="34" height="39" alt="image" src="https://github.com/user-attachments/assets/545ad623-bf23-4d2f-b65b-95537bb5ebf3" />
* In the terminal window, type: `adb connect 192.168.43.1:5555`
* * `adb` is the filename for the program **Android Debug Bridge**
* * connect is a command given to Android Debug Bridge to connect to your robot
* * 192.168.43.1 is the internet IP address of the robot.  Each device on the internet (usually) has one IP address.
* * 5555 is the port to connect to.  Different programs use different ports.  5555 is the port number for ADB.

In the future you can just press up-arrow in the terminal window to "remember" the adb connect line without having to retype it.  Each time you press up-arrow you will go back one command.

Note: if adb cannot connect, or if you when you are deploying Android Studio says you cannot connect to the robot, you may need to turn the robot off, on, and follow this procedure again.  Unfortunately, the Android Debug Bridge can be flakey at times, and you will find it necessary to reset the robot now and then to get it working.