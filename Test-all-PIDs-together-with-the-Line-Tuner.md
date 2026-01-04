* In the tuning Op-Mode, select Manual -> LineTuner.

The LineTuner activates all PIDs at the same time.  When the robot reaches the end of paths, you may find it jitters again.  Go back and adjust your lateral and heading feed forward values (F coefficients) as well as PID switch points, and possibly also your drive P value, until the robot doesn't shake excessively at the end points.

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/9-Test-all-PIDs-together-with-the-Line-Tuner/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)