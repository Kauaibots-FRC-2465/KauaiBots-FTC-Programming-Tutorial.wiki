Now it's time to finally write an OpMode that lets us drive the robot around.  All the hard work is behind us... and the code we now write will be clearer than more traditional robot programs.  All the complexity has been hidden away.  Let's use our new commands.

# Create the class DecodeTeleop
* Create a new Java Class called `DecodeTeleop` in the org.firstinspires.ftc.teamcode package and add it to git.
* Make it extend CommandOpMode (`extends CommandOpMode`)

# Make DecodeTeleop be an opmode
* Above the class declaration, add
```
@TeleOp(name = "2025 Decode TeleOp", group = "20311")
```
@TeleOp is called an annotation.  It's a part of the FTC library, and it's how the code knows to add your class as an opmode.  You can use any name you want, and it will show up grouped together with other OpModes that have the same group name.  In the current version of Driver Station, the group names aren't visible.

# Create a variable for the PedroPathingSubsystem
* Write:
```
private PedroPathingSubsystem pps;
```

# Override initialize
Every CommandOpMode you write must override `initialize()`.  Remember, the `@Override` annotation means you are replacing a method in the superclass with your own.  In this case, the override is required because the method is **abstract** in the superclass.  The method is called when you press **INIT** on the Driver Hub.   Write:
```
    @Override
    public void initialize() {
```

# Create the subsystem using the hardwareMap
The hardwareMap is automatically supplied to us by CommandOpMode.  We just need to pass it to subsystem constructors.  Write:
```
        pps = new PedroPathingSubsystem(hardwareMap);
```

`gamepad1.left_stick_y` is not a very descriptive name.  It's also long.  Let's create suppliers with better names.  We'll use them a few times.
# Create some `Supplier<Float>`s for the forward, strafe, and turn powers
On the gamepad, positive is down and on the right.  This is opposite our convention.
* Write:
```
        Supplier<Float> fwdSupplier = () -> -gamepad1.left_stick_y;
        Supplier<Float> strafeSupplier = () -> -gamepad1.left_stick_x;
        Supplier<Float> turnSupplier = () -> -gamepad1.right_stick_x;
```
Remember, these are nameless functions, or **lambdas**.  It may look like they have names, like `fwdSupplier`, but `fwdSupplier` is the name of the variable that holds the lambda, not the name of the lambda.  You could write `strafeSupplier = fwdSupplier` if you wanted to, and they would now both hold references to the same nameless function.  It wouldn't be very useful, but you could do it.  We can pass the references to these nameless functions around like they were any other data.

# Create an instance of `cmdGoFieldOriented`
Often, we want to be able to reuse commands in different places.  Let's create an instance of `cmdGoFieldOriented` and save it for later use.
* Write:
```
        Command goFieldOriented = pps.cmdGoFieldOriented(fwdSupplier, strafeSupplier, turnSupplier, true);
```
`pps.cmdGoFieldOriented` creates a new field-oriented drive command, and we pass our three `Supplier<Float>`s (forward, strafe, and turn) as well as `true`/`false` to determine whether to apply the brake when we aren't moving.  The three suppliers will be called by the command every loop to retrieve the named values.

# Set the field-oriented direction by creating and immediately scheduling it so it runs. 
A command is a class, and when you call one of the command methods we wrote, you are getting a Command object back.  Normally you would save an object for reuse later, but in this case we won't have any need to reuse the command, so we can just use it right away, and then forget about it.
* Write:
```
        pps.cmdSetFieldForwardDirection(0).schedule();
```
`pps.cmdSetFieldForwardDirection(0)` creates the command, and `.schedule()` schedules the command with the Command Scheduler.  During scheduling, the Command Scheduler runs the command's `.initialize()` immediately, which in turn calls the lambda we supplied to `InstantCommand` in the subsystem.  It's a little different in FRC --- there it wouldn't run until the next robot loop.  In FRC, you might need to add an additional public method in the subsystem that _isn't_ command based if it's really necessary for it to run immediately and not 20ms later.  Of course, for a command like this, 20ms is nothing.  We could easily set field forward just a little later than right now.


# Set the default command for the PedroPathingSubsystem
Each subsystem can have a **default command**.  This is a command that is automatically run on the subsystem when no other command is being run.  In our case, in TeleOp mode, if we're not auto-parking, and we're not aiming, and we're not following a path, we want to have field-oriented drive.  So we'll set it as the default.

```
        pps.setDefaultCommand(goFieldOriented);
```

We've finished a simple OpMode.  Quick, right?

This is why command programming is so powerful.  We hide all the nasty details of how things work behind the scenes, and when we write the actual robot program, it's very easy to understand.  All we're doing is telling the robot to drive, and from where it should get its direction information.  This is called "declarative" programming, because we don't tell the robot _how to drive_, we just tell it _to drive_, and it does.

All the imperative programming has been hidden away in the subsystem, and it's not even very complicated.

Commands are able to repeatedly reuse the subsystem, and the OpMode can repeatedly make use of commands.

[Compare your code to mine](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/15-Create-the-decodeTeleOp/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTeleop.java) to be sure it's right, then deploy it and try to drive!  Keep your finger ready to hit stop in case something goes wrong...  

Don't forget to press `Select + A` on the control pad to register your controller.