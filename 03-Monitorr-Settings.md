Last updated: 13 MAR 18 by @seanvree


## Monitorr Settings:


- Monitorr settings are divided into three main categories in addition to an "Info" page.
- All Monitorr settings are stored in three .json files located in the user data directory which is established during the registration process. 
- The data directory is defined by the file in the local Monitorr installation directory at "/assets/config/datadir.json"
- In order to access the main settings page OR the settings pages directly, authentication is enforced.  

**1. Info**

(no json file)

<localhost\domain>/monitorr/assets/php/monitorr-info.php

**2. User Preferences**

(user_preferences-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-user_preferences.php


**3. Monitorr Settings:**

(site_settings-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-site_settings.php


**4. Services Configuration:** 

(services_settings-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-services_settings.php



### 1. Info:
<img src="https://i.imgur.com/8efXHL2.png" width="50%">

- The info page shows information about the local server environment, tools, resources, and the update utility. 
- Note that this is the only location within in the Monitorr UI to update Monitorr. 

### 2. User Preferences:

<img src="https://i.imgur.com/0uy8VZI.png" width="50%">



- **title**: Text that will be displayed in the header of the UI.
```
'title' => 'Monitorr'
```


- **siteurl:**  URL where Monitorr is hosted (If you expose your Monitorr page to the WAN, ensure this value is accessible via WAN. i.e. yourdomain.com/monitorr (Do not use "localhost")
```
    'siteurl' => 'http://localhost/'
```


- **updateBranch**:  update branch you wish to use // "master" or "develop"
```
    'updateBranch' => 'master'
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


### 3. Monitorr Settings:

<img src="https://i.imgur.com/iAdyE5J.png" width="50%">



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




### 4. Services Configuration: 

<img src="https://i.imgur.com/xT1acvD.png" width="50%">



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
