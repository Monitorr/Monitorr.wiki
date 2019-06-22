
Last updated: 20 APR 18 by @seanvree


## Prerequisites:

1) A webserver (NGINX/Apache/IIS) with PHP installed. If you do NOT have a webserver configued with PHP running please see the [Webserver Configuration Wiki](https://github.com/Monitorr/Monitorr/wiki/04-Guide:--Webserver-Configuration) for instructions.
2) [PHP](https://secure.php.net/downloads.php) (7.0+ recommended)
3) [PHP PDO](http://php.net/manual/en/book.pdo.php)
4) [PHP cURL](https://secure.php.net/manual/en/book.curl.php)
5) [PHP ZipArchive](http://www.php.net/manual/en/zip.installation.php)
6) [SQLite](https://www.sqlite.org/index.html)

- To check if your webserver has all required PHP prerequisites, clone/download the repo to your webserver and browse to "_[monitorr repo]/assets/php/phpinfo.php_". If all prerequisites are enabled, you will see a page similar to what is pictured below.  If a required extension is NOT enabled/installed, the badge will appear RED:

<img src="https://i.imgur.com/4uhvw0W.png" width="75%">



**Recommended**: [GIT](https://git-scm.com/download/win) (**NOTE**: _**If running Monitorr on a Windows host, it is highly recommended to install GIT**_ )

- Although not required for a majority of Monitorr features, installing GIT allows for proper propagation of system stats (GIT allows windows users to run UNIX type commands from a native Windows shell).  

- You can download GIT for Windows at the following location:
https://git-scm.com/download/win

- When installing, on the ~third step ensure to select the bottom option. It appears like this: 

![picture1](https://user-images.githubusercontent.com/8906637/35505893-5e74ce7e-049c-11e8-9dc7-017bd30ca632.png)

- All other default values are up to your discretion. However, you MAY have to reboot after installing GIT.

- To test if you installed GIT properly open a Windows CMD prompt and type 
```
cut -d. -f1 /proc/uptime 
```
If this CMD is not recognized, REBOOT!  Output should return a number value like so (which is the number of minutes since last boot):

```
Microsoft Windows [Version 10.0.17074.1002]
(c) 2017 Microsoft Corporation. All rights reserved.

C:\Users\user>cut -d. -f1 /proc/uptime
102988

```

<br>

## Configuration:

### **1. Clone/download repository to your webserver** 
(Suggested Sub DIR, ie - root\www\apps\monitorr)

_NOTE: Make sure the user account that runs your webserver and the PHP process has R/W access to the monitorr folder (eg. for Linux it's usually www-data:www-data) - this is for updates to work properly._


### **2. Establish Data Directory and User Database:**

a.  Browse to <localhost\domain>/monitorr/index.php. You will see a warning stating "Data directory NOT detected. Proceed to Monitorr Settings and establish it." 


<img src="https://i.imgur.com/27FlV3U.png" width="50%">


b.  Click on "Monitorr Settings" which will direct you to the NEW Monitorr settings page. This page can also be accessed via the root installation <localhost\domain>/monitorr/settings.php


<img src="https://i.imgur.com/KCPMppU.png" width="50%">


c.  Click on "Monitorr Registration" which will direct you to the registration page. This page can also be accessed at <localhost\domain>/monitorr/assets/config/_installation/_register.php


<img src="https://i.imgur.com/CvCV5Nj.png" width="50%">


d.  The registration process will perform the following actions: 

- **Establish a data directory** which will contain three json files with your custom settings, and a user database file which provides authentication for changing settings via the UI.

- **Create a data directory definition file** in the Monitorr installation directory which defines where your data directory is established on the webserver (<monitorrinstallpath>\assets\data\datadir.json). 

- **Copy the three default json settings files** from the local Monitorr repository to the established data directory. 

- **Create a sqlite user database file** in the established data directory. 

- **Create a user**.

_NOTE: The above actions must complete successfully and in succession in order for Monitorr to function properly._


e.  Establish the data directory by inserting an ABSOLUTE path on the server and click "create". 

_NOTES:_

_- Docker: Due to Docker containers having insufficient R/W privileges to the host filesystem, the data directory is automatically established when the image is built in the “/app/userdata/” directory. Therefore when you first browse to the settings page, you will see the same warning in the browser as pictured above, however, when you proceed to the registration page, you will only be prompted to establish a user database which will be created in the data directory.  There are no other differences in the configuration process._ 

_- The directory that is chosen must NOT already exist._

_- **Path value must include a trailing slash.**_

_- For security purposes, this directory should NOT be within the webserver's filesystem hierarchy. However, if a path is chosen outside the webserver's filesystem, the PHP process must have read/write privileges to whatever location is chosen to create the data directory._

_- Value must be an absolute path on the server's filesystem with the exception of Docker - use a relative path with trailing slash._

_Examples:_

_Good: c:\datadir\ , /var/datadir/_

_Bad: wwwroot\datadir, ../datadir_


f.  If the data directory is established successfully, the browser output will be like so:


<img src="https://i.imgur.com/4uIhSd7.png" width="50%">


### **3.  Create a user:**  

a.  After the data directory is successfully established, create a user.

b.  The credentials for any user created is stored and hashed in the datadirectory\users.db

c.  Once the user is successfully created, you will get a notification like so:

<img src="https://i.imgur.com/wpI9uoK.png" width="50%">

d.  You can then proceed to the settings page and log in.

_NOTE1: Usernames and Passwords are case sensitive._

_NOTE2: It is NOT possible to change a user's credentials after creation. If credentials need to be changed or reset, rename the file in your data directory users.db to 'users.old'. Once that file is renamed, browse to this page again to recreate desired credentials._


### **4. Configure Monitorr with preferred values.**

Please see the WIKI page https://github.com/Monitorr/Monitorr/wiki/03-Monitorr-Settings for an explanation of Monitorr settings. 



### HELP!

- If you have issues, please see the T-shooting wiki: https://github.com/Monitorr/Monitorr/wiki/06-Troubleshooting

- **If you need help, please join us on DISCORD here**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)
