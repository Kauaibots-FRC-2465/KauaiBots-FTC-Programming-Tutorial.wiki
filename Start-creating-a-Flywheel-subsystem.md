Coding steps will now sometimes require you to write the code yourself.  If you have trouble with a step that isn't detailed, refer back to the instructions for `PedroPathingSubsystem`.

# Create `FlywheelSubsystem` and write a constructor for it

When I ask you to add a member variable, add it at the top of the class, but group it by purpose.  It's standard Java practice to keep member variables at the top of the class, though it's not a requirement.  Add the following comments, and put the member variables under the appropriate category:
```
    // hardware references
    // flywheel data
```

* Right click on the `subsystems` package and create a new Java Class called `FlywheelSubsystem` that extends `SubsystemBase`.

* Create a constructor that takes in:
  * `HardwareMap hardwareMap`
  * `VoltageSensor controlHubVSensor`
  * `double countsPerFlywheelRotation`
  * `double flywheelDiameterInches`
* Add identically named private member variables for each and copy references and values to the local `.this` version.
* Add these lines after your variable assignments:
```
        if (flywheelDiameterInches == 0) throw new IllegalArgumentException ("ASSERTION FAILED:"+
                " flywheelDiameterInches cannot be 0.");
        if (countsPerFlywheelRotation == 0) throw new IllegalArgumentException ("ASSERTION FAILED:"+
                " countsPerFlywheelRotation cannot be 0.");
```

It's important that when someone uses `FlywheelSubsystem` they pass all the information we require.  If the user doesn't give us a valid `countsPerFlywheelRotation`, there's no way for us to calculate a flywheel motor speed from a user supplied RPM.  If they don't give us the flywheel diameter, there's no way for us to calculate the surface velocity of the flywheel.

