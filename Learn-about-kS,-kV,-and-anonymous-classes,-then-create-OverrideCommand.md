At this point it will be hard to test the code without having the flywheel motor's `kS` and `kV` constants.

# What are `kS` and `kV`?

When you apply a voltage to the leads of an idealized unloaded motor, that voltage creates a current in the motor's windings that applies a **torque**, or "turning force", to the motor.  That torque adds energy to the motor, causing it to accelerate.  But if an applied voltage causes torque, why does the motor stop faster when it reaches a certain speed?

Motors and generators are nearly identical in construction. As the motor spins, it generates a voltage that is proportional to the spin rate called a **back EMF**.  The voltage it generates opposes the applied voltage.  The _effective voltage_ that the motor sees equals the applied voltage minus the back EMF.

As the motor spins faster, the back EMF rises and gets closer to the applied voltage.  Once the back EMF and the applied voltage are the same, the motor stops accelerating.

Because the back EMF rises almost perfectly linearly with respect to the rotational speed of the motor, the motor's speed will rise almost perfectly linearly with respect to any voltage you apply to the motor leads.  When the motor is at full speed, if everything were ideal, there would be no more current flowing through the motor's wires because it would be generating a voltage equal to the voltage that was applied.

But that's only true for an idealized unloaded motor.  Real motors have wires with resistance and drive loads.  A load, from this point of view, is anything that adds an additional torque requirement.  For instance, you could partially brake the motor by rubbing something against the shaft, and this would impart a mostly constant torque load to the motor.  To supply additional torque, the motor needs additional current.  This current has to run through the windings of the motor, and that generates a voltage according to **Ohm's law**, _voltage_ = _current_ * _resistance_.  This causes a voltage drop across the motor’s winding resistance, leaving less of the applied voltage available to balance the back EMF. The higher the torque, the lower the steady-state speed.

In summary, the motor spins faster until the back EMF is equal to the applied voltage minus whatever voltage is needed to fight any external torque.  As long as that torque is constant, the relationship between speed and applied voltage is still linear.

In a flywheel, there isn't much constant external torque, but it does exist: it's caused by friction.  When the flywheel isn't moving, it is subject to **static friction**, and a certain amount of force is required just to get it moving at all.  Once it is moving, friction drops to a slightly lower level called **kinetic friction**, which applies a mostly constant torque to the motor.  Although the flywheel has mass, and extra torque is required to accelerate it, once it is at speed, the only extra torque that is required comes from this friction.  Thus, the mass of the flywheel doesn't affect how fast the flywheel can turn very much; it generally only affects how _long it takes for the flywheel to spin up_.

This is an important fact to keep in mind:  a lot of teams think that a heavier flywheel is always better.  But a heavier flywheel takes longer to spin up, and when it launches a ball, it still slows down, just not as much.  And crucially, it takes _just as much energy to return the flywheel to the prior speed_!  What a heavier flywheel does for you is to reduce the change in speed of the flywheel as the object launches.  You want just enough mass to be able to launch the ball at a sufficient speed, and no more.

If you plot the speed of the flywheel vs the applied voltage, you can draw a mostly straight line through the values.  Here's a real plot I took from our robot:

<img width="714" height="496" alt="image" src="https://github.com/user-attachments/assets/b38dae78-e0da-4d3b-ab2f-715115cd8a50" />

The slope of this line is what we call `kV` in our code.  It's how much voltage is needed to increase speed of the motor by 1 RPM.  (Note we use volts/RPM, where most libraries would use volts/(radians per second).)  The y-intercept of this line represents how much voltage is needed to counter the constant torque due to friction, and that's what we call `kS`.  `kS` is actually a bit of a misnomer, because the `S` is supposed to stand for _static friction_... but how this value is typically used, it actually represents _kinetic friction_.

If we know `kS` and `kV`, we can calculate how much voltage to apply to the motor to get it to spin at a certain speed.  That's just, _voltage = `kS` + `kV` * speed_.  The speed won't be perfect, but it will be close, and we can use a PID to get us the rest of the way to the correct speed.

To find `kS` and `kV`, we need to apply a series of voltages to the motor and measure how fast the motor is spinning.  Then we need to find the line that best fits the points that we measure.  The process of finding this is called **linear regression**.  It's something you'll learn how to do in college or maybe an honors high school course.  But for now, we don't need to learn _how_ to do linear regression, we just need to know _what linear regression does_ -- that it finds the line that best fits the points it is given -- and use that knowledge, along with the help of libraries, to find the slope (`kV`) and y-intercept (`kS`) we should use for our flywheel subsystem.

# Learn about anonymous classes and create a new OverrideCommand type
Normally when we create a new command we have two options.  We can create a class that extends `CommandBase` in the same way that we write subsystems that override `SubsystemBase`, in which case we also need to write a **class factory** method that returns a new instance of the class in order to keep the system completely self-contained.  Alternatively, we can use one of the `CommandBase` derived helper classes, like `InstantCommand`, to pass in lambdas and skip the step of writing a new class.  But the way in which these helper classes is intended to be used doesn't allow us to add new member variables.

The `Command` we wish to write needs some additional member variables, and we're going to do it in a way that's not covered by library documentation.  We'll use something called an **anonymous class** to add the new variables via inheritance and still instantiate the class at the same time.  Anonymous classes have no name but are subclass of another class.  You make one by creating an instance of a class and then immediately following it with a class definition as if you were writing a new class.  This has the effect of extending the original class.

`FunctionalCommand` is like `InstantCommand` and `RunCommand`, except it implements all the possible features of a command: `initialize()`, `execute()`, `end(interrupted)`, `boolean isFinished()`, and, optionally, the subsystem requirements.  We're going to create an instance of this class, but pass in empty lambdas that will never actually get used and override some of the just like we would do if we wrote a new class that extended `CommandBase`.

As an example, this:
```
    public Command cmdTuneKs() {
        return new FunctionalCommand(
                ()->{},
                ()->{},
                (interrupted)->{},
                ()->false,
                this
        ) {
           @Override
           public void initialize() { something(); }
        }
    }
```

is the unnamed equivalent of this:
```
   public class CmdTuneKs extends FunctionalCommand {
       @Override
       public void initialize() { something(); }
   }

   public Command cmdTuneKs() {
       return new CmdTuneKs();
   }
```

We've managed to turn two methods into one, but made the code longer in the process.  To fix this, we will create a new class called `OverrideCommand` that is intended to be overridden in this way and so doesn't take an lambdas.  We are creating **syntactic sugar**.

Add a new Java Class to the `org.firstinspires.ftc.teamcode` package called `OverrideCommand` that extends `FunctionalCommand`, and modify it to look like this:
```
public class OverrideCommand extends FunctionalCommand {
    public OverrideCommand(Subsystem... requirements) {
        super (()->{},
                ()->{},
                (interrupted)->{},
                ()->false, requirements);
    }
}
```

Now we get all the benefits of writing a new class (we can instantiate new variables) with the compactness of using a helper class:
```
    public Command cmdSomeCommand() {
        return new OverrideCommand(this) {
            private float newVariable;

            @Override
            public void initialize() {
               newVariable=0;
            }
        };
    }
```

Compare what you've written against [my example.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/20-Learn-about-kS%2C-kV%2C-and-anonymous-classes%2C-then-create-OverrideCommand/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/OverrideCommand.java)