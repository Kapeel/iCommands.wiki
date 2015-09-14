# Welcome to the iCommands wiki!

There are multiple ways to access files and directories on the iPlant Data Store (aka iRODS). Here we will cover three methods, each with their pros and cons.

* Browser-based Access --- User-friendly, but low throughput and 2GB upload limit
* iCommands --- High throughput with maximum user control, but must be comfortable with the Command-Line Interface
* iDrop --- High-throughput desktop client with the ability to schedule periodic transfers, but iDrop is in beta release and may have bugs


Additionally...

Mounting iRods via Atmosphere Instance --- iPlant's Atmosphere cloud service allows you to run analyses on virtual machines (VMs). You can access files on iRods (using any of the three approaches above) when using Atmosphere. This section explains how to mount iRods as a 'normal' volume accessible by your VM.


Regardless of which way you access your data, you need to know where it is located:
The path to a user's home directory is /iplant/home/username/ (replace "username", of course).
The path to shared directories accessible by a user is /iplant/home/shared/.

If you don't have an iPlant account: You can register for your account at https://user.iplantcollaborative.org/register/. After registering, go to https://user.iplantcollaborative.org/dashboard/ to request access to the Atmosphere service by clicking on 'Request Access'.

A couple useful links:

* iPlant Data Store Cheatsheet
* iPlant Data Store Quick Start