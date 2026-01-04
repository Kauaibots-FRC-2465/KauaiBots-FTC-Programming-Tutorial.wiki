_Note_: These instructions are Windows-specific.  You may have to ask a mentor for help getting `adb` into the `PATH` environment variable of other operating systems.

You are used to using windowed environments, but when programming you will often also need to use the computer's **console** environment.  A console is a text-only window that allows you to type in commands for the computer to follow, as well as the names of programs for the computer to run.  Commands are built into the operating system, and programs are files that the operating system considers to be **executable**.

The console itself is a program that comes with the operating system.  When you are using the console, at all times you will be "in a folder" somewhere on the computer.  That means when you type a command or run a program, it will be run in the context of that folder.  You can change the folder you "are in" at any time using the `cd` (change directory) command, but we won't be using it.  By default, when you try to run a program from the console, Windows first looks in the console's **working directory** and then in the folders of the **path environment variable** of the console.

We will need to use a program called **Android Debug Bridge**, named `adb.exe`.  This executable file will not be in our console's default directory, so to make it easy to access, we will add `adb.exe`'s folder to the path environment variable.

# Add adb.exe's folder to the path
* Click the Windows icon ("start" icon) and type `environment variables`.
* Click the menu item that says "Edit the system environment variables (control panel)"
* Click **Environment Variables...** at the bottom right.
* In the _upper_ **User variables for <your username>** box (_not_ the lower System variables window which also contains the same variable), click on the variable named **Path**
* Click **Edit...**
* Click **New...**
* Add this folder (use copy and paste for accuracy): `%USERPROFILE%\AppData\Local\Android\Sdk\platform-tools\`
* Click **OK**
* Click **OK** again
* Click **OK** again
* Click the Windows icon ("start" icon) and type the word `cmd`.
* Click the menu item that says "Command prompt"
* Type `adb` and press enter (the window must be opened after editing the path environment variable.)
* You should see a bunch of text print out that looks something like the image below.  If not, speak with a mentor.
<img width="987" height="241" alt="image" src="https://github.com/user-attachments/assets/24a4e899-af6a-4fc7-a26f-0fe9c0604e64" />