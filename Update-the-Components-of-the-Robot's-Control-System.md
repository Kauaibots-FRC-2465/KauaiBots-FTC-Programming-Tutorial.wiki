**STOP**: _These instructions are for updating your own robot ONLY.  The tutorial robot should not be updated.  If it is accidentally upgraded, it must be downgraded before following the tutorial.

Every robot has a **Control Hub** and (usually) an **Expansion Hub** that runs the robot and communicates with the driver via the display on the **Driver Hub**.

On your _competition robot_ (not the tutorial robot!), each of these needs to be updated for the current season every year. The Microsoft Windows program `REV Hardware Client` is used to perform these updates.

You need to update the:

* `REV Hardware Client` on your **computer**
  * Allows your computer to send updates to the hubs
* `Driver Station App` on the **Driver Hub**
  * Provides the user interface you use to run programs on the robot as well as connect your controller to
* `Driver Hub OS` on the **Driver Hub**
  * The Android based operating system that runs on the Driver Hub
* `Control Hub OS` on the **Control Hub**
  * The Android based operating system that runs on the Control Hub
* `Hub Firmware` on _both_ the **Control Hub** and **Expansion Hub**
  * Low-level firmware used by the non-Android processors in the hubs that handle motor control and sensor I/O

You do *not* need to update the:
* `Robot Controller App` on the **Control Hub** _**unless**_ you are going to program using Blockly or OnBot Java rather than Android Studio
  * Provides a robot-served website where you can configure the robot and program it using Blockly or OnBot Java
  * This tutorial uses Android Studio which results in the replacement of the version on the Robot with our own custom version.

For YOUR CURRENT YEAR NON-TUTORIAL ROBOT ONLY, follow the [Updating Components of the Control System](https://ftc-docs.firstinspires.org/en/latest/ftc_sdk/updating/index.html) instructions on the FIRST website to upgrade the **REV Hub Firmware**.

IMPORTANT:

This tutorial was written for our 2025 FTC Decode competition robot, and it must not be updated from the 2025 firmware.

If you or someone else updates the Tutorial robot or Tutorial Driver Hub, it must be downgraded using the `REV Hardware Client` to use:

* v1.2.0 of `Driver Hub Operating System` on the Driver Hub
* v11.0 of `Driver Station App` on the Driver Hub
* v1.1.6 of `Control Hub Operating System` on the Control Hub
* v1.8.2 of `Expansion/Control Hub Firmware` on the Control Hub and the Expansion Hub
