Last updated: 22 June 18 by @seanvree


## Monitorr Settings:


- The Monitorr settings page can be accessed by clicking on the "Monitorr Settings" link in the footer of the main UI, or by browsing directly to "_[monitorr install path]/settings.php_"
- Monitorr settings are divided into three main categories in addition to an "Info" page.
- All Monitorr settings are stored in three .json files located in the user data directory which is established during the registration process. 
- The data directory is defined by the file in the local Monitorr installation directory at "_/assets/data/datadir.json_"
- In order to access the main settings page OR the settings pages directly, authentication is enforced.
- NOTE:  The Monitorr settings page is NOT designed for mobile. Depending on your device it may or may not work.  See issue:  https://github.com/Monitorr/Monitorr/issues/175



## 1. Info:

(no .json file)

<localhost\domain>/monitorr/assets/php/monitorr-info.php

<img src="https://i.imgur.com/8efXHL2.png" width="50%">

- The info page shows information about the local server environment, tools, resources, and the update utility. 
- Note that this is the only location within in the Monitorr UI to update Monitorr. 

## 2. User Preferences:

(user_preferences-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-user_preferences.php

<img src="https://i.imgur.com/kroUeZB.png" width="50%">


- **Site Title**: Text that will be displayed in the header of the UI (15 characters maximum).

- **Site URL:**  URL where Monitorr is hosted (If you expose your Monitorr page to the WAN, ensure this value is accessible via WAN. i.e. yourdomain.com/monitorr (Do not use "localhost")

- **Update Branch**:  Branch to use when updating Monitorr //  "master" or "develop".
 
_NOTE: After changing this value, you must go to the Info settings page and click 'check for update'._

- **Timezone**: Timezone to use for the UI Clock (This is designed to display the server's time, NOT the browser's time)

- **Time Standard**:  12 or 24 hour format.  // True (12hr), False (24hr)

- **Language**:  Not in use (beta)

- **Custom CSS**:  Apply user-defined custom style to Monitorr. (_NEW - added 11 May 2018 | v1.5.9_)

 1.  The custom CSS editor allows the user to add/override CSS style properties in order to customize the Monitorr UI.
 2.  The custom CSS file is located at: "_[monitorr install path]/assets/data/css/custom.css_".  Do NOT remove this file. 
 If custom CSS is unwanted, simply remove the contents of the file.
 3.  Some examples are as follows:

```
body {
    background-color: green !important;
    color: blue !important;
}

#servicetitle {
    color: blue !important;
}

```
4.  The above custom CSS would render the Monitorr UI like so:


<img src="https://i.imgur.com/TGLfwtP.png" width="50%">


_NOTE1:  Ensure to add "!important" to all CSS properties like the examples above. This ensures the custom CSS properties override all default values._

_NOTE2:  **After applying custom CSS, clearing browser cache and reloading the Monitorr UI may be necessary**._



## 3. Monitorr Settings:

(site_settings-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-site_settings.php

<img src="https://i.imgur.com/iAdyE5J.png" width="50%">



- **Service & system refresh interval:** Service & system info refresh interval in milliseconds. This value defines how frequently Monitorr checks the status of the services you have enabled, as well as the webserver's system resources. 

_NOTE1_: **The more services that are enabled in the "Services Configuration" settings page, the higher this value should be.** A general rule is 3 seconds per service, ie if you have 10 services enabled you should set the "Service & system refresh interval" to "30000" ms (30 seconds).  This is a rough estimate, however, if this value is set too low, it will cause PHP to overload your webserver and crash. 

_NOTE2_: The auto refresh disable toggle switch pauses service checking and system info updating. However, the toggle switch does NOT pause time refresh for the analog or digital clocks.


- **Time refresh interval**: UI clock display refresh interval in milliseconds. 

_NOTE_: The clock display is the server's time as defined in the "User Preferences" section. This time is NOT browser time. 

- **Ping Host:**  URL or IP to ping for RT latency check. It is suggested to use whatever IP you are using for your WAN DNS. 

- **Ping host port:** Ping host port to use for latency check. (If using 8.8.8.8, the value should be '53')

**Color values for system info tile:**

- **CPU OK color value:** CPU% less than this will be green.

- **CPU warning color value:** CPU% less than this will be yellow.

- **RAM OK color value:** RAM% below this is green.

- **RAM warning color value:** RAM% below this will be yellow.

- **HD OK color value:** HD free % less than this will be green.

- **HD warning color value:** HD free % less than this will be yellow.

_Example:  If CPU OK value is "75" and warning is "90" the CPU badge will show RED when above 90% utilization, YELLOW when 76%-89%, and GREEN when below 75%._

## 4. Services Configuration: 

(services_settings-data.json)

<localhost\domain>/monitorr/assets/php/monitorr-services_settings.php

<img src="https://i.imgur.com/xT1acvD.png" width="50%">

- **Service Title:** Title of service that will be displayed in the UI.

_NOTE: For optimal appearance, ‘Service Title’ should be no more than 20 characters in length, and no more than 10 consecutive characters without a space._

- **Enabled:** Enable or disable checking of the service. If disabled, service will NOT be checked or displayed in the UI.

- **Service Image:** Icon/image that will be displayed in the UI. 

_NOTE1:  Click on the "images" button at the top to display all images in the /img/ directory. You can then double-click on the image to copy its path, then paste into the "Service Image" field._

_NOTE2: Users can/should place their custom images in the _/assets/data/usrimg_ directory. If using docker: _/app/images_. This is especially important for Docker users as that directory will NOT be erased when re-building the container._


- **Check Type:** Method to use when checking service.

**-Standard**: cURL as a primary check, fsockopen as a secondary check. Select this when monitorring a service that serves a webpage.

**-Ping Only**: Use fsockopen only when checking service. Select this method when monitorring a service that does NOT serve a webpage. 

_NOTE: **Services which serve a webpage (NGINX, IIS, PLEX, Netdata, etc) should be configured for "Standard" and all others (Db applications, IoT devices, PCs, etc) should be set to "Ping Only".** Please see the wiki "Methodology" for further explanation: https://github.com/Monitorr/Monitorr/wiki/00-Methodology_

- **Link Enabled:** Attaches 'Link URL' to service tile in the UI. If you do NOT want the service to be accessible via the UI, select "NO". This will still show the service status, but will NOT provide a hotlink to the browser.

- **Check URL:** Address of service to check for status.

_NOTE1: URLs CAN include any protocol (FTP, HTTP, HTTPs) and sub-path._

_NOTE2: **URLs MUST contain a PORT after HOST.**_

Format:
```
<protocol>://<domain/IP>:<port>/<baseURL>(if required)
```
Example:
https://mydomain.com:443/application

_NOTE3: It is recommended to use the internal server address as the check URL "localhost" and use the reverse proxy address as the "link URL". If you use your reverse proxy URL as the check URL, in most cases your webserver is actually being monitorred, NOT the actual service._

_NOTE4: If you are monitorring an application which you do not host and do not know the port, you can use this website to determine the port:_
https://www.shodan.io/host/8.8.8.8


- **Service URL** Address of service that will be exposed via link in the UI. 
Can be any format, however, reverse proxy addresses are suggested. "Link Enabled" option to the left must be set to "YES" in order for the "Link URL" field to appear. 

## HELP!

- If you have issues, please see the T-shooting wiki: https://github.com/Monitorr/Monitorr/wiki/06-Troubleshooting

- **If you need help, please join us on DISCORD here**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)
