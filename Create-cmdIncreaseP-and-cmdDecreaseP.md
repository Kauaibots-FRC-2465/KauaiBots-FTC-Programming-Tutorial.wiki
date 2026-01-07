We are going to start tuning the flywheel PID.  To tune the PID, it's necessary to have telemetry so we can see how the flywheel is behaving.  We're going to add a few commands that:

* Run the flywheel at a fixed RPM while streaming live data to Panels
* Let us bump the PID `P` gain up and down while the flywheel is running

# Add Panels telemetry support to FlywheelSubsystem

## Add a new telemetry member variable
Add a new category comment `// Telemetry` under the other categories at the top of the class, and add a member variable under it to get the Panels telemetry instance:

```
// Telemetry
private TelemetryManager panelsTelemetry = PanelsTelemetry.INSTANCE.getTelemetry();
```

We know we wanted to use Panels telemetry, but how could you have found out about `TelemetryManager` and `PanelsTelemetry.INSTANCE.getTelemetry()`?

In Java, you usually don’t have to guess how to call a library.  You can almost always find one real example and copy the pattern.

## Start with the official docs
If the library has online documentation, check that first.  Good docs usually show:
* what class you should use
* how to get an instance
* one or two short examples

In this case, the online documentation isn't quite enough because Panels happens to be written in a language called Kotlin.  Kotlin can interoperate with Java, which is why it's possible to use Panels from Java.  You can still learn a lot from its online documentation, including finding important keywords.  

