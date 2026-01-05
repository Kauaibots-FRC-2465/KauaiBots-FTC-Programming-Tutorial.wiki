Let's start with the `FlywheelSubsystem`.  We already know we want it to be owned by the `BallHandlerSubsystem`, so we're not going to try to incorporate ball-handling specific timing logic into it.

# Determine the requirements

## How will people want to use this subsystem?
* They will want to be able to change the speed at which they launch objects in comfortable units
* They will want to be able to find the motor constants and tune the PID that controls the flywheel easily
* They might want to be able to reverse or jiggle the flywheel to un-jam it

## What information could this subsystem possibly provide to a user?
* Information about whether the flywheel is running at the requested speed
* A way to know if a shot has been made
* A way to know if there is a jam

## What would be some cool reach/future implementation goals for this subsystem?
* Auto tuning
* Neural network-based speed control
* Live feed-forward tuning to compensate for battery voltage
* Gain scheduling for fast spin-up
* Soft initial acceleration to protect the geartrain/chain (don't just go from forward to reverse in a single tick, make a slow transition over 50ms.)

# Set the final requirements
The `FlywheelSubsystem` constructor will take:
 * A reference to the `hardwareMap`, the Control Hub voltage sensor, the number of counts per flywheel rotation, the flywheel diameter in inches

...and will have a member function:
 * `addFlywheelMotor` that adds a motor to the flywheel.  Calling this multiple times allows you to have two or more tandem flywheel motors

...and the commands:
 * `cmdSetRPM`, `cmdSetIPS` sets the flywheel speed in rotations per minute or inches per second and has a Boolean supplier that indicates when the command should complete.  This way the user of the command can make the command uninterruptable using `UninterruptibleCommand` and lock out external changes to the flywheel speed and still end the command when finished.
 * `cmdTuneMotorConstants`, to automatically find the motor constants `kS` and `kV`
 * `cmdTuneWithTelemetry(rpm, isFinished)` set the flywheel speed, but also transmits data to [Panels](http://192.168.43.1:8001) for tuning
 * `cmdIncreaseP`, `cmdDecreaseP` increases and decreases the PID P value by the amount given (the resulting P can be seen in panels.)
 * `cmdWaitForFlywheelStable`, finishes when the flywheel has been at the requested speed for a predetermined number of samples
 * `cmdWaitForLaunchStart`, finishes when there is a predetermined drop in RPM after the flywheel had become stable, indicating object injection was successful but not yet complete
 * `cmdWaitForLaunchEnd`, finishes when `cmdWaitForLaunchStart` is true and the velocity of the flywheel has started rising again for a predetermined number of samples, indicating the launched object is no longer absorbing energy from the flywheel and the shot is complete.  Resets the launch detection algorithm.
 * `cmdUnjam`, jiggles the flywheel forward/backward repeatedly
And have the following capabilities:
 * Offers a jam signal
 * Send the requested velocity and actual velocity to Panels for graphical tuning
