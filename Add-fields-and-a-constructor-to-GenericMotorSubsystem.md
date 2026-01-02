Now that we have our `DcMotorExCache` utility class ready to go, it's time to build the actual `GenericMotorSubsystem` around it. We are going to implement the "gating" logic we talked about to ensure we only send data over that slow I2C bus when it actually represents a meaningful change for the hardware.

# Add the hardware references and default PID values

We need to keep track of the motor itself and some sensible defaults for our control loops. 

* Inside the `GenericMotorSubsystem` class, but above the `DcMotorExCache` class, add:


```
    private double countsPerRotation;
    private final DcMotorEx motor;

    // Default values
    private double positionP = 10d;
    private double positionPower = 1d;
    private double velocityP = 0d;
    private double velocityF = 0d;
    private DcMotor.ZeroPowerBehavior defaultZPB = BRAKE;
```

We're defaulting to `BRAKE` because, for game element manipulators like intake arms or lifts, you usually want them to stay where you put them.  The user can always change this behavior.

# Initialize the Caches

Now we create the cache objects. Each one needs a specific **quantization** value based on what the REV Hub hardware actually "sees."

* Below the default values, add these cache and state variables:


```
    // RunMode cache
    private DcMotor.RunMode lastRunMode;

    // RUN_USING_ENCODER cache - hardware quantizes to 20 ticks/sec
    private final DcMotorExCache lastRUEcps = new DcMotorExCache(20d);

    // RUN_WITHOUT_ENCODER cache - hardware uses a 16-bit signed integer (32767 steps)
    private final DcMotorExCache lastRWEpower = new DcMotorExCache(1d/32767d);

    // RUN_TO_POSITION cache - hardware quantizes to individual encoder ticks
    private final DcMotorExCache lastRTPcounts = new DcMotorExCache(1d);

    // ZeroPowerBehavior cache
    private DcMotor.ZeroPowerBehavior lastZPB;
```

Notice the `lastRWEpower` quantization: `1d/32767d`. The motor controller, at a low level, treats "power" as an integer between -32767 and 32767, so the -1 to 1 you are used to seeing is scaled by that much before it is sent to the controller.  Thus, a single step is 1/32767.  If you change your power by less than that fraction, the hardware literally won't do anything different.

# Write the Constructor

We need to grab the motor from the `hardwareMap` and put it into a known starting state. We'll use the same `try-catch` pattern we used in the Flywheel subsystem to catch configuration errors early and "loudly."

* Add the constructor:

```
    public GenericMotorSubsystem(HardwareMap hardwareMap, String motorName, DcMotorSimple.Direction direction, double countsPerRotation) {
        this.countsPerRotation = countsPerRotation;
        try {
            motor = hardwareMap.get(DcMotorEx.class, motorName);
        }
        catch (Exception ignored) {
            throw new IllegalArgumentException("Failed to get motor " + motorName + ".  You may" +
                    " need to power cycle the Robot.    (Did you verify the name you gave matches" +
                    " what you set in the robot configuration?)");
        }
```

Now we need to initialize the motor.

* Set the direction of the motor according to what was passed in, set the ZeroPowerBehavior and record it in the cache.
```
        motor.setDirection(direction);
        motor.setZeroPowerBehavior(defaultZPB);
        lastZPB = defaultZPB;
```

* Every time we start the code, we need to reset the encoder.  If we don't, after a very long period of time the encoder might eventually overflow (go past its position limits) and then run suddenly run the wrong direction.  If you want to have a motor zeroed at a specific point, remember that this zero happens at **INIT**, and you'll want to re-zero again at start.  That way you can move the motor into position by hand during **INIT** and still get it zeroed before the robot starts to move.  We're not going to add a method to zero the encoder, but if can do so if you'd like! 

```
        // Reset the encoder to 0 and set the mode
        motor.setMode(STOP_AND_RESET_ENCODER);
        lastRunMode = STOP_AND_RESET_ENCODER;
    }
```

Note that we are manually updating our `lastZPB` and `lastRunMode` variables. Since this is the constructor, we are "priming" the cache so it matches the initial state of the hardware.

[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/33-Add-fields-and-a-constructor-to-GenericMotorSubsystem/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)