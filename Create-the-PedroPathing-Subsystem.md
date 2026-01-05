(13->14) Create the PedroPathing Subsystem

========================================================================================================== PRIOR CODE


============================================================================================================== LESSON

We are _finally_ ready to start writing actual code.  (Whew!)

# Design the subsystem

The job of a subsystem is to completely **encapsulate** the software/hardware interface.
* **Subsystems**
  * Own the hardware
  * Hide hardware and library details
  * Provide simple, reliable methods that do useful things

The job of the **commands** is to expose the behavior we want the subsystem to express.
* **Commands**
  * Decide *when* things happen
  * Combine behaviors
  * Never worry about how motors or sensors actually work

Let's make a list of desired behaviors.
* Drive the robot using "robot-centric", "field-oriented" and "player-centric" controls
* Make the robot auto-aim at the target on command
* Redefine which way is "forward" for field-oriented control on command
* Automatically park on command

We also want to see what's going on behind the scenes in the FTC Dashboard.  To some degree these behaviors correspond to the PedroPathing library we intend to use.  But the match isn't perfect.  We want to design a subsystem that makes it possible to execute these behaviors directly without the person who uses the commands needing to understand the underlying library.

To achieve this, our drive subsystem must be able to:

* Tell PedroPathing when we switch to manual driving mode, since PedroPathing requires us to do that.
* Send updates from PedroPathing to the FTC Dashboard.
* Drive the robot forward and to the side relative to either the robot, the player, or the field.
* Redefine "forward" for the field.
* Be able to switch between braking and float modes.

# Write the PedroPathingSubsystem class
## Create a package to hold our subsystems
* Right-click on `TeamCode/java/org.firstinspires.ftc.teamcode`
* Click **New → Package**
  * Name it `subsystems`.

