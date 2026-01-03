`setMotorCoefficients` will cache PIDF values and the only function from which we send PIDF coefficients to the motor controllers.  When complicated tasks to be done from multiple places in your code, you should put that code in a single function and call it from multiple places.  That way, any bug fixes or future behavior changes are concentrated at a single point in the code.  This is a fundamental programming principle known as **[Don't Repeat Yourself](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)**.

* Write a `private void setMotorCoefficients` method that accepts and caches `double positionP, double positionPower, double velocityP, double velocityF` in the shadowed class variables with the same name using `this.`

* `RUN_TO_POSITION` requires a motor power, and we'll treat it like a coefficient.  If `lastRunMode` is equal to `RUN_TO_POSITION` then set `motor.setPower` to `positionPower` and set the position P coefficient with `motor.setPositionPIDFCoefficients(positionP);`.
* If the last motor mode was `RUN_WITHOUT_ENCODER`, return: we don't need to set the velocity PID.        
* Set the velocity coefficients, but set `velocityP` to `0` if we aren't in `RUN_USING_ENCODER` mode.
```
        motor.setVelocityPIDFCoefficients(lastRunMode == RUN_USING_ENCODER ? velocityP : 0, 0, 0, velocityF);
```

[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/35-Add-setMotorCoefficients-method/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)