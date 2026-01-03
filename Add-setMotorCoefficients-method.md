* Write a `private void setMotorCoefficients` method that accepts and caches `double positionP, double positionPower, double velocityP, double velocityF` in `this.` equivalents.

* `RUN_TO_POSITION` requires a motor power, so if that's our `lastRunMode`, set `motor.power` to positionPower.
* Set the position coefficient like this:
```
        motor.setPositionPIDFCoefficients(positionP);
```
* Set the velocity coefficients, but set `velocityP` to `0` if we aren't in `RUN_USING_ENCODER` mode.
```
        motor.setVelocityPIDFCoefficients(lastRunMode == RUN_USING_ENCODER ? velocityP : 0, 0, 0, velocityF);
```

[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/35-Add-setMotorCoefficients-method/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)