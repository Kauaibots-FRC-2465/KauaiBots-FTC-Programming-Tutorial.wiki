Each robot's Control Hub has one or more **Robot Configurations** that describe the motors and sensors attached to the Control Hub and the Expansion Hub.  Usually, you create one Robot Configuration per competition year.  Only one Robot Configuration can be active at a time, and when you add a motor or a servo or a camera or a sensor to your robot, you also have to add it to the Robot Configuration that is currently being used or create a new Robot Configuration.

Each motor or sensor you add to the Robot Configuration must have a type and a name, and it is **_extremely important_** that you name these devices correctly.  The exact name you choose doesn't matter, but you must use the exact same name in your code, or your program won't be able to find the device.  Thus, you must write down the name exactly as it is written in the Robot Configuration, including any underscores, spaces, or capital letters.  If you misname a motor, it can cause big problems later.  For instance, if the _front right_ motor is attached to port 1 of the Control Hub, and you name the device on port 1 of the Control Hub in the Robot Configuration as, `rearRight`, then the robot might still drive straight, might even properly turn to the right or left, but it won't strafe correctly!  Misnamed motor problems can be surprisingly hard to track down, and getting it wrong now can cost you days of confusion later.  So be sure you get it right!

A special note about the **GoBilda PinPoint Localization Computer**: don't attach it to I2C port 0.  Supposedly, this can cause conflicts with the Inertial Measurement Unit (IMU), at least according to some people.  I haven't had a chance to verify this claim, but there's no reason not to avoid port 0.

Read the instructions at [Configuring Your Hardware](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/getting_started/getting-started.html) to learn how to configure the robot.

The Tutorial Robot wlll already be properly configured, but you will create a new configuration anyway just to get experience doing it.

### Create a Robot Configuration for the tutorial robot

* Click the the dots in the upper right corner
* Click Configure Robot
* Click New
* Click Scan

Add or rename the following devices using the exact capitalization shown:

* Under `USB Devices in configuration:`
  * `Ethernet Device` on `eth0:172.29.0.31` -> `limelight`
  * Control Hub Portal on `(embedded)`
    * Expansion Hub 2
      * Motors
        * 0 -> `GoBUILDA 5201 series` named `intake`
        * 1 -> `GoBUILDA 5201 series` named `shooter1`
        * 2 -> `GoBUILDA 5201 series` named `transfer`
        * 3 -> `GoBUILDA 5201 series` named `shooter2`
    * Control Hub
      * Motors
        * 0 -> `GoBUILDA 5201 series` named `leftFront`
        * 1 -> `GoBUILDA 5201 series` named `leftRear`
        * 2 -> `GoBUILDA 5201 series` named `rightRear`
        * 3 -> `GoBUILDA 5201 series` named `rightFront`
      * Servos
        * 0 -> `Servo` name `gate`
      * I2C Bus 1
        * 0 -> `goBILDA Pinpoint Odometry Compter` named `odo1`



    


* To the Control Hub:
  * Port ?: DCMotor? `rightFront`
  * Port ?: DCMotor? `leftFront`
  * Port ?: DCMotor? `rightBack`
  * Port ?: DCMotor? `leftBack`
  * I2C port 1: pinpoint? `pinpoint`
  * camera?
  * gate?
* To the Expansion Hub:
  * Port ?: DCMotor? `intake`
  * Port ?: DCMotor? `transfer`
  * Port ?: DCMotor? `shooter1`
  * Port ?: DCMotor? `shooter2`

Then click Save and name your configuration <yourname>_Tutorial_Robot

### How to add a new device type to the Driver Hub so it shows up during Robot Configuration

One potentially confusing detail is that the types of hardware that the Driver Hub knows about can be updated by the FtcRobotController app running on the Control Hub.  (Remember, FtcRobotController is modified with YOUR code for YOUR robot!)  If you happen to have some piece of hardware that the Control Hub has never seen before --- like the first time a **GoBilda PinPoint Localization Computer** is used, for instance --- then that hardware type _will not show_ up in the list of available hardware types when editing the Robot Configuration.  You must install and run, at least once, a copy of your FtcRobotController app that has that hardware's "driver" already installed before the device type will be available in the configuration screen.  The program will crash when run because you haven't yet added the device to the Robot Configuration, but that doesn't matter.  The device will now show up in the Robot Configuration screen.  Exactly how to add the driver to the FtcRobotController project for a given device can be found on that device's manufacturer's website.

If for some reason this happens to you during this tutorial, ignore the problem for now.  Add everything you are able, and once you get to a point where you deploy the app for the first time, come back and add the missing devices at that time.