Last edited by @seanvree on 14 MAR 18

## Registration methodology:
- The data directory stores your Monitorr settings, and user database which provides authentication for changing settings via the UI.  
 contain three json files with your custom settings, and a user database file. 
-  Create a data directory definition file in the Monitorr installation directory which defines where your data directory is established on the webserver. 
- Copy the three default json settings files from the local Monitorr repository to the established data directory. 
- Create a sqlite user database file in the established data directory. 
-  Create a user. 
- The above actions must complete successfully and in succession in order for Monitorr to function properly. 


## Data directory requirements:

+ The directory that is chosen must NOT already exist. 
+ Path value must include a trailing slash. 
+ For security purposes, this directory should NOT be within the webserver's filesystem hierarchy. However, if a path is chosen outside the webserver's filesystem, the PHP process must have read/write privileges to whatever location is chosen to create the data directory. 
+ Value must be an absolute path on the server's filesystem with the exception of Docker - use a relative path with trailing slash. 
Good: c:\datadir\, /var/datadir/ 
Bad: wwwroot\datadir, ../datadir


## Data directory / user db troubleshooting:

- In case of corruption, these files can be regenerated using the Monitorr settings page which is located in the local monitorr repo at /settings.php
- If the settings page is not accessible, you can also attempt to browse to /<monitorr repo location>/assets/config/_installation/_register.php
- If the credentials to the settings page need to be changed or reset do the following:
1.  Rename the file in your data directory tousers.db to 'users.old' and the 
2.  Rename the file in the local monitorr at <monitorr repo location>/assets/config/datadir.json. 
3.  Once both of those files are renamed, browse to the Monitorr settings page again to establish a new data directory and user database.  
NOTE: this process will NOT overwrite your current settings, however will create an additional data directory with the default values.  If you want to establish a new user database but keep your old settings, simply create a new data directory, establish user credentials, then copy the 3 .json files from the OLD data directory to the new data directory.  Once this is completed, you can remove the old data directory.
