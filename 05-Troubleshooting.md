Last updated: 27 JAN 2018 by @seanvree


## Troubleshooting:


1.  **Limitations**:

a.  Monitorr uses CURL to receive HTTP status codes from services in order to determine UP/DOWN status and a fallback method similar to a PING function (fsockopen).  CURL is a bit more advanced than a simple ping.  CURL actually checks to see if the webapp/site is serving a valid webpage whereas PING simply checks to see if there is ANY response on that port. Note that there are some services/web apps that DO NOT respond to CURL.  Please read below. 

b.  Mobile display:  We are working on a bootstrap method to properly display the UI on mobile devices.  Stay tuned.

c.  Webserver Authentication.  Monitorr uses CURL to check if services are accessible via anonymous requests. Depending on your webserver's configuration relating to return codes for auth...this will affect how CURL reports back to the Monitorr UI for the status. We are adding an option for authentication soon.


2.  **Common fixes:**

a.  Ensure you have the latest version. The version number installed is at the bottom of the UI in the footer area, or in the file at /assets/js/version/version.txt

b.  If you recently updated versions, clear your browser cache. 

c.  Check to ensure you have a config.php file in the /assets directory. 

e.  Ensure you can access the exact same link you provided in your config file from the server which Monitorr is being served from. 

f.  ensure ALL monitorr applications are in the following format:  
```
<protocol>://<domain>:<port>/<baseURL(if required)>
```
Example:  https://google.com:443 

g.  If you see the error below in the UI, this means that an improperly formatted URL exists in the config.php file.  

![error](https://i.imgur.com/21BRqOA.png)


3.  **PHP issues**: 

If you cannot access the monitorr UI at all, check to see if your webserver is running PHP correctly.  To do this, browse to yourdomain.com/monitorr/assets/php/phphpinfo.php  .  If this page fails to load, it is likely there are underlying PHP issues, which will prevent Monitorr from loading.


4.  **Customizations**:

a.  If you have edited the base code in any way and then update via GitHub or DockerHub, you MAY need to backup that custom file and replace with the udpated file from the remote repo, then apply your changes to the updated file.

b.  You can add any custom images you want to the /assets/img DIR then reference that file in your config file. 
```
        "link" => "http://localhost/monitorr",
        "image" => "monitorr.png"
        ),
```

5.  **False up/down status and/or slow loading times**

a. Webserver Authentication - disable authentication for the problematic application to test if it responds to CURL requests, or if it is your webserver rejecting due to authentication. 

b. Add a public site to your config.php file such as https://google.com:443 to see if curl is working properly

c.  Base URLs: Depending on the service/app, you may need to add a base path to the URL after PORT (Example: (PlexPY): 127.0.0.1:32500 will report as DOWN, 127.0.0.1:32500/PLEXPY will report as UP). 

d.  Remove ALL services except for google, then add your services back to your config.php file individually to isolate the problematic service. 

e.  Apps that are known to NOT work with Monitor (PHP-CURL):

- DD-WRT
- NZBGet
- Mattermost

**Manual Testing (Updated 27 JAN 18):**

To test a single service without using the Monitorr UI, edit the file in /assets/php/manualcheck.php and add the EXACT same URL you used in the config.php file and insert it in the manualcheck.php file where indicated near line 30:
```
    // INSERT URL TO CHECK BELOW: //

     $url = 'https://google.com:443';

     // INSERT URL TO CHECK ABOVE: //
```
After you have edited the manualcheck.php file, browse to that file in your browser, eg:  http://yourdomain/monitorr/assets/php/manualcheck.php.  The browser output will provide further details why a particular service may be failing.  

If the above method does not work, you can conduct further testing via CLI.  This is accomplished by running the following command in a terminal ON THE SERVER that is hosting Monitorr. You will want to use the same exact address used in your Monitorr/assets/config.php file.  You MAY need to add CURL to your environment variable PATH in order to execute the CURL command.  Or you can download the CURL binary from here (Windows):  https://curl.haxx.se/dlwiz/?type=bin&os=Win64&flav=-&ver=*&cpu=x86_64 and execute the curl.exe using the examples below:

```
curl -I -L http://192.168.1.1
```

You'll see the response below that this particular device (in this case DDWRT) rejects the curl request.  So even tho the user can access that exact address from a browser,   Monitorr would report this service as DOWN.  

Response:  

```

C:\WINDOWS\system32>curl -I -L http://192.168.1.1
curl: (52) Empty reply from server

```

These are examples of successful CURL responses:
(The below example is to PLEX, even tho the response is "unauth" the website IS responding, therefore Monitorr would report it as UP.)
```

C:\WINDOWS\system32>curl -I -L localhost:32400
HTTP/1.1 401 Unauthorized
Content-Length: 193
Content-Type: text/html
X-Plex-Protocol: 1.0
Cache-Control: no-cache
Date: Thu, 04 Jan 2018 18:55:04 GMT


````
And below are normal successful responses:

```
C:\WINDOWS\system32>curl -I -L localhost:80
HTTP/1.1 301 Moved Permanently
Content-Length: 144
Content-Type: text/html; charset=UTF-8
Location: http://localhost/home
Server: Microsoft-IIS/10.0
 Access-Control-Allow-Origin: Access-Control-Allow-Origin: http://www.yourdomain.com
Date: Thu, 04 Jan 2018 18:55:15 GMT

HTTP/1.1 301 Moved Permanently
Content-Length: 145
Content-Type: text/html; charset=UTF-8
Location: http://localhost/home/
Server: Microsoft-IIS/10.0
 Access-Control-Allow-Origin: Access-Control-Allow-Origin: http://www.yourdomain.com
Date: Thu, 04 Jan 2018 18:55:15 GMT

HTTP/1.1 200 OK
Content-Length: 8118
Content-Type: text/html
Last-Modified: Wed, 27 Dec 2017 02:26:49 GMT
Accept-Ranges: bytes
ETag: "aea44b26ba7ed31:0"
Server: Microsoft-IIS/10.0
 Access-Control-Allow-Origin: Access-Control-Allow-Origin: http://www.yourdomain.com
Date: Thu, 04 Jan 2018 18:55:15 GMT
````






**If you need help, please -Join us here on DISCORD**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)

  