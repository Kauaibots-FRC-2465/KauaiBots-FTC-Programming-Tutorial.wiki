We are _finally_ ready to start writing actual code.  (Whew!)

# Design the subsystem

The job of a subsystem to completely **encapsulate** software/hardware interface.
* **Subsystems**
  * Own the hardware
  * Hide hardware and library details
  * Provide simple, reliable methods that do useful things

The job of the **commands** is to expose the behavior we want the subsystem to express.
* **Commands**
  * Decide *when* things happen
  * Combine behaviors
  * Never worry about how motors or sensors actually work

Let's make a list of desired behavior.
* Drive the robot using "robot centric", "field oriented". and "player centric" controls
* Make the robot auto-aim at the target on command
* Redefine which way is "forward" for field-centric control on command
* Automatically park on command

We also want to see what's going on behind the scenes in the FTC Dashboard.  To some degree these behaviors correspond to the PedroPathing library we intend to use.  But the match isn't perfect.  We want to design a subsystem that makes it possible to execute these behaviors directly without the person who uses the commands needing to understand the underlying library.

To achieve this, our drive subsystem must be able to:

* Tell PedroPathing when we switch to manual driving mode, since PedroPathing requires us to do that.
* Send updates from PedroPathing to the FTC Dashboard.
* Drive the robot forward and to the side, where forward is defined by some offset that defines what "forward' is.
* Be able to switch between braking and float modes.

# Write the PedroPathingSubsystem class
## Create a package to hold our subsystems
* Right click on `TeamCode/java/org.firstinspires.ftc.teamcode`
* Click **New → Package**
  * Name it `subsystems`.

### What's a package?
  * All package names should be all-lower-case.
  * A package is a directory folder, but it's also a "namespace": a sort of virtual "Java Folder" for **identifiers** (the name of a variable, class, etc.).  This keeps identical identifier names in different classes from interfering each other.  That way you can have an "add" method in two different libraries, and they don't interfere with each other.
  * Watch https://www.youtube.com/watch?v=j49mg31jTWE
  * When we `import` a Class, we are importing it from its **namespace**.  That's the `com.arcrobotics.<whateverer>.Classname` bit to the left of the Classname --- in file for that class, there would be a corresponding `package com.arcrobotics.<whateverer>;` line.
  * You can import everything from a namespace with _namespace_.*, or just a single thing by naming it.
  * Importing a Class or namespace makes it available in your own namespace.
  * The `package` statement at the top of each file identifies the namespace to which it belongs.  Our subsystems will belong to the  `org.firstinspires.ftc.teamcode.subsystems` namespace, and that's why we just created the `subsystems` namespace.

## Create the class and the file that holds it
* Right click on TeamCode\java\org.firstinspires.ftc.teamcode\subsystems
* Click New -> Java Class
  * Name the class `PedroPathingSubsystem` and add it to Git.
  * Remember how to do this: **In the future, I'm just going to say, Create the class `PedroPathingSubsystem` in `teamcode\subsystems` package.**

_**If you get stuck, check my example file at the bottom of this page.**_

## Inhert SubsystemBase
  * We're going to use a template to write our subsystem.  To do that, we're going to **inherit** the behavior and data from another class written specifically for subsystems called `SubsystemBase`.  We do this by _extending_ the class.
     * add `extends SubsystemBase` after public class PedroPathingSubsystem

```
public class PedroPathingSubsystem extends SubsystemBase {
```

When you type { the IDE should automaticaly insert a } after it.  When you press enter, it should be moved to the next line.  Everything between the { and } will belong to this class.

