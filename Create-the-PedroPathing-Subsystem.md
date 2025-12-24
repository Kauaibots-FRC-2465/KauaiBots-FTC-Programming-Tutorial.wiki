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




We are finally ready to start writing real code. (Whew!)

This section explains *why* we are designing things a certain way **and** walks step-by-step through creating our first real subsystem. The goal is clarity, not cleverness.


# Designing the Subsystem


In the Command-Based model, different parts of the code have different jobs:

* **Subsystems**
  * Own the hardware
  * Hide hardware and library details
  * Provide simple, reliable methods that do useful things

* **Commands**
  * Decide *when* things happen
  * Combine behaviors
  * Never worry about how motors or sensors actually work

A good subsystem **encapsulates** complexity. That means someone using the subsystem's commands should not need to know how the subsystem works internally.


## Desired Robot Behaviors


Our drive subsystem must support these behaviors:

* Drive the robot using:
  * Robot-centric controls
  * Field-centric controls
  * Player-centric controls
* Automatically aim at a target on command
* Redefine which direction is considered “forward” (for field-centric drive)
* Automatically park the robot on command

Many of these behaviors are *similar* to what the PedroPathing library already provides—but not exactly the same.

Our job is to design a subsystem that:
* Uses PedroPathing internally
* Exposes clean, simple behaviors
* Hides PedroPathing details from commands


## Capabilities the Subsystem Must Handle


To do this well, the subsystem must:

* Tell PedroPathing when we switch to **manual driving**
  * Commands should not worry about this
* Automatically draw debug information in FTC Dashboard
* Support “forward” and “sideways” motion with:
  * Field-centric or player-centric offsets
* Optionally enable or disable braking

All of this belongs *inside* the subsystem.


# Writing the PedroPathingSubsystem Class



## Create a Package for Subsystems


1. Right-click  
   `TeamCode/java/org.firstinspires.ftc.teamcode`
2. Select **New → Package**
3. Name it:
subsystems

markdown
Copy code

### What is a Package?
A **package** is:
* A folder on disk
* A **namespace** for class names

It prevents name collisions. For example:
* Many libraries can have a method named `add`
* Packages keep them from conflicting

Important ideas:
* Packages are always **lowercase**
* The `package` line at the top of a file declares its namespace
* `import` pulls classes from other namespaces

📺 **Recommended video (5–6 minutes):**  
https://www.youtube.com/watch?v=j49mg31jTWE


## Create the Subsystem Class


1. Right-click  
`TeamCode/java/org.firstinspires.ftc.teamcode/subsystems`
2. Select **New → Java Class**
3. Name it:
PedroPathingSubsystem

vbnet
Copy code
4. Add it to Git

> From now on, when you see:  
> “Create the class `PedroPathingSubsystem` in the subsystems package”  
> this is what that means.


## Inherit from SubsystemBase


FTC provides a base class for subsystems called `SubsystemBase`.

We **inherit** from it using `extends`.

Type:

public class PedroPathingSubsystem extends SubsystemBase {

markdown
Copy code

Your IDE should:
* Automatically add a closing `}`
* Indent everything correctly between `{` and `}`

Everything inside these braces belongs to this class.

📺 **Optional refresher (inheritance, ~7 minutes):**  
https://www.youtube.com/watch?v=Zs342ePFvRI


## Store the PedroPathing Follower


PedroPathing uses a `Follower` object to:
* Compute motion
* Send signals to motors

We need to create one and keep it.

Add this inside the class:

private final Follower follower;

markdown
Copy code

Notes:
* `private` → only this class can access it
* `final` → it will never be reassigned
* Your IDE will probably auto-import `Follower`
  * If not, add the import manually


## Create the Constructor


A **constructor** runs once when the object is created.

Rules to remember:
* Constructors have the same name as the class
* Do NOT assume other objects exist unless they are passed in
* Hardware should always come from `HardwareMap`

Write:

public PedroPathingSubsystem(final HardwareMap hardwareMap) {

csharp
Copy code

Inside the constructor, add:

follower = Constants.createFollower(hardwareMap);

markdown
Copy code

You will need to import `Constants`.

### Important Java Concept: References
This line does **not** copy the follower.

It stores a **reference** to it.

Example:
Follower a = follower;
Follower b = follower;

markdown
Copy code

Both `a` and `b` refer to the *same object*.

Changes made through either name affect the same follower.

## Create the periodic() Method

Every control loop, the command scheduler automatically calls:
periodic()

sql
Copy code
for every subsystem.

Add:

@Override
public void periodic() {

arduino
Copy code

Inside it, write:

follower.update();

kotlin
Copy code

Why this matters:
* PedroPathing only moves the robot when `update()` is called
* If this stops running, the robot stops responding

## Send Debug Info to FTC Dashboard

Add this inside `periodic()`:

try {
Drawing.drawDebug(follower);
Drawing.sendPacket();
} catch (Exception e) {
throw new RuntimeException("Drawing failed " + e);
}

markdown
Copy code

### What Is a try / catch Block?
Sometimes code fails at runtime:
* Hardware missing
* Divide by zero
* Communication errors

When that happens:
* An **Exception** is *thrown*

A `try / catch` block means:
* “Try this code”
* “If it fails, handle the error safely”

In our case:
* We re-throw the error with extra information
* The program stops
* The error appears in:
  * Driver Station
  * Logcat (Android Studio → cat icon 🐱)

### What This Drawing Code Does
* `drawDebug(follower)`  
  Draws robot position, heading, and path
* `sendPacket()`  
  Sends the data to FTC Dashboard automatically

This gives us live visualization without extra command code.

## Summary

At this point, we have:
* A properly structured subsystem
* PedroPathing fully encapsulated
* Automatic updates and dashboard drawing
* A clean foundation for adding behaviors

Next steps will add:
* Manual drive methods
* Field-centric offsets
* Auto-aim and auto-park commands


