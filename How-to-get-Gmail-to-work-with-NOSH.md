# Introduction
In order for your NOSH ChartingSystem installation to send appointment reminder and notification emails to your patients, you will first need to set up a dedicated Gmail account with Google.  You can create one [here](https://accounts.google.com/SignUp?hl=en).  Once your Gmail account is created, you will then need to get a "Client ID" and "Client Secret" tied to your NOSH ChartingSystem.  This is done through Google's Oauth2 (OpenID Connect) authentication mechanism.  If you are a NOSH in the Cloud user since this is already installed for you, go to [this step.](https://github.com/shihjay2/nosh-cs/wiki/How-to-get-Gmail-to-work-with-NOSH#offline-access)

# Access the Google Developers Console
The Google Developers Console is available from [https://console.developers.google.com](https://console.developers.google.com).  You need to log in as your Gmail account here.
![](http://noshchartingsystem.com/Google1.png)

# Create a Project
Click on "Create a project...":

![](http://noshchartingsystem.com/Google2e.png)

Name it anything you like (example is NOSH).  Select "Yes" and click on "I agree...", then "Create":
![](http://noshchartingsystem.com/Google3.png)

# Set Credentials
After your NOSH project is created, you'll be presented with the screen below.  On the left hand menu, click on "APIs & auth" and then "Credentials":
![](http://noshchartingsystem.com/Google4.png)

Click on "Add credentials" and select "OAuth 2.0 client ID":
![](http://noshchartingsystem.com/Google5e.png)

Click on "Configure consent screen":
![](http://noshchartingsystem.com/Google6.png)

Fill in the fields (Email address will be pre-populated to your Gmail account) such as
* Product Name: `NOSH ChartingSystem`
* Product Logo: `https://cloud.noshchartingsystem.com/SAAS-Logo-120.jpg`
* and press "Save":
* ![](http://noshchartingsystem.com/Google7e.png)

Fill in the fields as shown below.  Select "Web Application" and name the profile as "NOSH" or anything you like.  Under "Authorized redirect URIs", enter your domain name (ie mynosh.org) where `<Your Domain Name>.com` is in the image below.  Keep the rest of the URL the same.  For instance: `https://mynosh.org/nosh/googleoauth`.  Click "Create":
![](http://noshchartingsystem.com/Google8.png)

You'll be presented with a screen that shows the Client ID and Client Secret.  Close the dialog box and you'll be presented with a list of profiles.  Click on the Download icon on the right hand side.  You will then save this .json file on your computer.  Remember where you saved it because you'll need to upload it next!
![](http://noshchartingsystem.com/Google9e.png)

# Enable the Gmail API
In the Google Developer Console, click on Dashboard on the left hand side and then click on Enable API and then Gmail API.
 
# Upload to NOSH
If this is your first installation of NOSH, go to you NOSH installation (ie `https://mynosh.org/nosh`) and it will automatically take you to the NOSH ChartingSystem GMail Integration Setup Page. Click on the "upload it here" link and select the .json file you just saved and you're done.  You'll be taken to the remainder of the installation file.  Make sure that when you enter the Gmail username in the installation page that it matches the the Gmail account that you have created the client ID and secret.

If you are updating your Google client ID an secret, go to `https://mynosh.org/nosh/google_start` to update your file.

# Offline access
Login as the Administrator user and you will be prompted to login to Google to allow offline access (this will allow NOSH to send emails such as appointment reminders in the background).  You only need to do this once and you're set!