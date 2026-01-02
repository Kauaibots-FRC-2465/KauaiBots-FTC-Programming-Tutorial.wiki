Next on our list is **Zero Power Behavior (ZPB)**. Sometimes when there is no power to a motor you want your motor to `COAST` so you can move it by hand or let it spin down naturally, and other times you need it to `BRAKE` in order to hold a position.  (A DC motor can be set to brake when no power is applied by shorting its leads together.  Remember that a spinning motor generates a voltage that opposes the input voltage.  When you short the leads, the motor generates a voltage that tends to oppose the motion that generated that voltage, thus you get a natural self-generated braking effect.)  We want to be able to set a "default" behavior but allow any individual command to say, "Hey, just for now, use this other behavior," and then have the system automatically revert to the default when that command is over.

* Below the constructor, add a method to change the "master" default:

```
    private void setDefaultZeroPowerBehavior(DcMotor.ZeroPowerBehavior defaultZeroPowerBehavior) {
        this.defaultZPB = defaultZeroPowerBehavior;
    }
```

Next, add a method to actually update the hardware. Remember our talk about **I2C spamming**? We don't want to tell the motor to brake if it is already braking. We'll use our `lastZPB` cache variable to "gate" the command.

* Below the previous method, add:

```
    private void setZeroPowerBehavior(DcMotor.ZeroPowerBehavior zeroPowerBehavior) {
        if (lastZPB == zeroPowerBehavior) return;
        motor.setZeroPowerBehavior(zeroPowerBehavior);
        lastZPB = zeroPowerBehavior;
    }
```

Finally, we need a way to "go back to normal." This is the core of our state management.

* Below that, add:

```
    private void restoreZeroPowerBehavior() {
        setZeroPowerBehavior(defaultZPB);
    }
```

Now, any command can call `setZeroPowerBehavior` to temporarily override the motor's behavior. When the command finishes, we can call `restoreZeroPowerBehavior` to ensure the robot returns to the default state the user expects.


[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/34-Add-ZPB-state-management-to-GenericMotorSubsystem/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)
*/