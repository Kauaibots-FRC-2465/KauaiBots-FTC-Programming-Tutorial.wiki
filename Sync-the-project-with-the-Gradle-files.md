A complex piece of software, like FtcRobotController, is made up of code written by the user as well as code written by others.  Code written by other programmers is often distributed as a set of files called a **library**.  Different languages handle libraries in different ways, but in Java, libraries are nothing more than sets of files that are added to your project.

In the old days, you would download these files and add them manually to your project.  If the library was changed by the author of the library, you would need to download the new version of the library files and incorporate them manually into your project.

This was inconvenient, so software was written to automatically manage this process.  The software used in Android Studio to do this is called **Gradle**.  Gradle does more than manage libraries, but that's a big part of what it does.

In the FtcRobotController project you will see many *.gradle files in the _Gradle Scripts_ virtual folder in the left pane of Android Studio.  The asterisk in *.gradle is called a wildcard, and it means any text can appear in that position.  So `build.gradle` and `build.common.gradle` are both *.gradle files.  A virtual folder is a folder that doesn't actually exist in the directory structure but contains a list of related files from multiple subdirectories in the project for convenient access.  You will see that there are multiple build.gradle files in the virtual folder, and that is because they actually belong to different folders.

The contents of these files tell Android Studio what libraries are being used, where to get them, and what versions of those libraries should be used.

These *.gradle files are not a part of Java, and are not understood by the Java compiler.  They are only understood by the **Gradle** program, which can be run separately and will automatically download the required library files and put them into the project according to what is in the *.gradle files, along with handling other project setup tasks.

Any time these *.gradle files are changed, **Gradle** must be run again in order to **sync** the project with the modified Gradle files.

* Click the Sync Project with Gradle files button in the upper right corner of Android Studio.  The icon looks like <img width="32" height="37" alt="image" src="https://github.com/user-attachments/assets/aa914e0f-2687-4245-9f53-8cfcd768441b" />

If you are asked to upgrade the Gradle files to a newer version (see below), DON'T do it.  This can cause severe problems.  Click the blue "more" button, and then select "Don't show again"
<img width="351" height="124" alt="image" src="https://github.com/user-attachments/assets/21e1218d-44a4-45db-bcaa-6ea52dbe4e53" />
<img width="385" height="195" alt="image" src="https://github.com/user-attachments/assets/4ce8d37e-a168-4c4f-99d3-ebdf99e4fbd0" />