## Make a variable to hold the PedroPathing `follower`
The `follower` object in PedroPathing is responsible for actually sending electrical signals to the robot.  It's our job to get the follower, and store it for later use.  Create a new variable to hold the `follower`.  On the next line after the one we just edited, type:
```
private final Follower follower;
```
Notice Follower was automatically imported for us by the IDE.  (How nice!)  This doesn't always happen, and sometimes you have to add the import yourself.
## Create a **constructor** for PedroPathingSubsystem
Remember, classes act like blueprints for the construction of objects.  (Unless the `static` keyword is involved, if you recall from earlier.)  Each object created from a class has its own memory, own variables, own "life".  A **constructor** is a special function that runs when an object is created to set it up.  **Warning: you should not rely on other objects being ready to use in a constructor unless those objects were passed to you via the constructor itself.  (Don't use public classes.)  They might not yet exist!**  Java knows what a constructor is because constructors are required to have the same name as they class they are for.

Our constructor will need access to the HardwareMap for the robot.  (That's what gives our program access to the motors and sensors on our robot that we set up in the Robot Cofniguration)

Write:
```
   public PedroPathingSubsystem(final HardwareMap hardwareMap) {
```

When you type { the IDE should automaticaly insert a } after it.  When you press enter, it should be moved to the next line.  Everything between the { and } will belong to this method.

The `public` keyword means we can use this class outside of this file.  `final` means that after hardwareMap is set here, it can't be changed later.  HardwreMap refers to the class.  hardwareMap is the name of the variable that will hold the HardwareMap object.  They don't have to be similarly named, but it's common practice since HarwareMap what "the thing" is, and hardwareMap is "the actual thing".

Write:
```
        follower = Constants.createFollower(hardwareMap);
```
You'll have to import Constants this time.  This creates the PedroPathing follower -- the object that actually drives the robot around -- and stores a **reference** to it in follower so we can use it later.  Notice I said it saves a reference to the object, and not the object.  When you assign a variable to an object like this in Java, you are not making a copy of the object --- instead you are simply remembering how to get to the object.  So, if you wrote Follower alsoTheFollower = follower, both follower and alsoTheFollower would both refer to the _same_ Follower object.  This is important, and you should try to remember it.

## Create the periodic method

Every loop through the code, the periodic() method of every subsystem is called one time.  This is our chance to do anything we need to do to maintain the correct operation of our subsystem.  In other robot code you may have written, you might have had a loop were you looked at the joystick and moved the robot according to what was there.  This is similar, except the loop is handled for us automatically.

Add the lines

```
    @Override
    public void periodic() {
```

Again, a closing } will be added for you.  The @Override is needed because we inherited the `periodic` method from the SubsystemBase class.  The original version does nothing, @Override tells java to replace that version with our own.

Write:
```
        follower.update();
```

This is all that's needed to keep the follower object running properly.  If PedroPathing is following a path, this call will allow it to continue following the path.  If PedroPathing is supposed to change direction, this is where that happens.  Without a call to update() every so often, PedroPathing would just stop working.

Write:
```
        try {
            Drawing.drawDebug(follower);
            Drawing.sendPacket();
        } catch (Exception e) {
            Log.e("20311", "Attempting to draw the robot position in FTC Dashboard failed." + e);
        }
```

Sometimes code fails while it is running. When this happens in Java, we say the code throws an **Exception**.

A **try / catch** block lets us handle these failures safely.

* The `try` block means: attempt to run this code.
* If everything works, the program continues normally.
* If something goes wrong and an Exception is thrown, Java immediately jumps to the `catch` block.

The line `catch (Exception e)` means:
* If any Exception happens,
* Java gives us information about the problem in a variable named `e`,
* and the code inside the `catch` block runs.

In this case, we **do not stop the robot** if drawing fails.
Instead, we record an error message using `Log.e(...)`.

* This message appears in **Logcat** in Android Studio.
* You must be connected to the robot over Wi-Fi to see it.
* The robot can keep driving even if the dashboard drawing fails.

The `Drawing` class comes from the PedroPathing library.

* `Drawing.drawDebug(follower)` draws the robot position, path, and heading.
* `Drawing.sendPacket()` sends that information to the FTC Dashboard.

This allows us to see what has failed, without crashing the program if the dashboard code has a problem.

We're done with constructor, so you can move the cursor below the closing bracket for `periodic()`.

## Create a method to drive the robot

PedroPathing requires us to call startTeleopDrive before we start sending manual drive commands.  This isn't well documented.  The only way to figure it out is to look at the [examples they give](https://[pedropathing.com/docs/pathing/examples/teleop](https://pedropathing.com/docs/pathing/examples/teleop) or by looking at the source code for follower, by intuiting from the fact that there is a method in follower called startTeleopDrive, or, best of all, asking the creators of the library on the Discord server how to do it.  Sometimes features in libraries aren't well documented, and you have to figure it out by yourself or seek help from others.

Because the only way to turn braking on and off for manual drive is to issue another startTeleopDrive command, we need to remember if we're in braking mode, too.

We also need to know which way "forward is".

So let's make some class **member variables** to remember these things for us.

Add

```
    private float fieldForwardRadians=0; // The field heading considered to be "forward"
    private boolean teleopActive = false, teleopBraking = true; // Did we already send startTeleopDrive? Are we in braking mode?
```

Everything after the `//` is ignored by the compiler.  These are called **comments**.  A comment can also look like `/* comments go here */'.  These are called multi-line comments because they don't have to end on the same line.

We don't want anyone outside our subsystem to be able to modify these variables, so they are marked private.  Normally in Java we would use a Double for numbers that aren't integers, like 3.13159..., but PedroPathing wants a float, which holds the same kind of number except it isn't a precise as a Double.  It's unusual, but it's what PedroPathing wants.  A boolean can be true or false, and that's it.

And now we can write a method to talk to the drive

```
    private void subDriveRobot(float forward, float strafe, float turn, float headingOffset, boolean withBraking) {
```

Again, the behavior of the subsystem is private.  Nobody is supposed to use the subsystem directly, they are supposed to command the robot via commands.  So subDriveRobot has been marked private.  It requires some information from you, the programmer: floats for the forward, strafe, and turn powers, a float for the heading offset (which way is "forward"), and a boolean to determine whether braking should be used.

Now write a statement to call startTeleopDrive when necessary.  It's necessary when teleop isn't already active, or if the request for braking has changed from what it was previously (teleopBraking) to what it is now (withBraking):

```
       if (!teleopActive || teleopBraking != withBraking) follower.startTeleopDrive(withBraking);
```

**if** checks to see if what is inside () is true or not.  **teleopActive** starts out false.  The **!** means _not_, and the **||** mean _or_.  (Notice there are two |, not one, don't forget this when you write an _or_ statement!) The != means _not equal to_.  So, in English, this statement reads, "if not teleopActive or teleopBraking is not equal to withBraking then call follower.startTeleopDrive(withraking).

If we sent startTeleopDrive, then we're now in teleop mode and either braking or not braking as we're supposed to be.  If we didn't need to send starTeleopDrive, then we must have already been in teleop mode and we were also already in the right braking mode.  Either way, it's safe to set our memory variables now.  Write:

``` 
        teleopBraking = withBraking;
        teleopActive = true;
```

Now we will remember what braking mode we are in and the fact that we are in teleop for next time, so we won't send the command a second time.

Finally, we can send the powers that were passed to us from outside the method:
```
        follower.setTeleOpDrive(forward, strafe, turn, false, headingOffset);
```

We're done writing the function, but let's document it for later to help us remember what this function does.  Move your cursor to just above the function declaration and write...

```
    /**
     * applies foward/strafe/rotate power with a rotation offset to the robot's drive
     *
     * @param forward          The power applied in the {@code forwardDirection} [Range: -1.0 to 1.0].
     * @param strafe           The power applied 90° CCW from the {@code forwardDirection} [Range: -1.0 to 1.0].
     * @param headingOffset    The rotational power (CCW is positive) [Range: -1.0 to 1.0].
     * @param withBraking      Whether to enable ZeroPowerBehavior.BRAKE (true) or FLOAT (false).
     */
```

The /** is a special start-of-comment marker that tells a program called JavaDoc that this is documentation.  What's inside isn't exactly Java... instead it's a special notation used by JavaDoc to create a website with information about our classes.  It's a neat feature that helps you get documentation without a lot of effort.  The text at the top is the description for the method.  Each @param describes a different parameter to the function.  It's important you document your functions and name your variables and classes well, because it's easy to forget how things work just a few weeks after you have written them.

# Write Commands for your subsystem









