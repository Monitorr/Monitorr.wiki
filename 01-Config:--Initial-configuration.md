
Last updated: 13 MAR 18 by @seanvree


## Prerequisites:
1) [PHP](https://secure.php.net/downloads.php) (7.1+ recommended)
2) [PHP PDO](http://php.net/manual/en/book.pdo.php)
3) [PHP cURL](https://secure.php.net/manual/en/book.curl.php)
4) [SQLite](https://www.sqlite.org/index.html)
5) [GIT](https://git-scm.com/download/win) (Recommended for Windows hosts (see below))

**NOTE**: **If running Monitorr on a Windows host, it is highly recommended to install GIT** (_Updated 01 FEB 2018_)

- Although not required for a majority of Monitorr features, installing GIT allows for proper propagation of system stats (GIT allows windows users to run UNIX type commands from a native Windows shell).  

- You can download GIT for Windows at the following location:
https://git-scm.com/download/win

- When installing, on the ~third step ensure to select the bottom option. It appears like this: 

![picture1](https://user-images.githubusercontent.com/8906637/35505893-5e74ce7e-049c-11e8-9dc7-017bd30ca632.png)

- All other default values are up to your discretion. However, you MAY have to reboot after installing GIT.

- To test if you installed GIT properly open a Windows CMD prompt and type " cut -d. -f1 /proc/uptime "  If this CMD is not recognized, REBOOT!  Output should return a number value like so (which is the number of minutes since last boot):

```
Microsoft Windows [Version 10.0.17074.1002]
(c) 2017 Microsoft Corporation. All rights reserved.

C:\Users\user>cut -d. -f1 /proc/uptime
102988

```

<br>

## Configuration:

**Cloning/configuring Monitorr:**

1) Clone/download repository to your webserver (Suggested Sub DIR, ie - root\www\monitorr)

2) Make sure the user account that runs your webserver has RW access to the monitorr folder (eg. for Linux it's usually www-data:www-data) - this is for updates to work properly.

3) Browse to <localhost\domain>/monitorr/index.php (config.php will be auto populated in /assets/config.php)

4) Edit `assets/config.php with preferred values. The following is a list of editable values and their defaults:

- **updateBranch**:  update branch you wish to use // "master" or "develop"
```
    'updateBranch' => 'master'
```

- **rfsysinfo**: Service & system info refresh interval in milliseconds

_rfsysinfo NOTE1_: The more services enabled in config.php file, the higher this value should be. General rule is 3s per service, ie 10 services = 30000ms (30 seconds).

_rfsysinfo NOTE2_: The auto refresh disable toggle switch does NOT pause time refresh for the analog or digital clocks
```
   'rfsysinfo' => '10000'
```

- **rftime**: time refresh:
```        
    'rftime' => '5000' (currently NOT implemented)
```

- **title**: Text that will be displayed in the header of the UI.
```
'title' => 'Monitorr'
```

- **siteurl:**  URL where Monitorr is hosted (If you expose your Monitorr page to the WAN, ensure this value is accessible via WAN. i.e. yourdomain.com/monitorr (Do not use "localhost")
```
    'siteurl' => 'http://localhost/'
```

- **pinghost:**  URL or IP to ping for RT checks - It is suggested to use whatever IP you are using for your WAN DNS. 
```
    'pinghost' => '8.8.8.8'
```

- **pingport**: port to ping (defaults to 53)
```
    'pingport' => '53'
```

- **cpuok**: CPU% less than this will be green
```
   'cpuok' => '50'
```

- **cpuwarn**: CPU% less than this will be yellow
```
    'cpuwarn' => '90'
```

- **ramok**: RAM% below this is green
```
    'ramok' => '50'
```

- **ramwarn**: RAM% below this will be yellow
```
    'ramwarn' => '90'
```

- **timestandard**:  True for Standard Time (24/12 hour format)
```
  'timestandard' => 'False'
```

- **timezone**: Timezone to use for the clock on the Monitorr UI.

a. Timezone note1: if on Linux, the timezone script will automatically select your timezone

b. Timezone note2: For Windows, set the timezone. I.E. ($timezone = 'America/Los_Angeles',) 

c.  Timezone list: https://php.net/manual/en/timezones.php
```
    'timezone' => 'UTC'
```

- **Services**: List of services you want to Monitorr

a.  supports ftp, http, https, domain, ip, port, sub-path

**b.  URLs MUST contain a PORT after HOST (_UPDATED_)**.  
```
<protocol>://<domain>:<port>/<baseURL(if required)>
```
c.  URLs CAN include any protocol (FTP, HTTP, HTTPs) and/or sub-path i.e. https://mydomain.com:443/application

d.  If you have a public URL that is being served via reverse proxy, ie, yourdomain.com/PLEX  you would ADD your webserver's port, ie yourcomain.com:80/plex .  If you are monitorring an application which you do not host and do not know the port, you can use this website to check:
https://www.shodan.io/host/8.8.8.8

e. 

```
$myServices = array(

    "PLEX" => array(
        "link" => "http://localhost:32400",
        "image" => "plex.png"
        ),

    "Google" => array(
        "link" => "https://google.com:443",
        "image" => "google.gif"
        ),
   );
```

- If you have issues, please see the T-shooting wiki: https://github.com/Monitorr/Monitorr/wiki/05-Troubleshooting

- **If you need help, please join us here on DISCORD**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)
