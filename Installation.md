NOSH ChartingSystem is now best installed as NOSH-in-a-Box. NOSH-in-a-Box is essentially a virtual machine installation.  In other words, another computer operating system, which is called the guest operating system, is working inside your original computer operating system, which is called the host operating system.  This guest operating system (NOSH-in-a-Box) is a pre-packaged version of the latest Long-Term-Support release of Ubuntu that has only the necessary dependencies that NOSH ChartingSystem needs so that it will work right out-of-the-box without any likelihood of mess ups or failures during the installation.  Furthermore, the host operating system can be either Windows, Mac, or any Linux distribution since it relies on [VirtualBox](https://www.virtualbox.org) and [Vagrant](https://www.vagrantup.com/) to do the virtual machine generation and loading.

### Step 1: Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 
Builds are available for Windows, Mac, and Linux

### Step 2: Download and install [Vagrant](https://www.vagrantup.com/downloads.html)
Builds are available for Windows, Mac, and Linux.

### Step 3: Download and install [Git](https://git-scm.com/downloads)
Builds are available for Windows, Mac, and Linux.

### Extra Step for Windows: Download and install [cmder](http://cmder.net/)
Also download, unzip, and run this [agent.cmd file](https://gist.github.com/Shoozza/8fe8b0c85fa89cd3b1c4/archive/2e6a3b46ad9872a01604819c35e57edbbe9f912b.zip) to turn on ssh-agent.

### Step 4: Create a folder where you're going to install NOSH-in-a-Box.
It doesn't matter what you call it (C:\Users\Me\nosh, /Users/Me/nosh, or /home/Me/nosh).  Just remember what it is because you need it for the next step.

### Step 5: Download the latest [.ZIP release of NOSH-in-the-Box](https://github.com/shihjay2/nosh-in-a-box/releases)

### Step 6: Unzip or extract the entire contents of the ZIP into the folder you created in step 3.

### Step 7: Vagrant Up!
Open up a terminal and go to the directory you created.

* On Windows, use this [resource](http://pcsupport.about.com/od/commandlinereference/f/open-command-prompt.htm) depending on which version you use.  

* On OS X, open your Applications folder, then open the Utilities folder. Open the Terminal application.

* On Linux, you probably already know how to get there :)

Then type this:
<code>cd <directory I created in Step 2></code>

Then type this:
<code>vagrant up</code>

Grab something to nosh on since it will take a bit do build the virtual machine.  You'll return back to your command prompt when it is done.  Now enter the virtual machine by the SSH (Secure Shell) command:
<code>vagrant ssh</code>

### Manual method

**Step 1:** Make sure you have all the [prequisites installed and running on your system](https://github.com/shihjay2/nosh-cs/wiki/Prerequisites).

**Step 2:** [Download the latest file from GitHub](https://github.com/shihjay2/nosh-cs/archive/master.zip).

**Step 3:** Unzip the file to a directory of your choice.

**Step 4:** Go to the “nosh-cs” directory that was just created and type,
<code>sh install.sh</code>

Now, go to [post-installation procedures](https://github.com/shihjay2/nosh-cs/wiki/Post-Installation-Procedures). 

### What happens if the installation process gets messed up and I can't get into https://localhost/nosh?  

**Caution:** This is only for the situation where you are installing NOSH for the first time and you have not entered any patient data yet.  Doing these following commands will permanently erase all of your database and patient files!!!

**Preparation step for Ubuntu users:** If you are installing from the [Ubuntu PPA Method](https://github.com/shihjay2/nosh-cs/wiki/Installation#ubuntu-ppa), type:

<code>sudo apt-get remove nosh-cs</code>

**Step 1:** For both installation methods, going forward, type the following commands to delete the documents directory and it's subdirectories:  If your documents directory that you entered is different than <code>/noshdocuments</code>, then enter the appropriate directory name.

<code>sudo rm -rf /noshdocuments<code>

**Step 2:** Then delete the NOSH database (MYSQLROOTUSER is typcally <code>root</code>; make sure there is not space between <code>-p</code> and the MYSQLPASSWORD.

<code>mysql -u MYSQLROOTUSER -pMYSQLPASSWORD</code>

**Step 3:** In the mysql prompt, type:
<code>DROP DATABASE nosh;</code>

<code>exit</code>

**Step 5:** Install NOSH again with one of the above methods.