### What's a package?
  * All package names should be all-lower-case.
  * The package line must be the first non-comment line, and it must not have any leading spaces
  * A package is a directory folder, but it's also a "namespace": a sort of virtual "Java Folder" for **identifiers** (the name of a variable, class, etc.).  This keeps identical identifier names in different classes from interfering with each other.  That way you can have an "add" method in two different libraries, and they don't interfere with each other.
  * Watch this video on [Java namespaces](https://www.youtube.com/watch?v=j49mg31jTWE)
  * When we `import` a class, we are importing it from its **namespace**.  That's the `com.<someauthor>.<somepackage>.Classname` bit to the left of the Classname --- in the file for that class, there would be a corresponding `package com.arcrobotics.<whatever>;` line.
  * You can import everything from a namespace with _namespace_.*, or just a single thing by naming it.
  * Importing a class or namespace lets you use a class name without writing its full package path.
  * The `package` statement at the top of each file identifies the namespace to which it belongs.  Our subsystems will belong to the  `org.firstinspires.ftc.teamcode.subsystems` namespace, and that's why we just created the `subsystems` namespace.

## Create the class and the file that holds it
* Right click on TeamCode/java/org.firstinspires.ftc.teamcode/subsystems
* Click New -> Java Class
  * Name the class `PedroPathingSubsystem` and add it to Git.
  * Remember how to do this: **In the future, I'm just going to say, Create the class `PedroPathingSubsystem` in `teamcode/subsystems` package.**

_**If you get stuck, check my example file at the bottom of this page.**_

## Inherit SubsystemBase
We're going to use a template to write our subsystem.  To do that, we're going to **inherit** the behavior and data from another class written specifically for subsystems called `SubsystemBase`.  We do this by _extending_ the class.
* Add `extends SubsystemBase` after public class PedroPathingSubsystem

```
public class PedroPathingSubsystem extends SubsystemBase {
```

When you type { the IDE should automatically insert a } after it.  When you press enter, it should be moved to the next line.  Everything between the { and } will belong to this class.

## Make a variable to hold the PedroPathing `follower`
The `follower` object computes drive commands (motor powers / motion commands) and sends them through your drive implementation.  It's our job to get the follower, and store it for later use.  Create a new variable to hold the `follower`.  On the next line after the one we just edited, type:
```
private final Follower follower;
```
Notice Follower was (probably) automatically imported for you by the IDE.  (How nice!)  This doesn't always happen, and sometimes you have to add the import yourself.  From now on, remember to import anything that is missing.
## Create a **constructor** for PedroPathingSubsystem
Remember, classes act like blueprints for the construction of objects.  (Unless the `static` keyword is involved, if you recall from earlier.)  Each object created from a class has its own memory, own variables, own "life".  A **constructor** is a special function that runs when an object is created to set it up.  **Warning: you should not rely on other objects being ready to use in a constructor unless those objects were passed to you via the constructor itself.  (Don't access globals/singletons/statics.  They might not yet exist!)**  Java knows what a constructor is because constructors are required to have the same name as the class they are for.

Our constructor will need access to the HardwareMap for the robot.  (That's what gives our program access to the motors and sensors on our robot that we set up in the Robot Configuration)

Write:
```
    public PedroPathingSubsystem(final HardwareMap hardwareMap) {
```

When you type { the IDE should automatically insert a } after it.  When you press enter, it should be moved to the next line.  Everything between the { and } will belong to this method.

The `public` keyword means we can use this class outside of this file.  `final` means that after hardwareMap is set here, it can't be changed later.  HardwareMap refers to the class.  hardwareMap is the name of the variable that will hold the HardwareMap object.  They don't have to be similarly named, but it's common practice since HardwareMap is what "the thing" _is_, and hardwareMap is "the actual thing".

Write:
```
        follower = Constants.createFollower(hardwareMap);
```
You'll have to import Constants this time.  This creates a PedroPathing follower object -- the object that actually drives the robot around -- and stores a **reference** to it in follower so we can use it later.  Notice I said it saves a reference to the object, and not the object.  When you assign a variable to an object like this in Java, you are not making a copy of the object --- instead you are simply remembering how to get to the object.  So, if you wrote Follower alsoTheFollower = follower, both follower and alsoTheFollower would both refer to the _same_ Follower object.

There are also other **types** of variables, called **primitive** **types**, that are _not classes_.  These primitive types are all lower case (float is primitive, Float is a class), and they are _not referred to by reference_.  When these are assigned, they are _copied_.  The difference is that if you hold multiple references to a class, and something inside the class changes, all the references see that change.  But if you have multiple **primitive** variables, and they are all set equal, changing one does not change the others.  

This is **_important_**, and you should try to remember it.  If a type name is all lower case, is a single word, and looks like it's something "simple", like int, float, double, it's probably **primitive** and it will be a **copy of the value**.  If it starts with capital letter, like `Follower`, `Float`, `Integer`, or `Double`, it's a class, and will be **copy of the reference**.  We can't control what identifiers other authors choose for their classes, so if you see a type name that starts with a lower case letter but is also long or unusual, like `racehorse`, it's probably a class named by someone who didn't use standard Java naming conventions.

## Create the periodic method

Every robot loop, the command scheduler will call the periodic() method of every subsystem.  This is our chance to do anything we need to do to maintain the correct operation of our subsystem.  In other robot code you may have written, you might have had a loop where you looked at the joystick and moved the robot according to what was there.  This is similar, except the loop is handled for us automatically.

Add the lines

```
    @Override
    public void periodic() {
```

Again, a closing } will be added for you.  The @Override is needed because we inherited the `periodic` method from the SubsystemBase class.  The original version does nothing, @Override tells Java to replace that version with our own.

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
            Log.e("20311", "Attempting to draw the robot position in FTC Dashboard failed.", e);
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

The `Drawing` class was the one we previously copied and from the PedroPathing website.

* `Drawing.drawDebug(follower)` draws the robot position, path, and heading.
* `Drawing.sendPacket()` sends that information to the FTC Dashboard.

This allows us to see what has failed, without crashing the program if the dashboard code has a problem.

## Create a method to drive the robot

PedroPathing requires us to call startTeleopDrive before we start sending manual drive commands.  This isn't well documented.  The only way to figure it out is to look at the [examples they give](https://pedropathing.com/docs/pathing/examples/teleop) or by looking at the source code for follower, by intuiting from the fact that there is a method in follower called startTeleopDrive, or, best of all, asking the creators of the library on the Discord server how to do it.  Sometimes features in libraries aren't well documented, and you have to figure it out by yourself or seek help from others.

Because the only way to turn braking on and off for manual drive is to issue another startTeleopDrive command, we need to remember if we're in braking mode, too.

We also need to know which way "forward is".

So let's make some class **member variables** to remember these things for us.

Just above the `public PedroPathingSubsystem(final HardwareMap hardwareMap) {`, write:

```
    private float fieldForwardRadians = 0; // The field heading considered to be "forward"
    private boolean teleopActive = false, teleopBraking = true; // Did we already send startTeleopDrive? Are we in braking mode?
```

Everything after the `//` is ignored by the compiler.  These are called **comments**.  A comment can also look like `/* comments go here */`.  These are called multi-line comments because they don't have to end on the same line.

We don't want anyone outside our subsystem to be able to modify these variables, so they are marked private.  Normally in Java we would use a Double for numbers that aren't integers, like 3.14159..., but PedroPathing wants a float, which holds the same kind of number except it isn't as precise as a double.  It's unusual, but it's what PedroPathing wants.  A boolean can be true or false, and that's it.

And now we can write a method to talk to the drive

```
    private void subDriveRobot(float forward, float strafe, float turn, float headingOffset, boolean withBraking) {
```

Again, the behavior of the subsystem is private.  Nobody is supposed to use the subsystem directly, they are supposed to command the robot via commands.  So subDriveRobot has been marked private.  It requires some information from you, the programmer: floats for the forward, strafe, and turn powers, a float for the heading offset (which way is "forward"), and a boolean to determine whether braking should be used.

Now write a statement to call startTeleopDrive when necessary.  It's necessary when teleop isn't already active, or if the request for braking has changed from what it was previously (teleopBraking) to what it is now (withBraking):

```
       if (!teleopActive || teleopBraking != withBraking) follower.startTeleopDrive(withBraking);
```

**if** checks to see if what is inside () is true or not.  **teleopActive** starts out false.  The **!** means _not_, and the **||** means _or_.  (Notice there are two |, not one, don't forget this when you write an _or_ statement!) The != means _not equal to_.  So, in English, this statement reads, "if not teleopActive or teleopBraking is not equal to withBraking then call follower.startTeleopDrive(withBraking)."

If we sent startTeleopDrive, then we're now in teleop mode and either braking or not braking as we're supposed to be.  If we didn't need to send startTeleopDrive, then we must have already been in teleop mode and we were also already in the right braking mode.  Either way, it's safe to set our memory variables now.  Write:

``` 
        teleopBraking = withBraking;
        teleopActive = true;
```

Now we will remember what braking mode we are in and the fact that we are in teleop for next time, so we won't send the command a second time.

Finally, we can send the powers that were passed to us from outside the method:
```
        follower.setTeleOpDrive(forward, strafe, turn, false, headingOffset);
```

The `false` value is in the "isRobotCentric" parameter slot, which lets PedroPathing know to drive in a field-oriented manner and not a robot-centric manner.

We're done writing the function, but let's document it for later to help us remember what this function does.  Move your cursor to just above the function declaration and write...

```
    /**
     * Applies forward/strafe/rotate power with a heading offset to the robot's drive
     *
     * @param forward          The power applied in the direction of {@code headingOffset} [Range: -1.0 to 1.0].
     * @param strafe           The power applied 90° CCW of {@code headingOffset} [Range: -1.0 to 1.0].
     * @param turn             The power applied to rotate the robot CW/CCW [Range: -1.0 to 1.0].
     * @param headingOffset    The direction, in radians, that defines "forward"
     * @param withBraking      Whether to enable ZeroPowerBehavior.BRAKE (true) or FLOAT (false).
     */
```

The /** is a special start-of-comment marker that tells a program called JavaDoc that this is documentation.  What's inside isn't exactly Java... instead it's a special notation used by JavaDoc to create a website with information about our classes.  It's a neat feature that helps you get documentation without a lot of effort.  The text at the top is the description for the method.  Each @param describes a different parameter to the function.  It's important you document your functions and name your variables and classes well, because it's easy to forget how things work just a few weeks after you have written them.

# Write Commands for your subsystem

We now have enough low-level implementation to write some commands.  Let's start with the ability to set which direction is forward. Write:

```
    public Command cmdSetFieldForwardDirection(float fieldForwardRadians) {
```

This time the method is public, because we want to access it from outside the subsystem.  We're going to prefix all commands with `cmd` so they're easier to find using the IDE later.  The method returns a `Command`, which is the **superclass** of all commands, just like `SubsystemBase` is the **superclass** we inherited for our subsystem.  The command accepts a float, fieldForwardRadians, which will tell us which direction forward is.  Now add

```
        return new InstantCommand( ()-> this.fieldForwardRadians=fieldForwardRadians );
```

We are returning a new instance of InstantCommand.  InstantCommand is a **subclass** of Command because it **extends** `Command`, just like our subsystem is a **subclass** of `SubsystemBase`.  InstantCommand is special kind of class that lets us avoid having to make a full class for every command.  (We could extend Command, then @Override each of the methods in the Command with our code.  It's a lot of work.)  It does this by letting us pass in something called a **lambda**.  A lambda is a function that has no name and which can be passed back and forth just like it was a number or a string.

A lambda looks like:

```
() -> something
```

And this notation means _a nameless function `()` does_ something.  Something is allowed to be a single statement, or it can be a block enclosed by curly brackets.  Like any function, a lambda is allowed to return a value, if the caller expects it.  This version of InstantCommand takes a single lambda, and that lambda is run when the command is **scheduled**, and then the command ends.  It's basically identical to a simple ordinary function, except that it works inside the Command ecosystem.

Here we are passing the lambda

```
()-> this.fieldForwardRadians=fieldForwardRadians
```
There are two fieldForwardRadians variables at this level of the code, and Java assumes if you type fieldForwardRadians that you mean the one that was most recently defined.  That's the fieldForwardRadians that was passed in as a parameter.  Our PedroPathingSubsystem instance also has a member variable called fieldForwardRadians, but to get to it we need to prefix fieldForwardRadians with name of the object that contains it.  We don't have a variable that contains a reference to the PedroPathingSubsystem instance.  Instead, we have `this`: a special object in Java that always means "the object that the code is running inside of right now."  In other words, when this code is run, it will be running inside an instance of our subsystem.  ``this`` will be a reference to that subsystem, so this.fieldForwardRadians means the member variable inside the instance of PedroPathingSubsystem.  Note these are of type `float`, so they will be copied by value because a `float` is primitive.

Now add this documentation above the method:
```
    /** Create command to set the field-oriented "forward" direction to a fixed value.
     * @param fieldForwardRadians The new forward heading in radians.
     * @return An {@link InstantCommand}
     */
```

The previous command required us to pass in a direction, which is great at the start of the match when we want know which way we want to be forward.  But what if the driver simply wants to redefine which way is forward?  We need a version of this command that uses the current robot heading as the new "forward" direction.  Write:

```
    public Command cmdSetFieldForwardDirection() {
```

Notice this is exactly the same name we used previously, but this time there are no parameters being passed.  This is called a **method overload**, and Java will know which version we want by what parameters we pass.  If we pass a heading, it will know to use the version that takes a heading.  If we pass nothing, it will know to use this version.  We're returning a Command again, so let's create and return a new InstantCommand...

```
        return new InstantCommand( ()-> this.fieldForwardRadians=(float)follower.getHeading());
```

This time we are calling `follower.getHeading()` to get the current robot heading.  The `(float)` is called an *explicit downcast*.  A **cast** is a conversion from one data type to another, in this case from a double returned by getHeading to a float, which is what is stored by this.fieldForwardRadians.  Both doubles and floats store the same "style" of number (like 0.2412), but floats have less precision.  It's *explicit* because we wrote it out.  Java will automatically convert lower precision numbers to higher precision numbers because no information is lost.  That's called an *implicit cast*, assuming you don't write it out.  But when you convert from a high precision number to a lower precision number, you are giving up data and Java requires you to explicitly perform the cast to make sure you realize you are losing data.

Add the documentation:
```
    /** Create command to set the field-oriented "forward" direction to the robot's heading, taken at the time the command is scheduled
     * @return An {@link InstantCommand}
     */
```

We have one last command to write: the one that puts us into field-oriented drive. Write:

    public Command cmdGoFieldOriented(Supplier<Float> forward, Supplier<Float> strafe,
                                        Supplier<Float> turn, boolean withBraking) {

Again, this is a public member function that returns a Command.  Instead of floats, like the previous command, this function accepts something called a `Supplier`.  `Supplier` is a **functional interface**, which means instead of passing in a number, we can pass in a lambda.  Supplier is even more special, because it is also a **generic functional interface**, which means it can work with more than one type.  The angle bracket notation after `Supplier` is called the **type parameter list**, and in this case it tells Java what type of class should be returned by the Supplier.

So, what we are saying is, this function takes a lambda which is supposed to return a Float when we call it.  This is different from just passing a float, because we can use the `Supplier` repeatedly and get a *different result each time*.  In this case, we are going to use the suppliers each loop to get the forward, strafe, and turn values that are _current for that loop_.  Write:

```
        return new RunCommand(
                () -> this.subDriveRobot(forward.get(), strafe.get(), turn.get(), fieldForwardRadians, withBraking),
                this // Require this subsystem to run this command
        );
```

This time we are using a ``RunCommand`` instead of an ``InstantCommand``.  It's also a subclass of ``Command``, except that it will run every loop until the command is canceled.  Commands can take a list of one or more subsystems as its **requirements**.  Requirements keep commands from interfering with each other.  Because this command causes the robot to drive, we don't want it interfering with other commands that cause the robot to drive.  That's why you see the `this` as the last Command parameter.  `this`, again, is the object the code runs in, and this code runs in the PedroPathingSubsystem object.  Giving a command a requirement ensures that only one command that requires that (or those) subsystem(s) can run at a time.  In this case, if we are driving in teleop, we can't also follow a path, and can't also autoaim.  And if we're autoaiming, we can't also be doing pure teleop.

Notice that instead of passing forward, strafe, or turn directly, we have to call get() on each.  Remember, these are not Floats, they are **functional interfaces** that are of type `Supplier`.  The .get() method will call the supplier's lambda and get the Float returned by it.  subDriveRobot takes a float and not a Float, but these types are known to Java and it will automatically **unbox** the Float into a float in order to pass it.

Add the documentation:

```
    /** Create command to initiate field-oriented driving.
     * @param forward     Supplier for the backward/forward driving power [-1.0, 1.0].
     * @param strafe      Supplier for the right/left strafing power [-1.0, 1.0].
     * @param turn        Supplier for the cw/ccw rotational power [-1.0, 1.0].
     * @param withBraking If true, the robot will use active braking when inputs are neutral.
     * @return An interruptible {@link RunCommand}
     * @see #cmdSetFieldForwardDirection(float)
     * @see #cmdSetFieldForwardDirection()
     */
```

Congratulations, you've written the beginnings of your first subsystem!  Now let's go try using it.

But first, check your code [against mine](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/14-Create-the-PedroPathing-Subsystem/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/PedroPathingSubsystem.java).

  

====================================================================================================== RESULTING CODE

package org.firstinspires.ftc.teamcode.subsystems;

import android.util.Log;

import com.seattlesolvers.solverslib.command.Command;
import com.seattlesolvers.solverslib.command.InstantCommand;
import com.seattlesolvers.solverslib.command.RunCommand;
import com.seattlesolvers.solverslib.command.SubsystemBase;
import com.pedropathing.follower.Follower;
import com.qualcomm.robotcore.hardware.HardwareMap;

import org.firstinspires.ftc.teamcode.Drawing;
import org.firstinspires.ftc.teamcode.pedroPathing.Constants;

import java.util.function.Supplier;

public class PedroPathingSubsystem extends SubsystemBase {
    private final Follower follower;
    private float fieldForwardRadians = 0;  // The field heading considered to be "forward"
    private boolean teleopActive = false, teleopBraking = true; // Did we already send startTeleopDrive? Are we in braking mode?

    public PedroPathingSubsystem(final HardwareMap hardwareMap) {
        follower = Constants.createFollower(hardwareMap);
    }

    @Override
    public void periodic() {
        follower.update();
        try {
            Drawing.drawDebug(follower);
            Drawing.sendPacket();
        } catch (Exception e) {
            Log.e("20311", "Attempting to draw the robot position in FTC Dashboard failed.", e);
        }
    }

    /**
     * Applies forward/strafe/rotate power with a heading offset to the robot's drive
     *
     * @param forward          The power applied in the direction of {@code headingOffset} [Range: -1.0 to 1.0].
     * @param strafe           The power applied 90° CCW of {@code headingOffset} [Range: -1.0 to 1.0].
     * @param turn             The power applied to rotate the robot CW/CCW [Range: -1.0 to 1.0].
     * @param headingOffset    The direction, in radians, that defines "forward"
     * @param withBraking      Whether to enable ZeroPowerBehavior.BRAKE (true) or FLOAT (false).
     */
    private void subDriveRobot(float forward, float strafe, float turn, float headingOffset, boolean withBraking) {
        if (!teleopActive || teleopBraking != withBraking) follower.startTeleopDrive(withBraking);
        teleopBraking = withBraking;
        teleopActive = true;
        follower.setTeleOpDrive(forward, strafe, turn, false, headingOffset);
    }

    /** Create command to set the field-oriented "forward" direction to a fixed value.
     * @param fieldForwardRadians The new forward heading in radians.
     * @return An {@link InstantCommand}
     */
    public Command cmdSetFieldForwardDirection(float fieldForwardRadians) {
        return new InstantCommand( ()-> this.fieldForwardRadians=fieldForwardRadians );
    }

    /** Create command to set the field-oriented "forward" direction to the robot's heading, taken at the time the command is scheduled
     * @return An {@link InstantCommand}
     */
    public Command cmdSetFieldForwardDirection() {
        return new InstantCommand( ()-> this.fieldForwardRadians=(float)follower.getHeading());
    }

    /** Create command to initiate field-oriented driving.
     * @param forward     Supplier for the backward/forward driving power [-1.0, 1.0].
     * @param strafe      Supplier for the right/left strafing power [-1.0, 1.0].
     * @param turn        Supplier for the cw/ccw rotational power [-1.0, 1.0].
     * @param withBraking If true, the robot will use active braking when inputs are neutral.
     * @return An interruptible {@link RunCommand}
     * @see #cmdSetFieldForwardDirection(float)
     * @see #cmdSetFieldForwardDirection()
     */
    public Command cmdGoFieldOriented(Supplier<Float> forward, Supplier<Float> strafe,
                                        Supplier<Float> turn, boolean withBraking) {
        return new RunCommand(
                () -> this.subDriveRobot(forward.get(), strafe.get(), turn.get(), fieldForwardRadians, withBraking),
                this // Require this subsystem to run this command
        );
    }
}

