You may have noticed it takes a long time to deploy the software to the robot.

If you are lucky and the library has been updated for the year in which you are completing, there is a library called "FTC Fast Load" that reduces the deployment time from 1+ minutes down to about 10+ seconds.  If you deploy 30 times in one day this will save you about 25 minutes!

There are some things you must know:
* FTC Fast Load has _been_ updated every year for a while, but not always at the _beginning_ of each year.  You might not be lucky enough to use it on your own robot at the beginning of the season.
* Changes sent to the robot using Fast Load are NOT permanent.  Power cycling the robot (changing the battery) will remove the changes.
  * This is actually great, because you can try code, and if it's bad, you can instantly get rid of it just by power cycling the robot!
* Sometimes Fast Load can cause bizarre robot behavior and/or cause program crashes.  If you use Fast Load and the robot doesn't behave as expected, try doing a full deploy to see if the problem goes away.  Adding a new import, adding or removing class fields or methods, and adding or removing classes often causes this problem.

The official instructions (we won't use) for installing FTC Fast Load can be found at https://github.com/MatthewOates36/fast-load.  They are a little confusing.  In particular, there is a "dot" notation for the .Gradle files which indicates bracketing levels inside the files.  You can compare below to the official instructions to see the relationship between the two.

For your robot (not the tutorial robot), you must replace the text "0.1.4-beta1" in the instructions (occurs once in each file below) with the correct version for your competition year.  Check the messages at the bottom of the installation instruction page to see if there is a newer version available for your season of FTC.  If not, you can try using the prior version to see if it still works.

Rather than modify the project's Gradle files to include FTC Fast Load, we will create two new Gradle files specifically for FTC Fast Load and then tell the original Gradle file to include our new Gradle file.  The method is a little different from the original instructions.

* In the folder window of Android Studio, click on the bold **TeamCode** folder in the root of the project (_not_ the org.inspires.ftc.teamcode folder inside TeamCode\java)

* Click the four-line hamburger in the upper left corner of Android Studio, select File -> New -> File, and use the name `ftc-fast-load-classpath.gradle`
* This file contains information on where to download the library and its dependencies, as well as the name of Java class that stores the Fast Load plugin for use inside the Gradle program.
* Click the blue **Add** button when asked if you want to add the new file to Git (this way it will be stored in our repository.)
* Add these lines to the file:

```
      repositories {
          mavenCentral()
          maven {
              url = 'https://www.matthewo.tech/maven/'
          }
      }
 
      dependencies {
          classpath 'org.team11260:fast-load-plugin:0.1.4-beta1'
      }
```

* Click the four-line hamburger in the upper left corner of Android Studio, select File -> New -> File, and use the name `ftc-fast-load-plugin.gradle`
* This tells Gradle to use the plugin that exists inside the class we previously loaded into Gradle.  It also contains information on where to download the library and makes the library class available inside our robot project, which is necessary because it is used by the plugin.  (Note: the same library file is used twice, once in Gradle, once in the robot code.)
* Click the blue **Add** button when asked if you want to add the new file to Git (this way it will be stored in our repository.)
* Add these lines to the file:

```
      apply plugin: 'org.team11260.fast-load-plugin'
 
      repositories {
          maven {
               url = 'https://www.matthewo.tech/maven/'
           }
      }

      dependencies {
          implementation 'org.team11260:fast-load:0.1.4-beta1'
      }
```

* Open the file `Gradle Scripts\build.gradle (Module :TeamCode)` in Android Studio
* Just below the line `apply from: '../build.dependencies.gradle'`, add these lines to apply the two files we created above.

```
      // Add Fastload library to Gradle JVM so it is available in Gradle
      buildscript {
          apply from: 'ftc-fast-load-classpath.gradle', to: buildscript
      }
      // Apply the plugin to Gradle and add ftc-fast-load classes to the project for use by the plugin
      apply from: "ftc-fast-load-plugin.gradle"
```

* On the right side of the window, click the Gradle icon (Elephant _without_ an arrow)

<img width="43" height="248" alt="image" src="https://github.com/user-attachments/assets/74230121-d1e6-41e2-b0ef-c0e6438d7d4e" />

* In the Gradle window, click the gear icon

<img width="503" height="193" alt="image" src="https://github.com/user-attachments/assets/0a5258c2-0cde-41b9-b519-4fb90d48bc0a" />

* Select "Gradle Settings..."

<img width="208" height="108" alt="image" src="https://github.com/user-attachments/assets/3f293087-f19c-40e5-984d-0ed0da1ac993" />

* Click Experimental on the menu on the left side of the Settings window

<img width="251" height="647" alt="image" src="https://github.com/user-attachments/assets/951189d6-1051-4dfb-91c3-d5cdb265eb8d" />

* Enable the `Configure all Gradle tasks during Gradle Sync (this can make Gradle Sync slower)` option and click OK

<img width="587" height="300" alt="image" src="https://github.com/user-attachments/assets/03e7e55e-2f68-4c8c-93db-8c40ea685f3c" />

* Click the `Sync Project with Gradle Files` (elephant-with-arrow at TOP) icon and look for the "BUILD SUCCESSFUL" message in the Build window (bottom right window with the "hammer" icon selected at the far left of the bottom half of Android Studio.)

* Connect the robot and run ADB and verify that `REV Robotics Control Hub v1.0` is the current device.

* In the Gradle window, navigate to `2025-Decode-Tutorial\TeamCode\Tasks\install` and double-click `reloadFastLoad`

<img width="507" height="578" alt="image" src="https://github.com/user-attachments/assets/e7eb1828-a7c0-434b-bbb1-f91cad18f945" />

* After a few moments, with the *Run Tab* (play icon) selected at the left, you should see `1 file pushed` in red followed by "BUILD SUCCESSFUL"

<img width="1183" height="248" alt="image" src="https://github.com/user-attachments/assets/54756754-aef9-49c1-94ae-959395d863f4" />

* On the right side of the window, click the Gradle icon (Elephant _without_ an arrow) to close the Gradle window

Congratulations, FTC-Fast-Load is now installed.

At the top, you can now select a configuration before you deploy

* TeamCode for a full deploy (when you want the code to stick around even after a power cycle or if the robot is being weird)
* reloadFastLoad for a fast deploy (when you want fast and don't care if the code sticks around) 

Note that if the robot isn't showing up with reloadFastLoad selected, you may need to briefly switch back to TeamCode to get it showing again.  Also, as a reminder, sometimes reloadFastLoad stops working correctly.  When that happens you can try power cycling the robot and doing another fast deploy, or you can try doing a full deploy.

<img width="535" height="157" alt="image" src="https://github.com/user-attachments/assets/054830c6-a7ff-4811-9f43-4303fb13a6b7" />

