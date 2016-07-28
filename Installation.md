NOSH ChartingSystem is now best installed as NOSH-in-a-Box. NOSH-in-a-Box is essentially a virtual machine installation.  In other words, another computer operating system, which is called the guest operating system, is working inside your original computer operating system, which is called the host operating system.  This guest operating system (NOSH-in-a-Box) is a pre-packaged version of the latest Long-Term-Support release of Ubuntu that has only the necessary dependencies that NOSH ChartingSystem needs so that it will work right out-of-the-box without any likelihood of mess ups or failures during the installation.  Furthermore, the host operating system can be either Windows, Mac, or any Linux distribution since it relies on [VirtualBox](https://www.virtualbox.org) and [Vagrant](https://www.vagrantup.com/) to do the virtual machine generation and loading.

### Step 1: Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 
Builds are available for Windows, Mac, and Linux

Make sure you download and install the VM VirtualBox Extension Pack as well.

### Step 2: Download and install [Vagrant](https://www.vagrantup.com/downloads.html)
Builds are available for Windows, Mac, and Linux.

### Step 3: Download and install [Git](https://git-scm.com/downloads)
Builds are available for Windows, Mac, and Linux.

### Extra Step for Windows: Download and install [cmder](http://cmder.net/)
Also download, unzip, and run this [agent.cmd file](https://gist.github.com/Shoozza/8fe8b0c85fa89cd3b1c4/archive/2e6a3b46ad9872a01604819c35e57edbbe9f912b.zip) to turn on ssh-agent.

### Step 4: Create a folder where you're going to install NOSH-in-a-Box.
It doesn't matter what you call it (C:\Users\Me\nosh, /Users/Me/nosh, or /home/Me/nosh).  This folder is also where your NOSH database backups will be placed.  Just remember what it is because you need it for the next step.

### Step 5: Download the latest [.ZIP release of NOSH-in-the-Box](https://github.com/shihjay2/nosh-in-a-box/releases)

### Step 6: Unzip or extract the entire contents of the ZIP into the folder you created in step 3.

### Step 7: Vagrant Up!
Open up a terminal and go to the directory you created.

* On Windows, use cmder as installed above.  

* On OS X, open your Applications folder, then open the Utilities folder. Open the Terminal application.

* On Linux, you probably already know how to get there :)

Then type this:
<code>cd C:\Users\Me\nosh</code> for Windows, 
<code>cd /Users/Me/nosh</code> for Mac, 
<code>cd /home/Me/nosh</code> for Linux

Then type this:
<code>vagrant plugin install vagrant-vbguest</code>

Then type this:
<code>vagrant up</code>

Grab something to nosh on since it will take a bit do build the virtual machine.  You'll return back to your command prompt when it is done.  Now enter the virtual machine by the SSH (Secure Shell) command:
<code>vagrant ssh</code>

### Step 8: First-time installation routine in your brand-new NOSH-in-a-Box.
When you first enter your SSH, you'll be asked a series of questions.

1. Enter your username
This is self explinatory.  Use this username when you are trying to login via SSH externally or to access phpMyAdmin.

2. Enter your MySQL password.  Use this username when you are trying to login via SSH externally or to access phpMyAdmin.

3. Enter your domain name.  Use the domain name (yourdomain.com) that you have registered on NameCheap.  Leave this blank to register your SSL certificate at a later time.

4. Enter new UNIX password.  Use this password when you are trying to login via SSH externally.  Can be the same as your MySQL password.

5. Full Name[].  Enter your full name.  Leave the others afterwards blank.

6. Is the information correct?  Type Y.

Grab something else to nosh on since it will take a bit do build install all dependencies and NOSH ChartingSystem itself.

It's then going to ask you for an email address to register to [Let's Encrypt](https://letsencrypt.org/) so that you can have a free SSL certificate (so you can access https://yourdomain.com/nosh)!

### Step 9: Go to your NOSH ChartingSystem website to complete the last part of the installation
Go to  https://yourdomain.com/nosh

If you're inside your local-area-network (LAN), you may have errors getting into NOSH ChartingSystem by using the domain name because your router is configured not to allow external addresses to reach internal address.  To circumvent this, go back to the terminal where the last installation routine took place (you'll see a command prompt) and type in the URL with a numerical IP address in the end of the installation script such as.

https://192.168.0.152/nosh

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


