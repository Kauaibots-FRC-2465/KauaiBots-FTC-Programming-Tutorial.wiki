Now that you have an understanding of how to tune a Position PID using only P and D, it's time to tune PedroPathing.  The first PID we will tune is for translation --- the ability to move left and right ("strafing").

PedroPathing works by calculating what point on the path the robot **should be** the next time slice, then uses one PID to push the robot laterally toward that position, one to torque the robot toward that heading, and a third to propel it along the path.  The Translation PID uses perpendicular distance from the closest point on the path to the robot's position as its error input.  By adjusting the P, D, and F terms of the PID, your goal is to make the robot correct its strafing position as quickly and accurately as possible.

When you did the PID tutorial, you didn't try to tune F because that tutorial didn't have "the right kind of F".  Here, F term adds a fixed amount of voltage to the motor in the direction the robot needs to go, which is helpful.  If the robot only needs to move a short distance, the P value alone may not be enough to overcome static friction in the motor and start the robot moving.  We can use feedforward to overcome this.

PedroPathing supports something called **gain scheduling**.  It has two separate PID values, a primary and secondary, that can be used at different distances.  You can set the distance at which this switch takes place.

# Tune the Translation PID of PedroPathing
* Connect to the robot with Wi-Fi and ADB
* Do a FULL TEAMCODE deploy of the app.  Panels does not play well with fast deploys and it can mess up the display completely.
* Open Panels on your PC by opening [192.168.43.1:8001](http://192.168.43.1:8001/) on your browser.  192.168.43.1 is the IP for the robot, 8001 is the port for Panels.
* It will take a moment for Panels to load.  If you haven't previously loaded the default panel, then when it does, click the Templates button and then the default template.  If you don't see a Templates button or you want to restore the original default template, click the three broken lines icon (switch layouts) in the upper right corner, and click Templates, then choose the Default layout there.
* The constants won't appear until the tuning opmode has sent telemetry data
* The Primary PID used when the robot is "far" from the setpoint is found at
  * Tuning -> follower -> constants -> coefficientsTranslationPIDF
* The Secondary PID used when the robot is "near" to the setpoint is found at
  * Tuning -> follower -> constants -> coefficientsSecondaryTranslationPIDF
* The PID switch distance is found at
  * Tuning -> follower -> constants -> translationalPIDFSwitch (a little lower in the list)

Try to follow the instructions for tuning the [Translation PID](https://pedropathing.com/docs/pathing/tuning/pids/translational).  (The instructions don't talk about translationalPIDFSwitch, but you are free to adjust it.)  See if you can figure out a way to make the robot quickly close in on the correct position and be no more than 0.1 inches from where odometry thinks it is!  Don't struggle too long with it...  Move on to the hints below if you get stuck.

# HINTS PART ONE
* Your goal is to get the robot to the correct position (controlled by P and D), without overshooting the destination, as quickly as possible
* If you set F too low, the robot can't overcome static friction.  It could be off by as much as two inches!
* If you set F too high, the robot reaches the final position but then often shakes back and forth.

# HINTS PART TWO
* The instructions say to tune the primary PID, then the secondary PID.  It turns out, this advice isn't useful.  Using different P and D values at different distances can help if the system was _nonlinear_ (if the amount of effort needed to accelerate the robot were a function of distance from the setpoint), but that's not our situation.  You can't do any better than a single set of P and D values.
* The I term isn't useful here and needs to be left at 0.  I can help with unexpected constant forces, like if gravity were pulling you in one direction because you were on an incline.  But that's not going to happen to us.
* That leaves F.  Why might you want to change F?  When might you want to change F?

# HINTS PART THREE
* If F causes your robot to jitter when you get to your destination... turn it off once you get to your destination!
* With the switching distance set to 0, tune the primary PID (coefficientsTranslationPIDF) P and D values (with F set to 0)
* Increase F slowly until the robot always manages to get to the correct position, even if it jitters after.
* Set all the values of the secondary PID (coefficientsSecondaryTranslationPIDF) to 0
* Set the translationalPIDFSwitch distance to 0.1 inches
* Now all the motors turn off if you are within a tenth inch of the destination.  We have repurposed the dual-PID to create a "deadband region".


Remember to add the PID constants to the Constants.java file.  Since the instructions didn't say to do so, also add

```
    .translationalPIDFSwitch(<whatever you set in the tuner>)
```

to the followerConstants variable.  Then do a full deploy of the code to ensure the translation PID settings are stored in the robot.

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/6-Tune-the-Translational-PID-of-PedroPathing/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)