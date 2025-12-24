We are _finally_ ready to start writing actual code.  (Whew!)

# Design the subsystem
Remember that the job of a subsystem to completely **encapsulate** software/hardware interface, while the job of the **commands** is to expose the behavior we want the subsystem to express.  Let's make a list of the behaviors we want.

## Desired Behaviors
* To drive the robot using "robot centric", "field oriented". and "player centric" controls
* To make the robot auto-aim at the target on command
* To redefine which way is "forward" for field-centric control
* To automatically park on command

Most of these behaviors are very similar, and to some degree correspond to the PedroPathing library we intend to use.  But the match isn't perfect.  We want to design a subsystem that makes it possible to execute these behaviors directly without the person who uses the commands needing to understand the underlying library.

Let's list off the necessary capabilities of the subsystem:
* PedroPathing requires us to tell it when we switch to manual driving mode.  we want hide that requirement in the subsystem.
* PedroPathing can show itself in FTC Dashboard.  we want this to happen automatically.
* "field oriented" and "player centric" controls are very similar.  We need a way to drive the robot forward and to the side, where forward is defined by some offset that defines what "forward' is.  We might want to drive with braking on, but maybe not.

Ok, let's dive in.

# Write the PedroPathingSubsystem class
## Create a package to hold our subsystems
* Right click on TeamCode\java\org.firstinspires.ftc.teamcode
* Click New -> Package
  * Name the new package `subsystems`.  All packages should be all-lower-case.
  * A package is a directory folder, but it's also a "namespace", a sort of "Java Folder" for **identifiers** (the name of a variable, class, etc.) that separates identical identifier names in different classes from each other.  That way you can have an "add" method in two different libraries, and they don't interfere with each other.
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
            throw new RuntimeException("Drawing failed " + e);
        }
```

Sometimes function calls can fail.  They can fail for many reasons: the hardware that they are trying to call doesn't exist, a piece of code tried to divide a number by zero... When these failures happen, we say they "throw an **Exception**".  Usually, exceptions cause our program to stop running, although there are occasions where that isn't true.  This is a _try/catch_ block, and the **try** portion of the block literally means _try to do all the things in the **try** block, but be prepared in case something throws an exception_.  The **catch** portion of the block tells the software what to do if an Exception is thrown.  We say the error "throws an **Exception**", because when the error occurs, it creates a new instance of a class named Exception, and "throws" it to you so you can "catch" it.  The `(Exception e)` part of the catch is like any other function definition: it says the catch will be passed an object of type Exception called, and catch block will run only if the Exception was thrown.  In this case, the exception is _rethrown_ by creating a new RuntimeException that has additional information.... "Drawing faled " along with the text of the original exception.  When an exceptoin is rethrown like this, the program will stop and the information will be printed in the drivestation and the LogCat.  (You can see the logcat by clicking on the icon of kitty on the left bottom of Android Studio.  You must be connected to the robot by Wi-Fi.).

Drawing is the name of the class we imported from PedroPathing earlier, and .drawDebug(follower) draws the robot, path, and heading on the map from the information it gets from the follower.  The sendPacket() command tells PedroPathing to ask FTC-Dashboard to send the information to the remote computer.



