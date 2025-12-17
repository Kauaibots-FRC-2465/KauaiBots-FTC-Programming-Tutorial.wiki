Each robot's Control Hub as one or more "Robot Configurations" that describes the motors and sensors attached to the Control Hub and the Expansion Hub.  Usually, you create one robot configuration per competition year.  Only one Robot Configuration can be active at a time, and when you add a motor or a servo or a camera or a sensor to your robot, you also have to add it to the Robot Configuration that is currently being used or create a new Robot Configuration.

Each motor or sensor you add to the Robot Configuration must have a type and a name, and it is **_extremely important_** that name these devices correctly.  The exact name you choose doesn't matter, but you must use the exact same name in your code, or your program won't be able to find the device.  Thus, you must write down the name exactly as it is written in the robot configuration, including any underscores, spaces, or capital letters.  If you misname a motor, it can cause big problems later.  For instance, if the front right motor is attached to port 1 of the control hub, and you name the device on port 1 of the control hub in the robot configuration as, "rear right", then the robot might still drive straight, might even properly turn to the right or left, but it won't strafe correctly!  Misnamed motor problems can be surprisingly hard to track down, and getting it wrong now can cost you days of confusion later.  So be sure you get it right!

A special note about the GoBilda pinpoint Odometry Computer: don't attach it to I2C port 0.  Supposedly, this can cause conflicts with the internal Inertial Measurement Unit (IMU, the thing that tells your robot which way it is pointing), at least according to some people.  I haven't had a chance to verify this claim, but there's no reason not to avoid port 0.

You can learn how to modify or create a robot configuration by reading [Configuring Your Hardware](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/getting_started/getting-started.html).  The Tutorial Robot should already be properly configured, but we'll create a new configuration anyway just to get experience doing it.


# TBD - copy device names from existing driver station, along with device types

Create a new robot configuration called yourname_Tutorial_Robot and add the following devices:

 ### To the ControlHub:
* Port ?: DCMotor? "rightFront"
* Port ?: DCMotor? "leftFront
* Port ?: DCMotor? "rightBack
* Port ?: DCMotor? "leftBack
* I2C port 1: pinpoint? "pinpoint"
* camera?
* gate?
### To the ExpansionHub:
* Port ?: DCMotor? "intake
* Port ?: DCMotor? "transfer
* Port ?: DCMotor? "shooter1
* Port ?: DCMotor? "shooter2

One potentially confusing detail is that the types of hardware that the Control Hub knows about can be updated by the FtcRobotController Driver Station app.  (Remember, FtcRobotController is modified with YOUR code for YOUR robot, and it's the same program that you use to set up the robot configuration!)  If you happen to have some piece of hardware that the Control Hub doesn't know about --- like the GoBilda PinPoint Localization Computer, for instance --- then that hardware type will not show up in the list of available hardware types when editing the robot configuration.  You must first deploy (install and run), at least once, a copy of your FtcRobotController app on the Driver Station that has that has that hardware's "driver" installed before the device type will be available in the configuration screen.  Exactly how to install the driver for a given device can be found on that device's manufacturer's website.  If you can't find the device you are trying to install on your Driver Hub, this is probably why.

If for some reason this happens to you during this tutorial, just don't add the problem device for now and continue on.  Once you get to a point where you deploy the app for the first time, come back and add the device then.