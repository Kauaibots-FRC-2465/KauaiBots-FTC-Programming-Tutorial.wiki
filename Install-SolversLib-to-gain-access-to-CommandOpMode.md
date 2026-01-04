Using the standard FTC library, your robot can be written using one of two opmode types:

* LinearOpMode (see https://gm0.org/en/latest/docs/software/getting-started/linear-opmode-vs-opmode.html)
  * The easiest to understand and get started with, but the least powerful and results in messy code for all but the simplest robots
  * Has one method you implement that behaves like a traditional program that starts at the top and runs to the bottom
* OpMode (see https://gm0.org/en/latest/docs/software/getting-started/linear-opmode-vs-opmode.html)
  * A more advanced opmode, but not the most advanced opmode
  * Runs a loop repeatedly, and you only run code that is necessary depending on the circumstances each loop
  * Has multiple methods you implement to provide different functionality at different opmode stages

We will be using SolversLib to gain access to an additional opmode type:
* CommandOpMode (see https://docs.seattlesolvers.com/command-base/command-system/robot-and-commandopmode)
  * The most advanced opmode
  * Has multiple methods you implement to provide different functionality at different opmode stages
  * Instead of using an **imperative** style of programming where you give step-by-step instructions to the robot
    * Set drive mode to RUN_WITHOUT_ENCODER
    * Set drive power to 0.3
    * Set intake mode to RUN_WITHOUT_ENCODER
    * Set intake power to 0.8
    * Set Destination to current position + 4
    * Wait until encoder equals destination
    * etc....
  * It lets you code with a **declarative** style of programming where you tell the robot what you want it to do:
    * enableIntake.andThen(driveForward(4)).andThen(disableIntake);

CommandOpMode is the opmode we use in FRC, and if you learn how to use this programming method in FTC, your transition to FRC will be much easier!

SolversLib is actually a fork of the project FTCLib which is no longer supported by the original author.  It is now renamed and maintained by SeattleSolvers.  Sometimes that happens to projects: each year you'll need to see if the projects you've used in the past are still supported.  If not, they might still work fine, and sometimes there will be someone else that takes over the project and keeps pushing it forward.

# Install SolversLib
We will do a modified version of the official installation.  Read, but don't follow, the instructions on the [SolversLib Installation - installing from scratch](https://docs.seattlesolvers.com/installation#id-3.-installing-from-scratch).

There are several steps we don't need to do.
* We don't need to add mavenCentral(), it already exists in the PedroPathing QuickStart project.
* The PedroPathing Quickstart project already has minSdkVersion set to 24
* multiDexEnabled true is not required unless you are using many libraries and exceed an internal limit.  It's only a precaution we don't need for now.  In the interest of keeping things simple, we'll add this later if we need it.
* The PedroPathing QuickStart project already uses JavaVersion.VERSION_1_8
* SolversLib has some extra addons for PedroPathing, but we're not interested in using their version... we will build our own subsystem for PedroPathing.  Their library just adds some commands, not a subsystem.  So ignore the text that says _Or, if you are using pedroPathing..._

You just follow the instructions for adding `implementation "org.solverslib:core:0.3.3"` to the dependencies block of the TeamCode Module, and, at the bottom of the section, don't miss the step of **Finally, follow the steps in the [Repositories](https://docs.seattlesolvers.com/installation#repositories) section.**

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/11-Install-SolversLib-to-gain-access-to-CommandOpMode/TeamCode/build.gradle)
