We are going to start tuning the flywheel PID.  To tune the PID, it's necessary to have telemetry so we can see how the flywheel is behaving.  We're going to add a few commands that:

* Run the flywheel at a fixed RPM while streaming live data to Panels
* Let us bump the PID P gain up and down while the flywheel is running

# Add Panels telemetry support to FlywheelSubsystem

## Add a new telemetry member variable
Add a new category comment `// Telemetry` near the other categories at the top of the class, and add a member variable under it to get the Panels telemetry instance:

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

If you look at the Panels documentation for [Graph](https://panels.bylazar.com/docs/com.bylazar.graph/), note it shows the line "private val panelsTelemetry = PanelsTelemetry.telemetry".  This is Kotlin, but the key here is PanelsTelemetry.telemetry.  You could learn about [Calling Kotlin from Java](https://kotlinlang.org/docs/java-to-kotlin-interop.html#static-methods), in which case you would learn that Kotlin classes often have an associated INSTANCE member variable, and from there you could type `PanelsTelemetry.INSTANCE.` and see that there is a `.getTelemetry` object that returns a TelemetryManager.

But let's be honest.  That's a difficult way to figure it out.

Often, a better way is just to figure out how other people did the same thing.  In this case, you already have a perfect example hiding in the `pedroPathing/Tuning.java` file.

```
static TelemetryManager telemetryM;
...
telemetryM = PanelsTelemetry.INSTANCE.getTelemetry();
```

When you know the feature name but not the exact method call, press **shift** twice in a row (Find Eveywhere) and try different keywords.  In this case, you know that the documentation involves `PanelsTelemetry`, and searching for that term takes you straight to the PedroPathing example.

If the docs are missing or unhelpful, you can try finding a working example online, too.  One of the best ways to get help if the documentation fails you is to ask for it from another student, either in real life, the FTC Discord, or on Chief Delphi.  Of course, you can always ask a mentor for help.  When you find an example, don't forget to copy any relevant imports.  If the example wasn't from your own project, you might even need to install a library by adding dependencies and possibly imports to the Gradle files.

Remember, you don't need to understand everything you see. You just need to find an example to get you going.

# Add a command to run the flywheel while streaming telemetry

We already have `cmdSetRPM(...)`, which runs the flywheel based on a requested RPM and an `isFinished` supplier.  We'll build on that.

## Create cmdTuneWithTelemetry
Add a new public command:

```
    public Command cmdTuneWithTelemetry(double rpm) {
```

### Print the Panels URL once, then return a command
At the top of this method, write:

```
        Log.i("FTC20311", "Panels is located at http://192.168.43.1:8001");
```

Now return a `cmdSetRPM` command that:
* Always requests the `rpm` that was passed into `cmdTuneWithTelemetry`
* Never ends (it should keep running until something else interrupts it)
* Sends a bunch of flywheel values to Panels on every cycle

Write:

```
        return cmdSetRPM(()->rpm, () -> {
            if(stableCount<STABLE_WHEN_AT_SETPOINT_COUNT)
                Log.i("FTC20311", "stablecount = "+stableCount);
            panelsTelemetry.addData("flywheel/measured rpm", getMeasuredRPM());
            panelsTelemetry.addData("flywheel/requested rpm", stableRPM);
            panelsTelemetry.addData("flywheel/stabilityCount", Math.min(stableCount, STABLE_WHEN_AT_SETPOINT_COUNT));
            panelsTelemetry.addData("flywheel/isStable", isStable);
            panelsTelemetry.addData("flywheel/isJammed", isJammed);
            panelsTelemetry.addData("flywheel/PID P gain", pidP);
            panelsTelemetry.update();
            return false;
        });
    }
```

A few notes:
* We return `false` so the command never finishes.
* `stableRPM` is the current target RPM inside the subsystem (it comes from the supplier set by the command).
* `panelsTelemetry.update()` pushes the data out to Panels.

# Add commands to bump the P gain up and down

We want quick “nudge” buttons for tuning.  We're going to change `pidP` by about 2% each tap.

## Create cmdIncreaseP
Add a new public command:

```
    public Command cmdIncreaseP() {
        return new InstantCommand(() -> {
            pidP*=1.02;
            basicPID.setP(pidP);
        });
    }
```

## Create cmdDecreaseP
Add a new public command:

```
    public Command cmdDecreaseP() {
        return new InstantCommand(() -> {
            pidP/=1.02;
            basicPID.setP(pidP);
        });
    }
```

Notice that these are `InstantCommand`s: they do one quick action and then finish immediately.

Compare what you've written against RESULT 26.






