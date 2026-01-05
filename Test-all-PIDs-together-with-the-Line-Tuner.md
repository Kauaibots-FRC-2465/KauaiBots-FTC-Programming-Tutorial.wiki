* In the tuning OpMode, select `Manual` -> `LineTuner`.

The LineTuner activates all PIDs at the same time.  When the robot reaches the end of a path, you may find it jitters again.  Go back and adjust your translational and heading feedforward values (F coefficients) as well as PID switch point (deadband range), and possibly also your drive P value, until the robot doesn't shake excessively at the end points.  Remember to update the `Constants.java` file.

_HINT:_ Try setting each coefficient separately to 0 briefly to see what happens when the effect of that coefficient is removed.  This can help you identify which PID is contributing most to the jitter.

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/9-Test-all-PIDs-together-with-the-Line-Tuner/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)

