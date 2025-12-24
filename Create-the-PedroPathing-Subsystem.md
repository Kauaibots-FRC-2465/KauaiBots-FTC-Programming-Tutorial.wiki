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

        public class PedroPathingSubsystem extends SubsystemBase {
