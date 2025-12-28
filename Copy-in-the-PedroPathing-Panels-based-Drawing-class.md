PedroPathing has the ability to show information about our robot in FTC Dashboard.

To do that, there is a prewritten class they offer we need to add to our project.

# Add the PedroPathing Drawing class
* right click on TeamCode\java\org.firstinspires.ftc.teamcode and select New -> Java Class
* Name the new class Drawing
* Click the blue *Add* button when asked if you want to add this file to Git
* To the top of the file, just below the `package` line, add the imports as instructed by [PedroPathing for the _FTC Dash_ Drawing class](https://pedropathing.com/docs/pathing/dashboard).  You can ignore the stuff about @Configurable, that's only for the tuning.java file.
* Replace the `public class Drawing {` and `}` lines with the Drawing class as instructed by [PedroPathing for the _FTC Dash_ Drawing class].
* Import each missing class (If there is a conflict, be sure to import the method from the right library.  Most of the time that will be Gradle: com.pedropathing:...)  Try to do this on your own.  Check the hints if you need help
* We won't be able to access this class if it's not **public**.  Change the line `class Drawing {` to read `public class Drawing {`.


HINTS:
     import com.pedropathing.follower.Follower;
     import com.pedropathing.geometry.Pose;
     import com.pedropathing.math.Vector;
     import com.pedropathing.paths.Path;
     import com.pedropathing.paths.PathChain;
     import com.pedropathing.util.PoseHistory;

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/13-Add-PedroPathing-Drawing-Class/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/Drawing.java)

 
