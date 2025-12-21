Follow the instructions for tuning the [Heading](https://[pedropathing.com/docs/pathing/tuning/pids/heading](https://pedropathing.com/docs/pathing/tuning/pids/heading)), but also add to followerConstants:

     .headingPIDFSwitch(/*radians from setpoint at which to switch to the secondary PID*/)

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/4-Perform-the-Automatic-Tuning-steps-for-PedroPathing/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)
### TBD

### HINTS
* You have two distinct goals.
  * When your destination is far, you want quickly reach the destination without overshooting
  * When your destination is close, you want position the robot accurately even though friction might be present
* For the main PID
  * Set the switching distance to be very close (.01 inches) so you are only tuning the main PID
  * With D set to 0, find the D that overshoots the setpoint once and then settles to the setpoint without oscillating.
  * Increase D slowly until the robot only overshoots the endpoint slightly, but not enough to matter.
    * You could increase D more, but it will only slow down the robot more before it reaches the endpoint.
  * Counteracting friction isn't necessary at these distances.
* For the secondary PID
  * Set the switching distance to be very far (1000 inches) so you are only tuning the secondary PID
  * With P and D set to 0, adjust F until the robot almost moves, but doesn't.
  * Copy the P and D values from the main PID
  * Experiment with I to see if you can correct your position when you are off by only a little bit
* Set the switching distance to something short.  The default is 3 inches, but I suggest something even smaller, like 1 inch.  Verify the robot behaves well.