If you look at the Panels documentation for [Graph](https://panels.bylazar.com/docs/com.bylazar.graph/), note it shows the line `private val panelsTelemetry = PanelsTelemetry.telemetry`.  This is Kotlin, not Java.  (Don't try to copy this into your code!)  The key point here is to note the identifier `PanelsTelemetry.telemetry`.  You could learn about [Calling Kotlin from Java](https://kotlinlang.org/docs/java-to-kotlin-interop.html#static-methods), in which case you would learn that Kotlin classes often have an associated INSTANCE member variable, and from there you could type `PanelsTelemetry.INSTANCE.` and see that there is a `.getTelemetry` method that returns a TelemetryManager.

But let's be honest.  That's a difficult way to figure it out.

Often, a better way is just to figure out how other people did the same thing.  In this case, you already have a perfect example hiding in the `pedroPathing/Tuning.java` file.

```
static TelemetryManager telemetryM;
...
telemetryM = PanelsTelemetry.INSTANCE.getTelemetry();
```

When you know the feature name but not the exact method call, press **shift** twice in a row (Find Everywhere) and try different keywords.  In this case, you know that the documentation involves `PanelsTelemetry`, and searching for that term takes you straight to the PedroPathing example.

If the docs are missing or unhelpful, you can try finding a working example online, too.  One of the best ways to get help if the documentation fails you is to ask for it from another student, either in real life, the FTC Discord, or on Chief Delphi.  Of course, you can always ask a mentor for help.  When you find an example, don't forget to copy any relevant imports.  If the example wasn't from your own project, you might even need to install a library by adding dependencies and possibly imports to the Gradle files.

Remember, you don't need to understand everything you see. You just need to find an example to get you going.

# Add a command to run the flywheel while streaming telemetry

We already have `cmdSetRPM(...)`, which runs the flywheel based on a requested RPM and an `isFinished` supplier.  We'll build on that.

## Create `cmdTuneWithTelemetry`
To tune the PID, we just need to be able to spin to a specific speed and watch the behavior of the flywheel at that speed.  We'll take the speed to test at as a parameter.  Note this command won't end by itself, so you'll want to bind it in such a way that it only runs when a button is held down, or you'll have to interrupt or cancel the command.

* Add a new public command:

```
    public Command cmdTuneWithTelemetry(double rpm) {
```

As a convenience to ourselves and anyone else that might use the subsystem, let's print a link to the panels URL in the logcat.  Write:

```
        Log.i("FTC20311", "Panels is located at http://192.168.43.1:8001");
```

Normally when we use `cmdSetRPM`, we would pass in a lambda for the rpm and a lambda for telling the command when to finish.  That would look like this:

```
        return cmdSetRPM(()->rpm, () -> false);
```

But, remember, lambdas don't have to be that short.  They can include an entire code block, so long as they return the required value.
```
        return cmdSetRPM(()-> {
                // You can do whatever you want here
                // so long as you
                return rpm;
            }
            , () -> {
                    // You can do whatever you want here
                    // so long as you
                return false;
            });
```

It's important to remember that other code chooses when to call your lambda.  When you pass a lambda to other code, often you don't know exactly how it will be used.  The first lambda is how `cmdSetRPM` gets the requested RPM.  But how many times does it call the lambda?  Does it pass the lambda onto other functions?  We wrote it, and I don't even remember.  It's possible we'll change the code in the future.

But the second lambda, the one that checks if we are finished, is just passed along as a the `isFinished()` `BooleanSupplier` and we never call it directly.  According to the library, `isFinished()` gets called exactly once per cycle.  If we put some code in there, it should run exactly once every cycle.

Now, we can't guarantee that will be the behavior forever, so whatever we put inside this lambda must not cause a problem if it runs more than once, or doesn't run at all, in any given cycle.  But we can still take advantage of this behavior by leveraging it to send telemetry.  Causing the lambda to behave this way creates a **side effect**: it does something more than what the lambda was intended to do.  Generally, intentionally introducing a side-effect is a bad idea.  In fact, it's would be a good rule to say you should always try to avoid causing side effects.  But here we can justify it a bit by saying this code doesn't run under normal operation, is only used for tuning, and behaves a bit like debug code in that we want to add some output to some code that already exists.  If this were a commercial project, the code would likely be rejected for causing a side effect.

We'll put our telemetry code inside the `isFinished` lambda because we expect `SolversLib` to call it exactly once per cycle.  Everything we send to Panels will be available to graph and view in Panels with any web browser on the same network as the robot.

* Add some telemetry to the isFinished lambda:
```
        return cmdSetRPM(()->rpm, () -> {
            if(stableCount<STABLE_WHEN_AT_SETPOINT_COUNT)
                Log.i("FTC20311", "stableCount = "+stableCount);
            panelsTelemetry.addData("FlywheelSubsystem/getMeasuredRPM", getMeasuredRPM());
            panelsTelemetry.addData("FlywheelSubsystem/stableRPM", stableRPM);
            panelsTelemetry.addData("FlywheelSubsystem/stableCount", Math.min(stableCount, STABLE_WHEN_AT_SETPOINT_COUNT));
            panelsTelemetry.addData("FlywheelSubsystem/isStable", isStable);
            panelsTelemetry.addData("FlywheelSubsystem/isJammed", isJammed);
            panelsTelemetry.addData("FlywheelSubsystem/pidP", pidP);
            panelsTelemetry.update();
            return false;
        });
    }
```
The strings, like "FlywheelSubsystem/stableRPM", don't mean anything.  You could put anything you want there.  I just chose this notation so I know what subsystem each value belongs to.

There's no need to calculate anything.  `stableRPM` `stableCount`, `isStable`, and `isJammed` are all updated each cycle by periodic().  Panels doesn't update every code cycle, so rapidly changing data like `stableCount` needs to be sent via the log.  However, logging a lot of data can eat up a lot of bandwidth, can even overflow the logs buffer.  It's important not to send unnecessary data, which is why we only send it when we're not stable.  This way we can see show the `stableCount` evolves and alter STABLE_WHEN_AT_SETPOINT_COUNT if we think it's necessary.  Once we've added everything we want to add, `panelsTelemetry.update()` pushes the data out to Panels.

Telemetry updates are CPU intensive, so you shouldn't send data to Panels unless you really have a use for it.  Try to only call `panelsTelemetry.update()` once per cycle, if possible.  Often programs will call `panelsTelemetry.update()` only once per cycle directly from the OpMode, but we are striving to keep the subsystem completely independent of the OpMode so it can be easily reused in another robot.  Since we only send telemetry during tuning, this is fine.  If we wanted to send telemetry normally, it would be better to have a "`.sendTelemetry(TelemetryManager panelsTelemetry)`" method in the subsystem that was regularly called from the OpMode.

# Add `cmdIncreaseP` and `cmdDecreaseP`

We want to be able to increase and decrease `P` so we can tune it.  Rather than increasing or decreasing it by a fixed amount, we'll adjust it by 2% each time the command is called.  This command cannot require the subsystem.  If it did, every time we increased `P` while tuning it would cancel our tuning command.  That's why there's no `, this` in parameter list of `new InstantCommand`. 

* Add the new public command:

```
    public Command cmdIncreaseP() {
        return new InstantCommand(() -> {
            pidP*=1.02;
            basicPID.setP(pidP);
        });
    }
```

* And now add a second, parallel, `cmdDecreaseP` that implements `pidP/=1.02;`.

Compare what you've written against [this.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/26-cmdSetRPM%2C-cmdIncreaseP%2C-and-cmdDecreaseP/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java)