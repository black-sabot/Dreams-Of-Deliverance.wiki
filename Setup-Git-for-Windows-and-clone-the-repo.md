# Git

Download Git for Windows here: https://git-scm.com/

## Git Installation
Run the installer and select the following options:
* Select **Git LFS** and assorted **Associations** from the components menu
* Select a default editor of your liking (Recommended VS Code, found here: https://code.visualstudio.com/)
* Select **Git from the command line and also from 3rd-party software** for Adjusting your PATH environment page
* Select **Use OpenSSH** from the Choosing the SSH executable page
* Select **Use the OpenSSL** library option on the Choosing HTTPS transport backend page
* Select **Checkout as-is, commit as-is** from the Configuring the line ending conversions page
* Select **Use Windows' default console window** from the Configure the terminal emulator to use with Git Bash page
* Select **Enable file system caching** and **Enable Git Credential Manager** from the Configuring extra options page
* Proceed to **install**

# Environment
Create a folder to store your git projects in one place. This is the recommended workflow, to keep things organized.

Now ensure Git LFS is installed:
* Open a command window in the directory where your project will be.
* Run the command `git lfs install`

You should see an initialized message that indicates success.

# Get the repo onto your machine!
Now you're ready to grab the source. Note at some point, you're going to be asked for your git credentials. That should be straight forward and expected.
* Navigate to the code tab for this project (or any Github project!). 
* Find the **Clone or Download** button and open it.
* Copy the clone url in the window that appears.
* Open a command window to the directory you created for storing git projects
  * Navigate to the folder you created to store your git projects, hold shift and right click inside the folder and select **Open Command window here** (or **Open Powershell window here**
  * Alternatively, type `CMD` in the address bar
  * Alternatively open a command or powershell window and use `cd <directory>`
* Use the following command to make a local clone of the repository;
  * `git clone <url>`
* Once complete, you're ready to work!

# Unty Hub
Unity Hub may not find the new project. If this is the case, select the **ADD** button in Unity Hub and navigate to the folder of the new cloned repo to add it.

That's it! You should now be setup to open the project in all its glory.