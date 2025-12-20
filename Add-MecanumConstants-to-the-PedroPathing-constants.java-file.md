PedroPathing must be set up for your specific robot before it can be used.  The information PedroPathing needs all goes into one file, TeamCode\java\org.firstinspires.ftc.teamcode\pedroPathing\Constants.java  Except or minor changes, we will be following the [official instructions](https://pedropathing.com/docs/pathing/tuning/setup).

* Open `TeamCode\java\org.firstinspires.ftc.teamcode\pedroPathing\Constants.java` in Android Studio

Our tutorial robot uses a mechanum drive, so we need to set it up:
* Just after `public class Constants {`, add the following lines:
    public static MecanumConstants driveConstants = new MecanumConstants()
            .maxPower(1)
            .rightFrontMotorName("rf")
            .rightRearMotorName("rr")
            .leftRearMotorName("lr")
            .leftFrontMotorName("lf")
            .leftFrontMotorDirection(DcMotorSimple.Direction.REVERSE)
            .leftRearMotorDirection(DcMotorSimple.Direction.REVERSE)
            .rightFrontMotorDirection(DcMotorSimple.Direction.FORWARD)
            .rightRearMotorDirection(DcMotorSimple.Direction.FORWARD)
* `MecanumConstants` will be in red.  This is a class we have not yet **imported** into our file, so we can't yet access it.  Hover over `MecanumConstants` for a moment with the mouse, and a message should pop up with the error, "Cannot resolve symbol 'MechanumConstants', with the blue text `Import class` below.  Click `Import class`, and Android Studio will automatically modify your code by adding an import command at the top of your file needed to import the class.
* Import DcMotorSimple the same way.
* .maxPower(1) sets the default maximum allowable drive power for the mecanum motors
* .rightFrontMotorName("rf") sets the name of the right front motor.  This is not the name we used in our robot configuration.  We used, rightFront.  Change "rf" to "rightFront", and the others to read leftFront, rightBack, and leftBack.
