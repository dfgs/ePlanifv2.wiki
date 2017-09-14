# Installation guide
This chapter will explain how to install server side components and client side components
# Server side components
## Prerequisites
ePlanif server requires the following softwares to run properly
* Microsoft Windows (tested with Windows 10, Windows 2012 server, but should work with any version or Windows) 
* .net Framework 4.5.2 or above
* Microsoft SQL server 2014 or above (Express edition is supported)
* Optionaly: SQL Reporting services (necessary to run reports)
## Installation
>Note: This document doesn't explain how to install prerequisites. You may refer to the respective product's documentations

Go to the package installation folder and run ***ePlanifServerSetup.msi***

![](Images/install1.png)

Wait for the installer to start, then click on the ***Next*** button

![](Images/install2.png)

Select installation folder, then click on the ***Next*** button

![](Images/install3.png)

When you are ready to proceed, click on the ***Next*** button

![](Images/install4.png)

Please wait during installation

![](Images/install5.png)

Then please enter service credentials

![](Images/install6.png)

> Note: You can run ePlanif service as local system account by entering NT AUTHORITY\SYSTEM in login (no password)

Installation is now complete, click on the ***Close*** button to finish

![](Images/install7.png)

## Verification step

You can check that ePlanif service is correctly installer. Open windows services, and ensure that ***ePlanif server*** is listed
* Startup mode should be ***Automatic***
* Service credentials should be the same defined during installation process

> You cannot run service yet, additional steps are necessary

![](Images/install8.png)

## Database installation

ePlanif provides a tool in order to automatically create an upgrade database.
From the server, run ***Configuration tool*** from the desktop icon, or from installation folder

![](Images/install9.png)

> Note: You must run this program with an account allowed to connect to SQL server, and with create database privilege

Tool should not detect any database yet. Click on ***Create database*** in order to create a new one

![](Images/install10.png)

Tool must create database schema. Click on ***Create schema*** in order to create it

![](Images/install11.png)

Tool now detect that current database is not up to date. Click on ***Upgrade database*** button

![](Images/install12.png)

When database is updated to the latest version, enter service login and click on ***Create SQL login*** button. This will create an account into SQL server for ePlanif service

![](Images/install13.png)

> Note: This step is not mandatory if you want to configure SQL server by yourself.  
> ePlanif service must belong to the following roles in order to work properly
> * db_datareader
> * db_datawriter
> * db_procexecutor

If operation is successful, a message box will pop up.

![](Images/install14.png)

Then you can enter a valid windows user name and click on ***Create account*** button. This will define this windows user as ePlanif administrator.

![](Images/install15.png)

> Note: This step is necessary only during first installation. It is not needed when you upgrade an existing database

# Client side components
## Prerequisites
ePlanif client requires the following softwares to run properly
* Microsoft Windows (tested with Windows 7, 10, Windows 2012 server, but should work with any version or Windows) 
* .net Framework 4.5.2 or above
* Microsoft SQL CLR types
* Microsoft report viewer runtime
## Installation
Go to the package installation folder and run ***ePlanifSetup.msi***

![](Images/installclient1.png)

Wait for the installer to start, then click on the ***Next*** button

![](Images/installclient2.png)

Select installation folder, then click on the ***Next*** button

![](Images/installclient3.png)

Click on the ***Next*** button to start installation

![](Images/installclient4.png)

Please wait during installation process

![](Images/installclient5.png)

Click on the ***Close*** button to finish installation

![](Images/installclient6.png)