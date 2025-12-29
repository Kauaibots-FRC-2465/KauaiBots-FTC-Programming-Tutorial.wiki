# Override initialize()

* Add a new public Command cmdTuneMotorConstants
```
    public Command cmdTuneMotorConstants() {
        return new OverrideCommand(this) {
            
        };
    }
```

* Add a new private local double `requestedVoltage`.
* Add an `@Override` for `public void initialize()`
We're going to start our test by applying 2 volts.  That enough to guarantee we break static friction, but not very high.  Because commands can be reused, we need to reset all the variables to their starting values inside of initialize().
* Inside initiailize(), set requestedvoltage to 2
* Set the class's `motorVoltageSupplier` member to a lambda that returns `requestedVoltage`.

As soon as `initialize()` runs, the flywheel will spin up.

# Override execute()

Now we need to collect data and increase the voltage in `execute`.

* Add an `@Override` for `public void execute()`

We need to know when the flywheel becomes stable before we take a velocity reading.  Velocity readings are naturally a bit noisy, but as the wheel spins up, the velocity will constantly increase.  Once the flywheel reaches full speed, velocity readings will start to bounce around their average value.  We can know that the flywheel is stable simply by watching for the velocity to drop, counting how many times we see it happen, and assuming we are stable once we've seen the velocity drop enough times.  It's necessary to see several velocity drops so we don't accidentally trigger on noise right when the motor starts or when it is almost, but not quite, at equilibrium.  To do this, we'll need variables for holding a counter, a constant to compare it to, and the last velocity of the motor.

*Add to the anonymous class the private member variables 

