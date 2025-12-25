We're going to start with the flywheel subsystem because it's the more generic of the two.  This will, hopefully, allow us to design a more general-purpose subsystem.  The risk of starting with the ball handler system is that we could end up locking ourselves into a design that dictates the design of a less useful flywheel subsystem.  We would rather our ball handling subsystem conform to the design of our intentionally designed flywheel subsystem.

# How will people want to use this subsystem?

* Obviously, you will want to be able to change the speed to launch objects with the flywheel
* You might want to be able to eject an object without launching if you decide you have the wrong object
* You might want to reverse the flywheel to un-jam it
* You might want to abruptly change speeds after completing a shot to put a second shot in a different location
* You would want to be able to tune the PID that controls the flywheel

# What might go wrong when trying to achieve these goals?

* You could spin up for one shot at one speed, and then issue a command to change the speed to a second shot before the first shot is compete
* You could shut own the flywheel (put it in idle) before the shot is complete, causing it to undershoot, or worse, jam
* You could shoot before spinning up to full speed

# What information could this subsystem possibly provide to a user?

* Information about whether the flywheel is running at the requested speed
* If possible, feedback on if a shot has been made
* If possible, feedback on if there is a jam

# What would be some cool reach/future implementation goals for this subsystem?

* Auto tuning
* Neural network based speed control
* Live feed-forward tuning to compensate for battery voltage
* Gain scheduling for fast spin-up
* Soft initial acceleration to protect the geartrain/chain (don't just go from forward to reverse in a single tick, make a slow transition over 50ms.)

# Come up with a design to address these requirements

The key problem with flywheels is they need some sort of "lock" capability to prevent them from being re-tasked too soon.  For example, suppose the user has a trigger to launch balls.  When they press the trigger, the flywheel spins up and launches the ball when the flywheel is at speed.  When they let go, the flywheel spins back down.  If the user were to let go of the trigger just as a ball was injected, the flywheel would slow down before the ball is actually launched --- no good.  Yet we want to be able to change speeds while we are launching so that we can, at least potentially, fire "on the fly" while moving.   We might need to continuously vary our speed to account for our current position and velocity, ensuring that the flywheel is going the right rate for the moment the ball is finally injected.  If we allow the flywheel to be set at any time, that opens the possibility to the user using that capability to mess up the launch speed.  This is why we were considering making the flywheel part of the ball handling subsystem in the first place.

# Think about possible different solutions

* Find a way to tell the user that the flywheel is busy, so the user knows not to change the speed.  That could be something like a "setBusy" commmand with an "isBusy" method.
  * Pros: obvious and easy
  * Cons: puts the responsibility for properly using setBusy on the user... and getting that logic right can be tricky.
* Give the flywheel different lockable "modes" and only switch between modes when the lock is removed.
  * Pros: Makes locking easier, because now the different modes each separate locks.  If only one piece of code is responsible for one lock, there's less of a chance of messing up the logic.
  * Cons: We have to guess all the modes a robot might need when we haven't even seen the game!
* Let the ball handler system create and own the flywheel subsystem so the user never even sees it
  * Pros: We don't have to anticipate what functions we might need offer 0ahead of time and makes the subsystem much easier to design and code
  * Cons: We dump the sequencing logic responsibility back on the Ball Handler (but not the hardware interface or control logic).

Having the ball handling subsystem create and own a flywheel subsystem is a perfectly acceptable thing to do.  This is a sort of hybrid approach: we get all the logic control from one subsystem, yet we still have a reusable flywheel subsystem.  In fact, there's no reason we can't do this for the gate, intake, transfer actuators as well.

That doesn't mean that we have to put all the responsibility on the ball handling subsystem though.  We can still offer rudimentary services in the flywheel itself.  What kind of things should the flywheel subsystem be capable of doing that all robots need?

# Set the final requirements
 * Set a requested velocity
 * Know when the velocity is _stable_: at the requested velocity and also not accelerating away from it
 * Send the requested velocity and actual velocity to FTC Dashboard for graphical tuning
 * Report when there is an abrupt drop in velocity, indicating object injection was successful, but not that the launch is complete
 * Report when there is there is a subsequent increase in velocity, indicating the launch has completed
 * Report when there is a jam (velocity drops below some threshold)
 * Offer an un-jam mode that runs the flywheel forward/backward repeatedly
 * Have the ability to run in brake or coast modes
 * Accepts a hardware map and device name


