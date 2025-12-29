* Write a `DecodeTuning` OpMode that appears in the menu as `2025 Decode Tuning` under the group `20311`.
* Add `VoltageSensor` variables named `controlHubVSensor` and `expansionHubVSensor`
* Add a single FlywheelSubsystem named `fs`.  The flywheel has 28 counts per revolution, and is 3 inches in diameter.
* Add a `GampadEx` named `driverGamePad`
* Add `GamepadButtons` named `flywheelTuneMotorConstantsButton` and `flywheelIdleButton`
* Use this code to get the Control Hub voltage sensor:
```
        String hubName;
        try {
            hubName = "Control Hub";
            controlHubVSensor = hardwareMap.get(VoltageSensor.class, hubName);
            hubName = "Expansion Hub 2";
            expansionHubVSensor = hardwareMap.get(VoltageSensor.class, hubName);
        }
        catch (Exception ignored) {
            throw new IllegalArgumentException("Failed to get " + hubName + " voltage"+
                    " sensor.  You may need to power cycle the Robot.  (Did you verify the name"+
                    " you gave matches what you set in the robot configuration?)");
        }
```
* Bind the buttons via `whenPressed` to the appropriate commands

Refer to `DecodeTeleop.java` if you need help.

[Compare it to mine.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/23-Create-a-DecodeTuning-OpMode/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTuning.java)