Software projects are usually worked on by teams of people.  They all need access to the latest code and the ability to share changes with each other.  **Version Control Systems (VCS)** are programs that make this possible.

**Git** is the name of the version control system that KauaiBots and most other teams use.  Git stores code in a **repository**, which is a directory structure (ask a mentor if you don't know what that means) that contains a history of every change made to the code over time.  Each project has its own repository.  Repositories can be stored on your own computer or hosted on a server so they can be shared by the team.  **GitHub** is a public Git server and website that many FTC teams use to host their repositories.

To **clone** a repository means to make a local copy of a repository.  You can modify your own copy of a repository, but you need permission to send changes back to someone else's repository.

The app that runs on the Control Hub and controls the robot is called **Robot Control App**, and it is generated from an Android Studio project named **FtcRobotController**.  This project contains both the code you write (which FIRST calls **TeamCode**) and the core code provided by FIRST.  The "standard" way of creating a robot program is to clone FIRST's FtcRobotController project as a template, then modify it by adding custom code specific to your robot. FIRST updates this template every year, and you must use the version that matches the season in which you are competing.

But FIRST is not the only place to get a copy of this template project.  There are many libraries available that offer extra functionality to robots, and most of them offer a modified version of the official FtcRobotController that has their library _preinstalled_.

We will be using a path-following library called **PedroPathing**.  There is also RoadRunner and other software, but we prefer PedroPathing because it is easy to use and fast to set up.  PedroPathing is a library that makes it easy to write autonomous programs where the robot moves on its own using odometry.  In the world of software, it is best not to reinvent the wheel, so we will clone PedroPathing's version of FtcRobotController instead of the official FIRST version.

_Note_:   There's no reason not to use the PedroPathing version of FtcRobotController, because any TeamCode written for FIRST’s version of FtcRobotController will work unchanged with PedroPathing’s version, and vice versa, as long as the code does not explicitly use PedroPathing features.  Starting with PedroPathing preinstalled makes it much easier to use PedroPathing later because it doesn't need to be manually added.

### Clone the `Pedro-Pathing Quickstart` project

1. Create a folder in your **Documents** folder called `FTC`, and inside that a folder named `2025-Decode-Tutorial`.
1. Start **Android Studio**.
  1. If the setup wizard appears, click **Next**, choose _Custom_, deselect **Performance** and **Android Virtual Device**, then finish the installation.
1. Click **Clone Repository** on the _Welcome to Android Studio_ screen.  Alternatively, click the **hamburger** (the four horizontal lines in the upper left corner), go to File → New → Project from Version Control...
1. With version control set to **Git** (the default), enter the URL of the repository you wish to clone, in this case `https://github.com/Pedro-Pathing/Quickstart.git`
1. Change the directory to point at the `2025-Decode-Tutorial` folder you made earlier.  (This is where the clone will be saved.)
1. If the clone button is disabled, click the blue **Download and Install** button to install **Git**.
1. Click **Clone**
1. Check the **Trust all projects in 'FTC' folder** box, and then click the blue **Trust 'FTC' Folder** button.

### How to add PedroPathing to an existing project
If you already have an FTC project and want to add PedroPathing to it, follow the **Manually** subheading instructions on the [PedroPathing.com website.](https://pedropathing.com/docs/pathing/installation)
