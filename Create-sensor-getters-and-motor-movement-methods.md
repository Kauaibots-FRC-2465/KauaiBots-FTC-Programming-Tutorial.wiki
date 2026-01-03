The last methods we need are those to convert high-level requests (like "spin at 500 RPM" or "move 2 rotations") into low-level motor commands is ticks or ticks per second while using our `DcMotorExCache` objects to avoid spamming I2c.

# Add getters for sensor data
* Add `getMeasuredRotations()` to return `(double)motor.getCurrentPosition() / countsPerRotation`
The `(double)` here is necessary because both `motor.getCurrentPosition()` and `countsPerRotation` are `int`s.  If we didn't cast one of them to a `double`, the computer would perform integer division and throw away the fractional part of the division before returning the result, and we don't want that to happen.
* Add `getMeasuredRPM()` to return `motor.getVelocity() / countsPerRotation * 60.0'

# Movement methods
Now we'll add the three core ways to move a motor.

* Add `setPower` to spin the motor at a percentage of the battery voltage.  Use cacheAndGate to set the power and decide whether to send the power to the motor:
```
    private void setPower(double power) {
        if (lastRWEpower.cacheAndGate(power)) {
            motor.setPower(power);
        }
    }
```
To convert Revolutions Per Minute (RPM) into Counts Per Second, you need to perform two conversions: chang the time scale from minutes to seconds, and the length scale from rotations to ticks.  Since there are 60 seconds in one minute, dividing the RPM by 60 converts "per minute" into "per second."  (If you have a hard time remembering whether to multiply or divide by 60, just think about the fact that there are fewer ticks that go by in a single second than in a full minute, so the result must be smaller, not larger)  Multiplying the rotation rate by the counts per rotation translates physical spins into counts.  

* Add `setRPM(double rpm)` to spin the motor at a set speed.  `lastRUEcps.cacheAndGate` the number of counts per second, `rpm * countsPerRotation / 60.0d`, and `setVelocity` on the motor to `lastRUEcps.get()` if the gate is true.

* Add is tells the motor to go to a specific rotation count. 
* Add ` moveTo(double rotations)` to change the position setpoint.  `lastRTPcounts.cacheAndGate` the position in counts, `rotations * countsPerRotation`, and `setTargetPosition` on the motor to `lastRTPcounts.getAsInt()` if the gate is true.

[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/37-Create-sensor-getters-and-motor-movement-methods/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)