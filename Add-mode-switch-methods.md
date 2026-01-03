Now we're going to write the logic that handles switching between the different motor run modes. As we discussed earlier, switching modes in the FTC library is a relatively expensive operation that can cause the motor to "hiccup" or lose its previous PID settings. Our `switchModes` method will manage this process gracefully.  We will again follow the **DRY (Don't Repeat Yourself)** principle of switching from one routine, rather than writing mode switching code in multiple places.

One nasty requirement we have to meet is that we have to send a position update before we switch to `RUN_TO_POSITION`.  There's no really good way to meet this requirement.  We could pass the position into `switchModes`, but then we would require the user to send the same position request twice, one to `switchModes`, and once to the `moveTo` we will write later.  We could just use the last cached position from the previous `moveTo`.  (This could require that `moveTo` be called before `switchModes`, otherwise there could be a very brief moment where the setpoint is wrong.)  We could have some sort of extra special-purpose mode switch built into `moveTo`.  None of those are great solutions.  We will go with the requirement to call `moveTo` before `switchModes`.  Since this only affects our internal subsystem code, it's not a large burden.

# Write the `switchModes` method
* Add a comment to the top to help keep us from shooting ourselves in the foot later:
```
    /**
     * Switch the mode of the motor correctly
     * Warning: remember to moveTo() before you switchModes(), or the motor may jerk
     */
```
* Create a `private void switchModes(DcMotor.RunMode runMode)` method.
* Call `restoreZeroPowerBehavior` so we return to the default braking behavior if it has been changed from the default.
* If `lastRunMode` is the same as `runMode`, there's nothing to do, so just return.  We don't want to switch modes unncessarilly.
* Set `lastRunMode` to `runMode` so we remember the new mode.
* If the new mode is RUN_TO_POSITION, set the motor's target position to `lastRTPcounts.getAsInt()`, as required.
* Change the mode of the motor to `runMode`.
* Call `setMotorCoefficients` with the stored position P and power, and velocit P and F.
When we leave a mode, we can no longer trust that the hardware will "remember" the power or velocity we set once we return to it later. By invalidating the *other* caches, we force the next command that uses those modes to send a fresh I2C update, ensuring the robot doesn't rely on "stale" data.
* If `runMode` isn't `RUN_WITHOUT_ENCODER` invalidate the `lastRWEpower` cache.
* If `runMode` isn't `RUN_USING_ENCODER` invalidate the `lastRUEcps` cache.
* If `runMode` isn't `RUN_TO_POSITION` invalidate the `lastRTPcounts` cache.

[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/36-Add-mode-switch-methods/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)