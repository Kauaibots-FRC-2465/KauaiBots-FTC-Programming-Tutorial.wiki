We are going to start tuning the flywheel PID.  To tune the PID, it's necessary to have telemetry so we can see how the flywheel is behaving.  We're going to add a few commands that:

* Run the flywheel at a fixed RPM while streaming live data to Panels
* Let us bump the PID P gain up and down while the flywheel is running

# Add Panels telemetry support to FlywheelSubsystem

## Add a telemetry member variable
Add a new category comment `// Telemetry` near the other categories at the top of the class, and add a member variable under it to get the Panels telemetry instance:

```
// Telemetry
private TelemetryManager panelsTelemetry = PanelsTelemetry.INSTANCE.getTelemetry();
```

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






