Let's start with the `FlywheelSubsystem`.  We already know we want it to be owned by the `BallHandlerSubsystem`, so we're not going to try to incorporate timing logic into it.

# Determine the requirements

## How will people want to use this subsystem?
* They will want to be able to change the speed at which they launch objects in comfortable units
* They will want to be able to tune the PID that controls the flywheel easily
* They might want to be able to reverse or jiggle the flywheel to un-jam it

## What information could this subsystem possibly provide to a user?
* Information about whether the flywheel is running at the requested speed
* Feedback on if a shot has been made
* Feedback on if there is a jam

## What would be some cool reach/future implementation goals for this subsystem?
* Auto tuning
* Neural network based speed control
* Live feed-forward tuning to compensate for battery voltage
* Gain scheduling for fast spin-up
* Soft initial acceleration to protect the geartrain/chain (don't just go from forward to reverse in a single tick, make a slow transition over 50ms.)

# Set the final requirements
The `FlywheelSubsystem` will supply these commands:
 * cmdSetDrivetrain, to tell the flywheel how many pulses per rotation the motor provides, what the gear ratio is, and what the diameter of the flywheel is
 * cmdSetVelocity, multiple versions, in ticks per second, motor rotations per second, wheel rotations per second, and surface inches per second, with and without brakeEnable
 * cmdWaitForStableVelocity
 * cmdWaitForLaunchStart, finishes when there is an abrupt drop in velocity from the set velocity, indicating object injection was successful but not yet complete
 * cmdWaitForLaunchEnd, finishes when there is a rise in velocity or return to set velocity following a launch start, indicating the launch has completed
 * cmdUnjam, jiggles the flywheel forward/backward repeatedly
And have the following capabiliites:
 * Offers a jam signal
 * Send the requested velocity and actual velocity to FTC Dashboard for graphical tuning
 * Handles multiple tandem motors
 * Accepts a hardware map and device name(s) in the constructor
