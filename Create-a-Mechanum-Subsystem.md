One of the core ideas behind the CommandOpMode method of writing robot code is to separate each and every function of the robot into a separate suubsystem.

Subsystems can, but don't have to, control hardware.

The idea of a subsystem is this: it is completely independent of the rest of the robot, and if written correctly, you can copy the entire subsystem code from one robot to another and reuse the code without having to start over.

In Java, this is accomplished by having the subsystem be in an entirely separate **class** from the main robot.

* Right click on the folder TeamCode\java\org.firstinspires.ftc.teamcode and click, **New** -> **Java Class**.
* Name the new class, "MechanumSubsystem"

We must **inherit** SubsystemBase, which is the template for all subsystems
* Add `extends SubsystemBase` after `public class MechanumSubsystem`
  * This tells Java that our new class will use SubsystemBase as a template -- that is, to reuse all the code that is already in SubsystemBase and then add more.
  * Import the SubsystemBase class.
 
Now let's add code that runs when our 