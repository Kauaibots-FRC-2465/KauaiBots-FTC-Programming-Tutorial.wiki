Next on our list is **Zero Power Behavior (ZPB)** and **PIDF configuration**. Sometimes when there is no power to a motor you want your motor to `COAST` so you can move it by hand or let it spin down naturally, and other times you need it to `BRAKE` in order to hold a position. (A DC motor can be set to brake when no power is applied by shorting its leads together. Remember that a spinning motor generates a voltage that opposes the input voltage. When you short the leads, the motor generates a voltage that tends to oppose the motion that generated that voltage, thus you get a natural self-generated braking effect.)



We want to be able to set a "default" behavior but allow any individual command to say, "Hey, just for now, use this other behavior," and then have the system automatically revert to the default when that command is over.

# Add ZPB state management
* Below the constructor, add a method to change the "master" default:

```
    private void setDefaultZeroPowerBehavior(DcMotor.ZeroPowerBehavior defaultZeroPowerBehavior) {
        this.defaultZPB = defaultZeroPowerBehavior;
    }
```

Next, add a method to actually update the hardware. We don't want to tell the motor to brake if it is already braking to avoid I2C spam. We'll use our `lastZPB` cache variable to "gate" the command.

* Below the previous method, add:

```
    private void setZeroPowerBehavior(DcMotor.ZeroPowerBehavior zeroPowerBehavior) {
        if (lastZPB == zeroPowerBehavior) return;
        motor.setZeroPowerBehavior(zeroPowerBehavior);
        lastZPB = zeroPowerBehavior;
    }
```

Finally, we need a way to "go back to normal."

* Below that, add:

```
    private void restoreZeroPowerBehavior() {
        setZeroPowerBehavior(defaultZPB);
    }
```

# Add a method to set motor coefficients
Remember the nuances of the hardware controller we discussed earlier? We need a way to push our tuned PID and Feedforward values to the Hub's hardware registers. We'll write a method that updates our internal variables and pushes the values to the motor.

* Below the ZPB methods, add:

```
    private void setMotorCoefficients(double positionP, double positionPower, double velocityP, double velocityF) {
        this.positionP = positionP;
        this.positionPower = positionPower;
        this.velocityP = velocityP;
        this.velocityF = velocityF;
        if(lastRunMode == RUN_TO_POSITION) motor.setPower(positionPower);
        motor.setPositionPIDFCoefficients(positionP);
        motor.setVelocityPIDFCoefficients(lastRunMode == RUN_USING_ENCODER ? velocityP : 0, 0, 0, velocityF);
    }
```

Pay close attention to the `setVelocityPIDFCoefficients` call. As we learned, if we are in `RUN_TO_POSITION` mode, we want the velocity P-term to be 0 to avoid jitter near the setpoint. We use a ternary operator to check the `lastRunMode` and decide whether to send our actual `velocityP` or just `0`.



[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/35-Add-setMotorCoefficients-method/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)