The two motor classes you will find in the FTC Library are DcMotor and DcMotorEx.

The Ex stands for `extends`, because it `extends DcMotor`.  Both exist because FTC has been around for many years and gone though many revisions and additions over the years.  Once upon a time, there was no DriverHub, and before that there was no ExpansionHub, but instead something called the Core Interface Device Module by Modern Robotics.

<img width="1287" height="708" alt="image" src="https://github.com/user-attachments/assets/4670336e-63e7-49d5-9699-81c1661af60d" />

The CIDM was all that was available until 2017, and it had no velocity controller, servos required an external controller and the library at that time only supported very basic controls: power, direction, and an encoder count.  You had to pretty much write all your own code.

In 2017 the Expansion Hub came out and added velocity control.  To keep things compatible, DcMotorEx was written: everything DcMotor can do, DcMotorEx can do, plus more.

These days, there's no reason to ever instantiate a DcMotor directly, though you will still use it indirectly to access constants and methods inherited from DcMotor, like `DcMotor.ZeroPowerBehavior.BRAKE`.  Using DcMotor without DcMotorEx is for legacy hardware we no longer use.

You may have noticed that there is a Motor and MotorEx class inside of SolversLib.  These were inherited from FTCLib, and have not been maintained in years.  After looking at the code, I strongly recommend you *not* use these classes.  The velocity controller is inaccurate, has instability bugs, and the class also contains patches for bugs in the FTCCore library that have long since been patched.  You are better off using the official DcMotorEx classes.

As for the DcMotorEx class, there are some important things you need to know that the documentation doesn't make very clear:

1. `setVelocity` and `setTargetPosition` are not software control loops.  They send data to a _hardware_ motor controller built into the driver hub.
2. Every time you change something about a motor, a command has to be sent over an internal I2C connection, and I2C is slow.  (This is not the same I2C bus you have access to on the robot.)  You should try to avoid updates when possible.  Our flywheel and drive control are critical components that must be updated every cycle, and there we have little choice but to "spam" the I2C connection in order to keep everything stable.  But in other parts of the robot, we want to send as little data as possible, or we will end up slowing down the loop time of our robot.
3. `RUN_WITHOUT_ENCODER` mode is very simple.  You set a power between `[-1, 1]` that represents the fractional voltage available from the battery.  In other words, the voltage applied to the motor is (_applied voltage_) = (_input value_) * (_battery voltage_).  In order to send an exact desired voltage to the motor (so we get the same output every time), we can let (input_value) = (_desired voltage_) / (_battery voltage_), which is what we did in the flywheel.  That way, (_applied voltage_) = (_desired voltage_) / (_battery voltage_) * (_battery voltage_).  Notice _battery voltage_ cancels, leaving us with _applied voltage_ equal to _desired voltage_.
4. In `RUN_USING_ENCODER` mode, the `setVelocity` hardware controller has a PID that supports P, I, and F.  You should set D to 0, unless you want to limit the acceleration of the motor.  Avoid using I.  As before, tune F and then tune P.  Because we don't have access to the source code for the hardware motor controller, the units used by P, I, and F are unpublished.  Whereas the units in our velocity controller, volts per RPM, lead to very small values, like 0.0002, whatever units used in the hardware controller lead to P and F values closer to `10`.  `setPower` has some strange unclear effect when running in `RUN_USING_ENCODER`.  Don't use that function in this mode.  Only use `setVelocity`.
5. In `RUN_TO_POSITION` mode, the `setTargetPosition` hardware controller is what is known as a **cascaded controller**.  The output of the PID feeds the _input_ of the _code_ for the above velocity controller.  The output of the _velocity controller_ is then clamped by _setPower_.  This is very different behavior from `RUN_USING_ENCODER`.  If the _velocity controller_ has a non-zero P value set, it allows the controller to more accurately home in on the setpoint, but it does so at the expense of introducing a jittering behavior near the setpoint.  This behavior can be detrimental to handling objects, so it's usually best to just set the velocity PID P to 0 when using this mode.  Doing this has the effect of turning the `RUN_TO_POSITION` controller into a P only PID, because the only remaining velocity controller PID value is F, which just scales the output of the position PID.  That is, output becomes `error * constant` where `constant = (position P) * (velocity F)`.  Unfortunately, all this means if you want to switch between `RUN_USING_ENCODER` and `RUN_TO_POSITION`, you need to adjust the PID values each time to either use P or set it to 0 accordingly.  You also have to set the Position P value for the position controller and set an appropriate Power.  The position PID _only supports P_, so set I, D, and F to 0.  The lack of an F term in the position PID is why we had to write our own custom PID for the flywheel.  Remember, a motor will spin at some steady-state speed according to the voltage that is applied, so you can see that setPower puts a limit on how fast the actuator can rotate, while P adjusts how rapidly the voltage, and thus torque, increases away from the setpoint.
6. The PID values can be set in one of two ways.  There is a `setPIDFCoefficients` in which you supply coefficients along with the RunMode to apply them to.  That is, you would set coefficients for `RUN_USING_ENCODER` if you wanted to set the velocity PID coefficients, and `RUN_TO_POSITION` if you wanted to set the position PID coefficient.  There are two helper functions that make your code easier to read.  They are `setVelocityPIDFCoefficients` and `setPositionPIDFCoefficients`.  All they do is call `setPIDFCoeffiients` with the appropriate constant and forward your values, but the function names make your intent much clearer. 
7. Switching modes and adjusting PID values can cause the motor controller to briefly output 0 for one cycle causing your actuator to "hiccup".  If you are `COAST` you probably won't notice, but if you are in `BRAKE` this can be quite noticeable.  Be aware of this.

In summary:

* `RUN_WITHOUT_ENCODER`
  * use `setPower` to apply some specific fraction of battery voltage, nothing else matters
* `RUN_USING_ENCODER`
  * **avoid** `setPower`
  * Use `setVelocityPIDFCoefficients` to set P and F, but let I=0, D=0
  * use `setVelocity`
* `RUN_TO_POSITION`
  * Use `setVelocityPIDFCoefficients` to set velocity F=same as `RUN_USING_ENCODER`, but let P=0, I=0, D=0.  (makes position controller a "simple P-PID")
  * Use `setPositionPIDFCoefficients` to set position P
  * use `setPower` to set the maximum possible torque/free spin rate

