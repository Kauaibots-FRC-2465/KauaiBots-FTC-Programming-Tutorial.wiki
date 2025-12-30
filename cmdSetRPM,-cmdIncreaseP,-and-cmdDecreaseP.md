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

In this case, the online documenation isn't quite enough because it happens to be written in Kotlin, which is a different language that can interoperate with Java.  You can still learn a lot from them, including finding important keywords.  If the docs are missing or unclear, you can try finding a working example online or in the code of your own project.  One of the best ways to get help if the documentation fails you is to ask for it from another student, either in real life, the FTC Discord, or on Chief Delphi.  Of course, you can always ask a mentor for help.

In this case, you already have a perfect example hiding in the `pedroPathing/Tuning.java` file.

```
telemetryM = PanelsTelemetry.INSTANCE.getTelemetry();
```

When you know the feature name but not the exact method call, use **Ctrl-Shift-F** (Find in Files) and try different keywords.  For instance, you could search for "PanelsTelemetry" or "Panels Telemetry".  If you happen to know some text that is involved, that's often a good thing to search for.  Finding this particular answer is tough.  In this case, we already knew PedroPathing uses Panels.  And the PedroPathing documentation told us about the Drawing class it uses.  That's a searchable bit of text we can steal straight from documentation.  You can search for "class Drawing", which will take you to the Tuning.java file.  From there it's just a matter of detective work to find the relevant line of code.  Remember to keep an eye out for breadcrumbs like this, because sometimes you have to get creative to find answers.  It's important you copy any relevant imports.  You might even need to add dependences and imports to the Gradle files if the library is not already available to you.

Remember, you don't need to understand everything you see. You're just trying to find one example to get you going.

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






