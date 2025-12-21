One of the single most important skills you will need when setting up a robot is the ability to properly **tune** a **PID**.

The PID controller was an important invention that was made in 1922 and is used in many engineering applications, and not just for mechanical devices.  It can be used to control temperature, the mixing of chemistry... just about anywhere that you have a quantity that can both be measured and changed indirectly by some other control.

PID stands for
* **P**roportional
* **I**ntegral
* **D**erivative
* **F**orced

The PIDf controller obeys a simple formula that makes it possible for engineers to analyze systems mathematically, though in FTC and FRC we don't bother to do those calculations.  Instead, we just experiment until we get reasonable values.

There are two ways to come to understand the PID controller.  The first, traditional method, is to understand the PID through math.  Read, as best you are able, FIRST's [Introduction to PID](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/introduction-to-pid.html) article.  Once you've read that page, stop and come back for more explanation.

### Things to know about PIDS

## PIDs don't have to control position

A PID can control many things... position, velocity, concentration, temperature, etc.  In robotics, we are most often interested in controlling position and velocity.  A position PID measures and reacts to errors in position.  A velocity PID measures and reacts to changes in velocity.

Because of this, what P controls, what it means, changes depending on context.  You can't take what you know about a PID that is trying to control position and apply it to a PID that is trying to control velocity.  They work differently, they control and measure different quantities, even if the output of the PID ultimately determines how much voltage to apply to a motor.

## Language matters

When discussing PIDs, words like "input" and "output" can be ambiguous, and that causes confusion.  As much as possible, try to stick to unambiguous terminology:

* **Set point**
  * The position, velocity, concentration, temperature, etc., _you would like_ the thing you are trying to control to have.
  * Also known as the reference, command, target, demand, or goal
* **Output**
  * The position, velocity, concentration, temperature, etc., the thing you are trying to control _actually has_.
  * Also known as the process variable, measurement, feedback, or state
* **Error**
  * (Set point) - (Process variable)
  * Also known as tracking error, control error, or deviation
* **Effort**
  * In our case, how much voltage to apply to the motor (or heat to add, or extra chemistry to inject)
  * Also known as control output, actuator command, drive signal

### Position PIDs
* In a position PID, the set point represents the position you want your device to be, the output represents the position your device actually is, and the error represents the distance between those two points.
* One direction will be positive, the other negative.

## P value
* The P term acts on the **displacement** of the setpoint from the device's current position.
* The effort due to the P term will tend to push the device toward the setpoint proportionally to how far they are separated.

## D value
* The D term acts on the **derivative of displacement** of the setpoint from the device's current position.
* ... huh?!
* There's an analogous way to think about how it acts!  Imagine a man dragging a boulder with a rope...
  * Is he dragging he bolder with a rope...
  * Or is the boulder trying to prevent him from walking...?
* The D term acts on the **displacement** of the _velocity of the setpoint_ from the devices' _current velocity_.
  * We usually set the setpoint and forget it, so the _velocity of the setpoint_ is
    * Either high, because we just set it and it jumped from one value to another or
    * 0, because we haven't changed it recently and it's not moving at all
* The effort due to the D term will tend to **slow** the device proportionally to how fast it is moving, so long as the setpoint wasn't *just changed*.
* The effort due to the D term will tend to **briefly accelerate** the device proportionally to how far the setpoint changed if it was *just changed*.

## F value
* The F value behaves differently depending on who designed the PID, and you must figure out how it works!
  * Sometimes the F value is simply multiplied by the setpoint
  * Sometimes the F value is multiplied by the velocity of the setpoint
  * Sometimes the F value is simply added to the output

### Try it yourself
* Visit [Tuning a turret - Pure Feedback Control](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/tuning-turret.html#pure-feedback-control) and adjust ONLY the kP (P term) and kD (D term) values.  Drag the red dot with the mouse to adjust the set point and watch the purple dot (output) see how the system responds.
  * In this demo, kV is the F term for this PID.  The V in kV stands for velocity (of the setpoint).  kV is multiplied by the velocity of the setpoint and added to the effort.  For many reasons, we almost never write robot PIDs using kV, so just leave it set to 0.
  * The circle has a discontinuity on the left side.  If you move past 180, the setpoint jumps from 180 degrees to -180 degrees.
  * Every time you click on the circle, the position of the purple dot resets.
  * You can drag the red dot wherever you want.  The purple dot shows the response of the system as driven by the PID.
* Learn the effects of P and D.  For each, think about what the purple dot does, and why:
  * Move the red dot with all terms set to 0.
  * With D at 0, set P to .05 and move the red dot.
  * With D at 0, set P to 1 and move the red dot.
  * Set P back to 0 and change D to 0.01
    * Move the red dot clockwise slowly
    * Move the red dot clockwise abruptly
    * Move the red dot counter clockwise slowly
    * Move the red dot counter clockwise abruptly
  * With P at 0, set D to 0.2 and move the red dot
  * With P at 0, set D to 0.3.  What's going on?!
* Try it tune this PID yourself
  * Find a P and D value that, when combined, make the purple dot move to the red dot as fast as possible.  A high P can cause overshoot because the purple dot is moving too fast when it reaches the red dot.  Increasing D slows the purple dot down when it gets moving at high speed, as long as there isn't too much.  How can these two things work together to make the response of the purple dot really fast but without dramatically overshooting the red dot?

### Important warning
 * The built in motor controller hardware based "position PID" in the FTC robot is not actually a position PID at all!  It's a complicated DUAL layer PID that we will discuss more later.  For now, just be aware that if you want a true position PID, you'll need to make a "software PID" and not use the built in motor controller PID which does not have a proper forcing term.
  * Details: The "position PID" consists of two PIDs stacked on top of each other.  The output of a simple P-only position PID feeds the input to the motor controller's velocity PID.  That is, the position error sets a velocity for the motor proportional to the error.  Both the velocity PID and position PID must be tuned separately properly to use "Run To Position" hardware motor controller "PID".
