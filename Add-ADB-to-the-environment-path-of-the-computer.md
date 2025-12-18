_Note_: These instructions are Windows specific.  You may have to ask a mentor for help getting `adb` into the path of other operating systems.

You are used to using windowed environments, but when programming you will often also need to use the computer's **console** environment.  A console is a text-only window that allows you to type in commands for the computer to follow, as well as the names of programs for the computer to run.  Commands are built into the operating system, and programs are files that the operating system considers to be **executable**.

The console itself is a program that comes with the operating system.  When you are using the console, at all times you will be "in a folder" somewhere on the computer.  That means when you type a command or run a program, it will be run in the context of that folder.  You can change the folder you "are in" at any time using the `cd` (change directory) command, but we won't be using it.  By default, to run a program from the console, the program file must be in the console's current folder.  But, it is possible to run programs that are not in the current folder by adding their folder to the **path environment variable** of the console.

We will need to use a program called **Android Debug Bridge**, named `adb.exe`.  This executable file will not be in our console's default directory, so to make it easy to access, we will add `adb.exe`'s folder to the **path** environment variable.

* Click the windows icon ("start" icon) and type the word `cmd`.
* Click the menu item that says **Command Prompt**
* You should see something that looks like...
  * `Microsoft Windows [Version 10.0.26200.7462]`
  * `(c) Microsoft Corporation. All rights reserved.`
  *
  * `C:\Users\_**some username here**_>`
* Write down the username you see between `Users\` and `>`, you will need it later
* Close the window
* Click the windows icon ("start" icon) and type the word `path`.
* Click the menu item that says "Edit the system environment variables (control panel)"
* Click **Environment Variables...** at the bottom right.
* In the _upper_ **User variables for <your username>** box (_not_ the lower System variables window which also contains the same variable), click on the variable named **Path**
* Click **Edit...**
* Click **New...**
* Add this folder: `C:\Users\` _**the username you wrote down** _`\AppData\Local\Android\Sdk\platform-tools\`
* Click **OK**
* Click **OK** again
* Click **OK** again
* Click the windows icon ("start" icon) and type the word `cmd`.
* Click the menu item that says "Command prompt"
* Type `adb` and press enter
* You should see a bunch of text print out, and the last line should look something like:
  * `Online documentation: https://android.googlesource.com/platform/packages/modules/adb/+/refs/heads/main/docs/user/adb.1.md`
* If you don't see that line, but instead see an error, talk to a mentor about it.