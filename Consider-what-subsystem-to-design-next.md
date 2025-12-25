One of the most difficult aspects of creating a subsystem is deciding what should belong in it and what it should be responsible for.

This robot has two motors involved in ball handling: an intake motor and a transfer motor. The intake motor is designed to ingest balls quickly, while the transfer motor carefully injects balls into the flywheel.

### During ball intake, several things must happen in the correct order:
1. A gate drops.
1. The intake motor spins rapidly while the transfer motor spins slowly.
1. Once intake is complete, the intake motor briefly backs up to relieve pressure.
1. A moment later, the transfer motor backs up slightly to reverse-preload the front ball so it isn’t accidentally injected.
1. Finally, the gate is raised.

### During ball launch:
1. Wait until the flywheel is at speed.
2. Freeze the flywheel in shooting mode.  Speed adjustments are allowed, but stopping, reversing, or switching to eject mode is not.
3. The transfer wheel rotates forward to start injecting a ball.
4. A moment later, the intake motor advances to move remaining balls into firing position.
5. Wait until the next ball is in firing position.
6. Unfreeze flywheel control.

So how should we design our subsystem (or subsystems)?

Should the intake, transfer, gate, and flywheel all live in separate subsystems, with commands coordinating everything?
Should the gate be one subsystem, the flywheel another, and the intake/transfer a third?
Or should all four mechanisms live together in a single subsystem?

To help answer that question, here is one critical question you should always ask:

# Can the user mess up the robot with the controls you are about to give them?

Here, “user” means the person writing commands, button bindings, and autos --- not the driver.

Commands that are exposed should just work, even when combined in unexpected ways. A well-designed robot should not offer commands that, when used incorrectly, can:

* Damage the robot
* Jam mechanisms
* Put the robot into a hard-to-recover-from state

For example:

Giving the user independent control of the transfer motor without coordinating the gate would be problematic. Forgetting to lower the gate could inject a ball into a stationary flywheel, causing a jam.

Likewise, giving control of the intake motor without the transfer motor is not useful; you can’t actually successfully intake balls that way.

This tightly couples the gate, intake motor, and transfer motor. What about the flywheel?

The worst-case misuse would involve injecting a ball into a flywheel that isn’t spinning—again, a likely jam, or stopping the flywheel when we are shooting. That alone suggests the flywheel belongs in the same subsystem as the rest of the ball-handling system.

But this isn't the only question you should ask:

# Is there any utility in separating actuators into different subsystems?

Driving the robot is obviously unrelated to ball handling. But is running the flywheel independently from intake and transfer useful?

One advantage of splitting subsystems is reduced complexity. Smaller subsystems are easier to understand, test, and maintain. This is one of the main reasons command-based robots exist—to avoid dumping all complexity into one giant class.

A second advantage is reusability.  If a subsystem might be used on another robot, that has utility in and of itself.

Ask yourself:

* Is there something valuable the intake can do without the flywheel?
* Is there something valuable the flywheel can do without coordinated ball handling?

The intake isn't very useful without the flywheel.  But a flywheel *is useful* if we were to take the whole flywheel and _put it on another robot_.   Note that a gate subsystem would be small and not that useful on another robot by itself.  An intake motor without a transfer wheel with commands specific to this year's bot... again, not that useful.

But a flywheel with a shooting interlock _is_ something that shows up in FTC about every 4 to 5 years.

# Making a decision

There is no single correct answer. The goal is to design subsystems and commands such that:

* Unsafe states are impossible or very hard to reach
* Commands express intent, not low-level motor control
* The system remains understandable

The important thing is that whatever controls you expose make it easy for the user to do the right thing—and hard to do the wrong one.

In our case, we're going to choose to have an DecodeBallHandler subsystem and a Flywheel subsystem.  We'll have to figure out how to make them cooperate, but the lure of having two less complicated subsystems, one of which could be reused in the future, is just too great to ignore.