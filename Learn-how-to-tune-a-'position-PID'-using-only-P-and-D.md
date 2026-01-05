One of the single most important skills you will need when setting up a robot is the ability to properly **tune** a **PID**.

The PID controller was an important invention that was first formally analyzed in 1922 and is used in many engineering applications, and not just for mechanical devices.  It can be used to control temperature, the concentration of chemical reagents... just about anywhere that you have a quantity that can both be measured and changed indirectly by some other control.

PIDF stands for
* **P**roportional
* **I**ntegral
* **D**erivative
* **F**eed Forward

You will often hear or read PID when the device is actually a PIDF, simply because "Pid" is easy and quick to say.  A PID is a PIDF without feedforward, though many people say PID when they mean PIDF.

The PIDF controller obeys a simple formula that makes it possible for engineers to analyze systems mathematically, though in FTC and FRC most teams don't bother to do those calculations.  Instead, we just experiment until we get reasonable values.  Some advanced teams use a program called SysId to help determine some of these constants.

There are two ways to come to understand the PID controller.  The first, traditional method, is to understand the PID through math.  Read, as best you are able, FIRST's [Introduction to PID](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/introduction-to-pid.html) article.  Don't worry if you don't understand everything.  Feel free to ask a mentor for help.  Once you've read that page, stop and come back for more explanation.

# Things to know about PIDs

## PIDs don't have to control position

A PID can control many things... position, velocity, concentration, temperature, etc.  In robotics, we are most often interested in controlling position and velocity.  A position PID measures and reacts to errors in position.  A velocity PID measures and reacts to errors in velocity.

Because of this, what P controls, what it means, changes depending on context.  You can't take what you know about a PID that is trying to control position and apply it to a PID that is trying to control velocity.  They work differently, they control and measure different quantities, even if the PID ultimately determines how much voltage to apply to a motor.

## Language matters

When discussing PIDs, words like "input" and "output" can be ambiguous, and that causes confusion.  As much as possible, try to stick to unambiguous terminology:

* **Set point**
  * The position, velocity, concentration, temperature, etc., _you would like_ the thing you are trying to control to have.
  * Also known as the reference, command, target, demand, or goal
* **Process variable**
  * The position, velocity, concentration, temperature, etc., the thing you are trying to control _actually has_.
  * Also known as the measurement, feedback, or state
* **Error**
  * (Set point) - (Process variable)
  * Also known as tracking error, control error, or deviation
* **Effort**
  * In our case, how much voltage to apply to the motor (or heat to add, or extra reagent to inject)
  * Also known as control output, actuator command, drive signal

# The Most Important Position PID Parameters
* In a position PID, the set point represents the position you want your device to be, the process variable represents the position your device actually is, and the error represents the distance between those two points.
* One direction will be positive, the other negative.

## P value
* The P term multiplies the **position error** (**difference** between the setpoint and the device's current position.)
* The effort due to the P term will tend to push the device toward the setpoint proportionally to how far they are separated.

## D value
* The D term multiplies the **derivative of position error** (**derivative of the difference** between the setpoint and the device's current position.)
* ... huh?!
* There's an analogous way to think about how it acts!
  * If you've had calculus, the derivative of the difference between two quantities is the same as the difference of the derivatives of two quantities.
* Imagine two ways to visualize a man dragging a boulder with a rope...  
  * Is the man dragging the boulder with a rope...
  * Or is the boulder trying to prevent the man from walking...?
* You could also say the D term multiplies the **velocity error** (**difference** between the _velocity of the setpoint_ and the device's _current velocity_.)
  * Note that this is just a way of thinking about it.  We are measuring position, not velocity.  But the **effect** is due to velocity.
  * We usually set the setpoint and forget it, so the _velocity of the setpoint_ is
    * Momentarily non-zero, because we just set it and it jumped from one value to another ("derivative kick")
      * Some PIDs ignore the derivative of the setpoint (assume it is 0.)
    * 0, because we haven't changed it recently and it's not moving at all
  * If the set point velocity is 0, the error is 0-actual velocity, which means the effort generated by the D term is proportional to the negative of the current actual velocity
  * The effect is that the D term tends to act as a brake that is proportional in strength to the velocity of the process variable.
* The effort due to the D term will tend to **slow** the device proportionally to how fast it is moving, so long as the setpoint wasn't *just changed*.
* The effort due to the D term will tend to "**kick**" the device for a single PID cycle proportionally to how much the setpoint changed if it was *just changed*.  This is usually a hard, short kick (impulse) and is generally undesirable as it can lead to damaged gears and chains.  (Again, some PIDs avoid this by not including the derivative of the setpoint in the calculation.)

## F value
* The F value behaves differently depending on who designed the PID, and you must figure out how it works!  Specifically for position PIDs, usually
  * Sometimes the F value is simply added to the effort no matter what
  * Sometimes the F value is added to the effort after multiplying by -1 if the error is negative
  * Sometimes F isn't supported
* Used to overcome friction, counteract gravity, or drive the system predictively

# Experiment with PIDs
* Visit [Tuning a turret - Pure Feedback Control](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/tuning-turret.html#pure-feedback-control) and adjust ONLY the kP (P term) and kD (D term) values.  Drag the red dot with the mouse to adjust the set point and watch the purple dot (process variable) and see how the system responds.
  * In this demo, kV is the F term for this PID.  The V in kV stands for velocity (of the setpoint).  kV is multiplied by the velocity of the setpoint and added to the effort.  For many reasons, we almost never write robot PIDs using kV, so just leave it set to 0.
  * The circle has a discontinuity on the left side.  If you move past 180, the setpoint jumps from 180 degrees to -180 degrees.
  * Every time you click on the circle, the position of the purple dot resets.
  * You can drag the red dot wherever you want.  The purple dot shows the response of the system as driven by the PID.
* Learn the effects of P and D.  For each, think about what the purple dot does, and why:
  * Move the red dot with all terms set to 0.
  * With D at 0, set P to .07 and move the red dot.
  * With D at 0, set P to .7 and move the red dot.
  * With D at 0, set P to 2 and move the red dot.
  * Set P back to 0 and change D to 0.01
    * Move the red dot clockwise slowly
    * Move the red dot clockwise abruptly
    * Move the red dot counterclockwise slowly
    * Move the red dot counterclockwise abruptly
  * With P at 0, set D to 0.2 and move the red dot
  * With P at 0, set D to 0.3.  What's going on?!
    * High P and high D values are both unstable!
* Try fully tuning this PID
  * Find a P and D value that, when combined, make the purple dot move to the red dot as fast as possible.  A high P can cause overshoot because the purple dot is moving too fast when it reaches the red dot.  Increasing D slows the purple dot down when it gets moving at high speed, as long as there isn't too much.  How can these two things work together to make the response of the purple dot really fast but without dramatically overshooting the red dot?

# Important warning
 * The built-in motor controller hardware-based "position PID" in the FTC robot is not actually a position PID at all!  It's a complicated DUAL layer PID that we will discuss more later.  For now, just be aware that if you want a true position PID, you'll need to make a "software PID" and not use the built in motor controller PID which ignores the feedforward value, even though you can set one.
  * Details: The "position PID" consists of two PIDs stacked on top of each other.  The "effort" generated by a simple P-only position PID is used as the set point for the motor controller's velocity PID.  Both the velocity PID and position PID must be tuned separately properly to use "Run To Position" hardware motor controller "PID".
