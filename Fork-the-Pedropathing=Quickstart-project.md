## What's a fork?
Software projects are usually worked on by a team of people who all need access to the latest code.  They need to be able to share any changes they make, too.  A "Version Control System" is software that makes this possible.  "Git" is the specific versional control software that KauaiBots (and most other teams) uses for this purpose, and GitHub is the website where we and most other teams store our code.  "Git" stores code in "repositories", one repository for each program (robot's source code).

To "fork" a repository means to make a copy someone else's code that belongs to you and which you are allowed to edit.

The name of the program that makes the FTC robot run is "FtcRobotController", a "template" program written by FIRST that is updated every year for that year's game.  (You must use the right version of FtcRobotController!)  Every robot in FTC runs a _**modified**_ copy of this FtcRobotController.  Normally you get your copy of FtcRobotController from FIRST (it's the official template) by "forking" their template and then you modify it to make your robot's program.

But they're not the only place to get a copy of this template.  There are many libraries available that offer extra functionality to robots, and most of them offer a copy of FtcRobotController that has their library _already installed_.

We will be using a library called PedroPathing.  (There is also RoadRunner and other software, but we prefer PedroPathing because it is easy to use and fast to set up.)  PedroPathing is a library that makes it easy to write autonomous path following programs (where the robot moves on its own) using odometry (hardware that measures how far the robot moves in each direction).  In the world of software, it is best not to reinvent the wheel, but to use what other people have already written as much as you can, so we will fork their copy of FtcRobotController instead of the FIRST version.

You may need a mentor's help with this next part: it's important that the version of software on the Control Hub be compatible with the version of FtcRobotController that you'll be using on the Driver Station.  This means there's a small gotcha when it comes to following this tutorial:

1. You could use the version of PedroPathing that was used when this tutorial was written, which was [v2.0.4](https://github.com/Pedro-Pathing/Quickstart/archive/refs/tags/v2.0.4.zip), in which case you must also install the version of the Dr