- [Introduction](#introduction)
- [Download and Configure GAM](#download-and-configure-gam)
  - [Windows Users](#windows-users)
  - [Mac and Linux Users](#mac-and-linux-users)
- [Generating your own client\_secrets.json file](#generating-your-own-client\_secretsjson-file)
- [Running GAM for the First Time](#running-gam-for-the-first-time)
  - [Windows Users](#windows-users-2)
  - [Mac and Linux Users](#mac-and-linux-users-2)
- [More simple GAM commands](#more-simple-gam-commands)

# Introduction

GAM is a command line tool that allows administrators to manage many aspects of their Google Apps Account. This page provides simple instructions for downloading, installing and starting to use GAM.

GAM requires Google Apps Business, Education, Partner or Government Edition.  Google Apps Free Edition has limited API support and not all GAM commands work.

# Download and Configure GAM
## Windows Users
Head to the [Releases page](https://git.io/gamreleases) and download the latest Windows MSI version of GAM. The filename should look like `gam-3.8-windows-x64.msi` (where 3.8 is the latest GAM version). Run the MSI installer. By default, GAM will install to `C:\GAM` but you can change this to wherever you prefer. GAM will also be added to your path so you can run GAM even if you're not in the GAM folder. To confirm GAM is installed, open up a command prompt and type:

```
gam version
```

GAM will run and display information about it's version and your OS.

## Mac and Linux Users
Open a shell prompt (Mac OS terminal app) and run:

```
bash <(curl -s -S -L https://raw.githubusercontent.com/jay0lee/GAM/master/src/gam-install.sh)
```

make sure you type the command exactly as above (best to use copy and paste). The script will download the latest release of GAM and install it to your `$HOME/bin/gam` directory. Now close and restart your shell prompt. To confirm GAM is installed and working try running:

```
gam version
```

GAM should run and display information about it's version and your OS.

# Extract GAM
## Windows Users
Use the archive extraction tool of your choice to extract the files from the GAM .zip you downloaded. Windows XP and higher have a built in tool that works just fine. When specifying where to extract GAM, I suggest extracting directly to C:\ so that the files will reside in C:\GAM. Once completed, you should have a folder with gam.exe and a few text files in it.

## Mac and Linux Users
Use the archive extraction tool of your choice to extract the files from the GAM .zip you downloaded. I suggest first creating a sub-folder in your home directory (something like ~/gam/) and then extracting the GAM archive there.

# Generating your own client\_secrets.json file
Google enforces quotas on the number of API operations a program can run. The client\_secrets.json file is used to register your GAM program with Google and provide you with your own API quota. Instructions for generating and downloading client\_secrets.json are [on this page](CreatingClientSecretsFile). Please note that despite the name, client\_secrets.json does not provide authorized access to Google Apps, it only identifies your GAM install to Google for quota management. It is perfectly safe to use one client\_secrets.json file with multiple Google Apps domains.

# Running GAM for the First Time
Open a command prompt, shell or terminal on your computer. On Windows, you can do this by going to Start -> Programs -> Accessories -> Command Prompt. Now run:

```
gam info user
```

You'll be asked to specify which "scopes" you'd like the OAuth token to support. For now, select the last option to continue, all scopes will be selected. Next GAM will open up a web page in order for you to grant access to retrieve data and make changes to your Google Apps account. Make sure you are logged in to a Google G Suite Administrator account before granting access. Once you've granted access, switch back to the command prompt window, GAM should already be working to display information about your user account.

Congrats, you're up and running with GAM.

# More simple GAM commands

Try the following GAM commands to get a feel for how the program works. I suggest creating a test user account for experimenting, or if you don't have a test account, use your account, we'll call our test user crashtestdummy in the examples below.

If you haven't already, we can just create our crashtestdummy account with GAM:
```html

gam create user crashtestdummy firstname Crash lastname "Test Dummy" password "BuckleUp"
```

We can give crashtestdummy an alias so that emails to idontwearseatbelts go to him:
```html

gam create alias idontwearseatbelts user crashtestdummy
```

We can create a group for crash test dummy's friends:
```html

gam create group test-dummies-united name "Test Dummies United" description "Support Group Against Plastic Abuse"
```

Crash test dummy likes Gmail but sometimes he prefers to use IMAP with his favorite email client, Thunderbird, let's enable IMAP for him:
```html

gam user crashtestdummy imap on
```

these are just a few examples, more are available under the topics to the right. Have fun!