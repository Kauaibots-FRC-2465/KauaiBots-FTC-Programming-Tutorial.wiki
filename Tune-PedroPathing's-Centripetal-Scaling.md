In addition to PIDs, PedroPathing needs one more constant to help it navigate curves.

Follow the instructions for finding the correct centripetalScaling on the [Centripetal](https://pedropathing.com/docs/pathing/tuning/pids/centripetal) page.

NOTE: You may find (I did!) that your drive P is way too high as you run this test.  If your robot takes a path that doesn't look anything like a semi-circle, try lowering your P... maybe as much as by half or more! See if that helps "round out" the path.  Then adjust your drive P and centripetalScaling until you get a nice clean quarter circle.

Don't forget to write your constants to the Constants.java file.

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/10-Tune-PedroPathing's-Centripetal-Scaling/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)