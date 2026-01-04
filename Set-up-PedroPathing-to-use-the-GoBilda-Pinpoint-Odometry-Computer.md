PedroPathing can be used with [several localizers](https://pedropathing.com/docs/pathing/tuning/localization) (methods to know where the robot is).  Our tutorial robot uses the best available odometry solution we know of as of 2025, which is the goBILDA Pinpoint Odometry Computer.

Except for changing the name of the hardware from "pinpoint" to "odo1" that was used in the Robot Configuration and using an encoder resolution of `goBILDA_4_BAR_POD`, follow [PedroPathing's pinpoint localizer setup.](https://pedropathing.com/docs/pathing/tuning/localization/pinpoint).

Remember to import the missing classes.

Figure out a way to measure the distance from the center of the drive base (the center only considering the four drive wheels) to the center of each odometry pod wheel and change `.forwardPodY` (the Y location of the forward/backward odometry pod) and `.strafePodX` (the X location of the left/right odometry pod) to match.  If you prefer, you can change the units of measurement from Inches to MM (we did).

WARNING: Look carefully at the diagram.  The "+x" direction is forward for the robot, and the "+y" direction is left for the robot.

* How far _left_ (+) or _right_ (-) that the forward/backward (named "forward") odometry pod is from center matters
* How far _forward_ (+) or _backward_ (-) that the left/right (named "strafing") odometry pod is from center matters

[Your file should now look something like this.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/2-Set-up-PedroPathing-to-use-the-goBILDA-Pinpoint-Odometry-Computer/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)

### Test localization and Update Code

The next step is to verify that the localizer is set up properly.  We can't afford for these tests to have any "weirdness" to them, so do a full deploy of the code.  As a reminder, you set the configuration to "TeamCode", make sure the robot is selected, and press the play button.

The instructions for running the localization tester can be found at the bottom of the [localization instruction page](https://pedropathing.com/docs/pathing/tuning/localization) under the heading **Localization Test**.  You can push the robot by hand or use the controller to drive it during the test.  If the robot does not drive as expected, make sure you named the motors correctly.

During this testing, you should discover that one of the two 4-bar odometry pod encoders needs to be reversed.  Modify the code to reverse it.

[Your file should now look like this.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/3-Set-up-PedroPathing-to-use-the-goBILDA-Pinpoint-Odometry-Computer-after-localization-test/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)

