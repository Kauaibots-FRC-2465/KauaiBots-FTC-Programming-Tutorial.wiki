In order to **build** the **FtcRobotController** program from its source files and **deploy** them to your robot, you must connect to the robot via Wi-Fi and run the Android Debug Bridge program on Windows.  If you are setting up a new robot, you'll need to [configure its Control Hub](https://ftc-docs.firstinspires.org/programming_resources/shared/managing_control_hub/Managing-a-Control-Hub.html#) before you can connect to it.

Since we will want to use the internet at the same time we are working with the robot, it's best to use an external Wi-Fi adapter to connect to the internet while you use your main wifi to connect to the robot.

* Make sure your USB Wi-Fi adapter is installed and the robot has a battery and is turned on.
* In the bottom right corner of Windows, click the Wi-Fi icon
<img width="227" height="44" alt="image" src="https://github.com/user-attachments/assets/805ff950-755d-49ee-8083-5eed36507dac" />

* Click the blue right arrow next to the Wi-Fi name.  (Windows 11)
<img width="175" height="120" alt="image" src="https://github.com/user-attachments/assets/c9eac6d4-c7e6-4fb5-b461-a2b7c9729fde" />

* Click the dropdown menu and select the second Wi-Fi adapter.  It is usually named something like Wi-Fi. 
<img width="365" height="114" alt="image" src="https://github.com/user-attachments/assets/31ef5ad8-3ad7-4b30-a0f0-7e0406c3fdee" />
<img width="373" height="116" alt="image" src="https://github.com/user-attachments/assets/42452663-3feb-462c-bb42-2f081c5df323" />

* Select the Wi-Fi for the robot you are connecting to, in this case `20311-RC`

<img width="367" height="191" alt="image" src="https://github.com/user-attachments/assets/2873f6c5-7e62-449a-bbc0-eb582c47ed53" />

* Click **Connect automatically** so the computer reconnects if the robot is power-cycled, and then click **Connect**.
<img width="298" height="81" alt="image" src="https://github.com/user-attachments/assets/eefde0ab-e016-4460-9261-512d8e1da351" />

* Enter the Wi-Fi password `Voyagers`
* After connecting, you will get an **Internet unavailable** message for the connection.  This is normal.
* In the bottom left corner of Android Studio, click the **Terminal** (console) button.

<img width="45" height="284" alt="image" src="https://github.com/user-attachments/assets/8551b62f-3145-4c7d-86b9-76e36f35bd13" />

* In the terminal window, type: `adb connect 192.168.43.1:5555`
  * `adb` is the filename for the program **Android Debug Bridge**
  * `connect` is a command given to Android Debug Bridge to connect to your robot
  * `192.168.43.1` is the network IP address of the robot.  Each device on the network (usually) has one IP address.
  * `5555` is the port to connect to.  Different programs use different ports.  5555 is the port number for ADB.

In the future you can just press up-arrow in the terminal window to "remember" the adb connect line without having to retype it.  Each time you press up-arrow you will go back one command.

_Note_: if adb cannot connect, or if later Android Studio says it cannot connect to the robot, you may need to turn the robot off and on, and follow this procedure again.  Unfortunately, the Android Debug Bridge can be flakey at times, and you will find it necessary to reset the robot now and then to get it working.

<img width="1381" height="120" alt="image" src="https://github.com/user-attachments/assets/e66941d5-62b4-45c8-9a19-5a55e65dc3cb" />