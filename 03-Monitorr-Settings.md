Last updated: 21 MAR 18 by @seanvree


## Monitorr Settings:


- The Monitorr settings page can be accessed by clicking on the "Monitorr Settings" link in the footer of the main UI, or by browsing directly to "/monitorr install path/settings.php"
- Monitorr settings are divided into three main categories in addition to an "Info" page.
- All Monitorr settings are stored in three .json files located in the user data directory which is established during the registration process. 
- The data directory is defined by the file in the local Monitorr installation directory at "/assets/config/datadir.json"
- In order to access the main settings page OR the settings pages directly, authentication is enforced.  



## 1. Info:

(no json file)

<localhost\domain>/monitorr/assets/php/monitorr-info.php

<img src="https://i.imgur.com/8efXHL2.png" width="50%">

- The info page shows information about the local server environment, tools, resources, and the update utility. 
- Note that this is the only location within in the Monitorr UI to update Monitorr. 

## 2. User Preferences:

(user_preferences-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-user_preferences.php

<img src="https://i.imgur.com/0uy8VZI.png" width="50%">


- **Site Title**: Text that will be displayed in the header of the UI.

- **Site URL:**  URL where Monitorr is hosted (If you expose your Monitorr page to the WAN, ensure this value is accessible via WAN. i.e. yourdomain.com/monitorr (Do not use "localhost")

- **Update Branch**:  Branch to use when updating Monitorr //  "master" or "develop"

- **Timezone**: Timezone to use for the UI Clock

- **Time Standard**:  12 or 24 hour format.  // True (12hr), False (24hr)

- **Language**:  Not in use (beta)



## 3. Monitorr Settings:

(site_settings-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-site_settings.php

<img src="https://i.imgur.com/iAdyE5J.png" width="50%">



- **Service & system refresh interval:**: Service & system info refresh interval in milliseconds

_NOTE1_: The more services that are enabled, the higher this value should be. General rule is 3 seconds per service, ie 10 services = 30000ms (30 seconds).

_NOTE2_: The auto refresh disable toggle switch pauses service checking and system info updating. However, the toggle switch does NOT pause time refresh for the analog or digital clocks.


- **Time refresh interval**: UI clock display refresh interval in milliseconds. 

_NOTE1_: The clock display is the server's time as defined in the "User Preferences" section. This time is NOT browser time. 

- **Ping Host:**  URL or IP to ping for RT latency check. It is suggested to use whatever IP you are using for your WAN DNS. 

- **Ping host port:** Ping host port to use for latency check. (If using 8.8.8.8, value should be '53')

**Color values for system info tile:**

- **CPU OK color value:** CPU% less than this will be green

- **CPU warning color value:** CPU% less than this will be yellow

- **RAM OK color value:** RAM% below this is green

- **RAM warning color value:** RAM% below this will be yellow

- **HD OK color value:** HD free % less than this will be green.

- **HD warning color value:** HD free % less than this will be yellow.

_Example:  If CPU OK value is "75" and warning is "90" the CPU badge will show RED when above 90% utilization, YELLOW when 76%-89%, and GREEN when below 75%._

## 4. Services Configuration: 

(services_settings-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-services_settings.php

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



## HELP!

- If you have issues, please see the T-shooting wiki: https://github.com/Monitorr/Monitorr/wiki/05-Troubleshooting

- **If you need help, please join us here on DISCORD**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)
