Software projects are usually worked on by teams of people.  They all need access to the latest code and the ability to share changes with each other.  A 'Version Control System' is the kind of software that makes this possible.

"Git" is the specific versional control software that KauaiBots (and most other teams) uses for this purpose.  Git stores code in a 'repository', which is a directory structure (ask a mentor if you don't know what that means) that contains a history of every change made to the code over time.  Each program has its own repository, and repositories can be stored on your own computer or hosted on a server where they can be accessed by everyone on the team.  GitHub is a public Git server and website that many FTC teams use to host their repositories.

To "clone" a repository means to make a copy someone else's repository that you can modify.  This is necessary because you can't modify someone else's repository without their permission.

The name of the program that makes the FTC robot run is "FTC Driver Station", and the FIRST project that builds this program is called "FtcRobotController", a "template" project written by FIRST that is updated every year for that year's game.  You must use the right version of the FtcRobotController project for the year you are competing in!  Every robot in FTC runs a _**modified**_ copy of this FtcRobotController.  Normally you get your copy of FtcRobotController from FIRST (it's the official template) by "cloning" their template and then modifying it by adding new files (first calls these files "teamcode") that contain the code for your own robot.

But FIRST is not the only place to get a copy of this template.  There are many libraries available that offer extra functionality to robots, and most of them offer a modified version of the official FtcRobotController, that has their library _preinstalled_.

We will be using a path-following library called PedroPathing.  There is also RoadRunner and other software, but we prefer PedroPathing because it is easy to use and fast to set up.  PedroPathing is a library that makes it easy to write autonomous programs where the robot moves on its own using odometry.  In the world of software, it is best not to reinvent the wheel, so we will clone their copy of FtcRobotController instead of the cloning the official FIRST version.

_Note_:   There's no reason not to use the PedroPathing version of FtcRobotController, because any teamcode files you might create for use with FIRST's version of FtcRobotController could be directly copied to and would still be completely compatible with PedroPathing's version of FtcRobotController.  Likewise, if you created teamcode files for Pedro-Pathing's version of FtcRobotController that don't explicitly _use_ PedroPathing, you could just copy them over to the official FIRST version of FtcRobotController and they would continue to be completely compatible with that version.

1. Create a folder in your documents folder called FTC, and inside that a folder named 2025-Decode-Tutorial.
1. Start android studio.  If you get the wizard, hit next, and select "Custom".  Then, deselect the Performance and Android Virtual Device options and finish installing the software.
1. Click Clone Repository on the "Welcome to Android Studio" screen.  (Alternatively, go to file->new->from version control)
1. With version control set to Git (the default), enter the URL of the repository you wish to clone, in this case https://github.com/Pedro-Pathing/Quickstart
1. Change the directory to point at the 2025-Decode-Tutorial folder you made earlier.  (This is where the clone will be saved.)
1. If necessary (the clone button is greyed out), click the blue "Download and Install" button to get a copy of Git.
1. Click 'Clone'
1. Check the "Trust all projects in 'FTC' folder" box, and then click the blue "Trust 'FTC' Folder" button.

_Advanced note_: Did you want to add Pedro-Pathing to an already existing project?  Follow the manual installation instructions on their website.

