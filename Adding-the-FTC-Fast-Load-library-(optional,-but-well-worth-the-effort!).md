You may have noticed that it takes a pretty long time to deploy the software to the robot.  The old version has to be stopped, the new version has to be sent, and then the program has to be restarted, sometimes _twice_, before it is ready to be used.

If you are lucky and the library has been updated for the year in which you are completing, there is a special library we can add to our project called "FTC Fast Load" that allows you to send only your _teamcode_ code to the robot.  It reduces time needed to send your code from one to two minutes down to 4 seconds.

There are some problems with the library that you must be aware of:
* It's _been_ updated every year for a while, but not always at the _beginning_ of each year, so while you can use it for the tutorial, you might not be lucky enough to use it on your own robot
* Changes made sent to the robot using Fast Load are NOT permanent.  Power cycling the robot (changing the battery) will remove the changes.
  * This is actually great, because you can try code, and if it's bad, you can instantly get rid of it just by rebooting the robot!
* Fast Load is NOT compatible with OnBotJava (but we don't care because we don't use it).
* Sometimes Fast Load can cause bizarre robot behavior and/or cause program crashes.  If you use Fast Load and the robot doesn't behave as expected, try doing a full deploy to see if the problem goes away.

The original, official instructions for installing FTC Fast Load can be found at https://github.com/MatthewOates36/fast-load.  (We won't use them.)  You must replace the lines that contain version numbers with the correct version for your robot during the process.  For the tutorial robot, you use version 0.1.4-beta1, which was the version used in 2025.  You must check the messages at the bottom of the installation instruction page to see if there is a newer version available for your current season of FTC. 

Rather than modify the project's Gradle files to include FTC Fast Load, we will create a new Gradle file specifically for FTC Fast Load and then tell the original Gradle file to include our new Gradle file.

* In the folder window of Android Studio, click on the bold **TeamCode** folder in the root of the project (_not _the org.inspires.ftc.teamcode folder inside TeamCode\java)

* Click the four-line hamburger in the upper left corner of Android Studio, select File -> New -> File, and use the name `ftc-fast-load-classpath.gradle`
* This file contains information on where to download the library and its dependencies, as well as the name of java class that stores the Fast Load plugin for use inside the Gradle program.
* Click the blue **Add** button when asked if you want to add the new file to Git (this way it will be stored in our repository.)
* Add these lines to the file:

      repositories {
          mavenCentral()
          maven {
              url = 'https://www.matthewo.tech/maven/'
          }
      }
 
      dependencies {
          classpath 'org.team11260:fast-load-plugin:0.1.4-beta1'
      }

* Click the four-line hamburger in the upper left corner of Android Studio, select File -> New -> File, and use the name `ftc-fast-load-plugin.gradle`
* This adds the actual plugin into Gradle using the class we loaded in the prior file and makes the library available to our robot code (which will be used by the plugin.)
* Click the blue **Add** button when asked if you want to add the new file to Git (this way it will be stored in our repository.)
* Add these lines to the file:

      apply plugin: 'org.team11260.fast-load-plugin'
 
      repositories {
          maven {
               url = 'https://www.matthewo.tech/maven/'
           }
      }

      dependencies {
          implementation 'org.team11260:fast-load:0.1.4-beta1'
      }

* Open the file `Gradle Scripts\build.gradle (Module :TeamCode)` in Andriod Studio
* Just below the line `apply from: '../build.dependencies.gradle'`, add these lines

      // Add Fastload library to Gradle JVM so it is available in Gradle
      buildscript {
          apply from: 'ftc-fast-load-classpath.gradle', to: buildscript
      }
      // Apply the plugin to Gradle and add ftc-fast-load classes to the project for use by the plugin
      apply from: "ftc-fast-load-plugin.gradle"


By adding the information into separate files, the addition of fastload can be kept separated from the other files.

* Click the Sync Project with Gradle Files button