We could ignore it if we're not provided this information.  But then the program behavior would be unpredictable and troubleshooting the problem could be difficult.  Instead, here we're going to intentionally cause a crash right away (that's what throwing an `Exception` generally does) and tell the user what they did wrong.

When you _assert_ something, you are saying it is true.  In the world of programming an _assertion_ is a test that should _always be true_ if the program is operating normally.  By saying _ASSERTION FAILED_, we are saying that something that should have been true wasn't.

You may be wondering why we are intentionally crashing the program here.  Why not put in some dummy numbers and keep going?  When a value is wrong because of a programming bug, you should never "hide the bug" by substituting fake data for what you know is a real problem.  Instead, it's best to crash loud and scream out, "you messed up your program!"

When a problem isn't critical, and probably isn't due to a programming error, then you should do your best _not to crash_, but instead just log the error and keep driving.   You don't want a sensor failure or a broken subsystem to keep you from playing defense!

But in this case, there's no way this is anything but a programming bug.

When Commands finish, we want to be sure to spin the flywheel back down, so let's set the default command for our subsystem right now, even though we don't have the command written yet.

* Write:

```
        setDefaultCommand(cmdStop());
```

Don't worry that `cmdStop` is in red for now.


# Write a method to add motors

Notice that in the constructor we didn't take the name of any motors.  That's because we don't know how many motors might be involved with the flywheel.  Each motor you add to the flywheel increases the total power that can be used to spin it up.  You never know if someday someone might want to have three motors running their flywheel!

Rather than creating lots of variables for different motors and trying to manage them all, we're going to take the easy way out and just create a java `List` of motors.  Java has lots of utility classes that do stuff programmers often find themselves wanting to do, and keeping a list of things is a very common need.

* Add the member variable to the top of the class in the appropriate category:
```
    private ArrayList<DcMotorEx> flywheelMotors = new ArrayList<>();
```

In Java **`List`** is an **`interface`** that other types of lists implement.  An interface is similar to a base class, except the methods are only listed, not defined.  That means you can't instantiate it.  This makes the different kinds of list compatible with each other for all the operations available on a **List**.  An **ArrayList** is the simplest kind of `List` there is in Java.  An ArrayList can keep a list of any kind of object.  In this case, we want a list of `DcMotorEx`.  Since the variable `flywheelMotors` only keeps a reference to an object of this type, we need to create a new object and store its reference, and that's what `new ArrayList<>()` does.  We could also write `new ArrayList<DcMotorEx>()`, but Java is smart enough to figure out what goes inside the `<>` because that's the kind of `ArrayList` that `flywheelMotors` holds references to.  The `()` is the parameter list, and we don't need to pass any, so it's just empty.

# Create the `addFlywheelMotor` method,
```
public void addFlywheelMotor(String motorName, DcMotorSimple.Direction direction) {
```
This method is how we will add new motors.  We'll need the name of the motor, and whether it should be reversed or not.  

`DcMotorSimple.Direction` is a special kind of class called an **`enum`**, or _enumeration_.  To enumerate is to list all the related things, and an `enum` in Java is a special kind of class that contains a list of **identifiers**.  Each different identifier in an `enum` is automatically assigned a different number behind the scenes and is actually an instance of the `enum` it belongs to.  You can get that number if you want, even set it if you want, but that's not the point of having an `enum`.  The point is that instead of having a parameter like "isReversed" and then passing in true or false, you can instead pass the `enum` and have values that look like `REVERSED` or `FORWARD` instead.  Since the enum class is called `DcMotorSimple.Direction`, the two enum values we would use here are `DcMotorSimple.Direction.REVERSED` and `DcMotorSimple.Direction.FORWARD`, and one of those two `enum` class instances is what `direction` will contain a reference to.

Write:

```
        try {
            DcMotorEx motor = hardwareMap.get(DcMotorEx.class, motorName);
```

We've seen try-catch blocks before.  When an `Exception` is thrown inside a `try {}` block, instead of crashing right away, we get a chance to do something with the exception.  Inside this `try {}` block, we're going to try to get the motor from `hardwareMap` and store it.  If we can't get it for some reason, an `Exception` will be thrown and we need to let the user know what happened.

Now we need to set the direction of the motor to `direction`, set the power to `0` (for safety), and set the mode of the motor to `RUN_WITHOUT_ENCODER`.  These are all things you might have previously seen when using blocks.  On the next line type `motor.`  Notice how a list of functions pops up?  These are all the things we can do with this motor.  Some prefixes are standard in Java, and `get` and `set` are two of them.  Type `set` and notice how the list is filtered to just those members that start with `set`.

Can you figure out on your own how to set the direction, power, and mode?  If not,

* write:
```
            motor.setDirection(direction);
            motor.setPower(0);
            motor.setMode(DcMotor.RunMode.RUN_WITHOUT_ENCODER);
```

We will want to use a single motor to measure the velocity of the flywheel, and we don't want to have to keep getting the first motor from the list.  So, just for convenience, create a `private DcMotorEx encoderMotor = null;` under the member variable `// hardware references` section at the top of the class.  `null` is a special reference that means we don't have any object reference at all.  Add:

```
            if (encoderMotor == null) encoderMotor = motor;
```

The first time `addFlywheelMotor` is called, `encoderMotor` will be set to be whatever motor was added.  If we add a second flywheel motor, `encoderMotor` won't be `null` anymore and we won't set it again.

Finally, we need to add our new motor to our list of flywheel motors:
```
            flywheelMotors.add(motor);
```

Close the `try` block and add a `catch` block:
```
        catch (Exception ignored) {
            throw new IllegalArgumentException("Failed to get motor " + motorName + ".  You may" +
                    " need to power cycle the Robot.    (Did you verify the name you gave matches" +
                    " what you set in the robot configuration?)");
        }
```

Here we're catching the exception that's thrown if we fail to find the motor, but we're actually just going to throw it away and throw a new exception of our own with some meaningful text to help the user know what went wrong.  `IllegalArgumentException` is a subclass of `Exception` (so it "is" an `Exception`) that is used when there's something wrong with a parameter (argument) that the caller passed.  In this case, no motor could be found with the name that was passed in, so argument is "_illegal_".

Close the `addFlywheelMotor` function and compare what you've written against [my example](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/18-Create-a-Flywheel-Subsystem/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java).