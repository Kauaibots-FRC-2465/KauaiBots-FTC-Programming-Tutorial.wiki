One of the most difficult aspects of creating a subsystem is deciding what should belong in it and what it should be responsible for.

This robot has an intake motor, a transfer motor, a gate servo, and two tandem flywheel motors.  The intake motor is designed to ingest balls quickly, while the transfer motor carefully injects balls into the flywheel.  The gate prevents balls from being accidentally injected into the flywheel.

### During ball intake, several things must happen in the correct order:
1. The gate drops.
1. The intake motor spins rapidly while the transfer motor spins slowly.
1. Once intake is complete, the intake motor briefly backs up to relieve pressure.
1. A moment later, the transfer motor backs up slightly to reverse-preload the front ball so it isn't accidentally injected.
1. Finally, the gate is raised.

### During ball launch:
1. Wait until the flywheel is at speed.
1. Freeze the flywheel in shooting mode.  Speed adjustments are allowed, but stopping, reversing, or switching to eject mode is not.
1. The transfer wheel rotates forward to start injecting a ball.
1. A moment later, the intake motor advances to move remaining balls into firing position.
1. Wait until the next ball is in firing position.
1. Unfreeze the flywheel from shooting mode.

So how should we design our next subsystem (or subsystems)?

Should the intake, transfer, gate, and flywheel all live in separate subsystems, with commands coordinating everything?
Should the gate be one subsystem, the flywheel another, and the intake/transfer a third?
Or should all four mechanisms live together in a single subsystem?

To help answer that question, here is one critical question you should always ask:

# Can the user mess up the robot with the controls you are about to give them?

Here, “user” means the person writing commands, button bindings, and autos, not the driver.

Commands that are exposed should just work, even when combined in unexpected ways. A well-designed robot should not offer commands that, when used incorrectly, can:

* Damage the robot
* Jam mechanisms
* Put the robot into a hard-to-recover-from state

Giving the user independent control of the transfer motor without coordinating the gate would be problematic. Forgetting to lower the gate could inject a ball into a stationary flywheel, causing a jam.

Likewise, giving control of the intake motor without the transfer motor is not useful; you can't actually successfully intake balls that way.

This tightly couples the gate, intake motor, and transfer motor. What about the flywheel?

The worst-case misuse would involve injecting a ball into a flywheel that isn't spinning—again, a likely jam, or stopping the flywheel when we are shooting. That alone suggests the flywheel belongs in the same subsystem as the rest of the ball handler subsystem.

But this isn't the only question you should ask:

# Is there any utility in separating actuators into different subsystems?

Driving the robot is obviously unrelated to ball handling. But is running the flywheel independently from intake and transfer useful?

One advantage of splitting subsystems is reduced complexity. Smaller subsystems are easier to understand, test, and maintain. This is one of the main reasons command-based robots exist—to avoid dumping all complexity into one giant class.

A second advantage is reusability.  If a subsystem might be used on another robot, that has utility in and of itself.  For example, you can put a flywheel on another robot and use the same flywheel subsystem as we use on this robot.  

# Having it both ways

It turns out, you don't have to give up the benefits of having separate subsystems in order to put all the logic into a single subsystem.

_There's nothing preventing a subsystem from privately owning its own set of subsystems._

That means we can have separate subsystems for each actuator, and then combine them into a single virtual `BallHandlerSubsystem`.

Ultimately, the goal is to have public commands and subsystems such that:

* Unsafe states are impossible or very hard to reach
* Commands express intent, not low-level motor control
* The system remains understandable

The important thing is that whatever controls you expose make it easy for the user to do the right thing—and hard to do the wrong one.

In our case, we're going to write a virtual `BallHandlerSubsystem` that is composed of several smaller subsystems.