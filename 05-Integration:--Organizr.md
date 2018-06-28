Last edit: 14 MAY 18 by @seanvree

## Integration: Organizr (and iFrame usage):

### **The following guide will explain how to integrate Monitorr into the homepage of Organizr:**

Example here:
![](https://i.imgur.com/FqZ5LeN.png)

The Organizr REPO can be found here:  https://github.com/causefx/Organizr

**NOTES**:

a.  Your Monitorr UI MUST be publically accessible via WAN (_yourdomain.com/monitorr/index.min.php_). If you cannot / or are unwilling to do this. Stop here, this will NOT work for you. 

b.  If you have authentication enabled on Organizr AND Monitorr (ie, you have Organizr auth in place, AND you have Monitorr behind a webserver that requires AUTH), depending on your webserver, you MIGHT be prompted to authenticate twice.

c. As of v.0.11.0 we have added a "minimum" version of the index.php file.  This file is in the root repo as **index.min.php**. Using this page as the Organizr "frame" instead of the main index.php requires no extra configuration.  This will enable you to display your Monitorr UI within Organizr without the header title and footer information as depicted above. Either one will work as they both use the SAME settings, however, when embedding Monitorr as an iframe you might find the index.min.php version more responsive. 

<br>

**DIRECTIONS**:

**1**.  Ensure your Monitorr installation is working properly first.

**2**.  Ensure you Organizr installation is working as well.

**3**.  Add Custom HTML to Organizr Homepage: Organizr settings -> Homepage settings -> HTML

**4**.  Add the following Custom HTML: ( **UPDATED - 15 FEB 2018 / version 0.14.0 and later** )

```
<div style="overflow:hidden;  height:255px">    
        <embed style="height:100%" width='100%' src='https://yourdomain.com/monitorr/index.min.php'/>
</div>
<br>

```

**5**.  Adjust the "height" measurement to the proper height you want the frame to be displayed within Organizr. The measurement "height:255px" will display the only the top row of the Monitorr UI as you see in the above screenshot, increase that value to display more than only the top row. 

Screenshot:

![](https://i.imgur.com/ndNoNYY.png)

 
- If you do NOT want the clock, and system resource information shown within Organizr, use the following custom HTML in the Organizr settings:

```
<div style="overflow:hidden; height:255px; margin-bottom:-75px;">    
	<embed style="height:100%; margin-top:-75px" width='100%' src='https://yourdomain.com/monitorr/index.min.php'/>
</div>
<br>
```

- The above HTML would render the Organizr homepage like so:

![](https://i.imgur.com/CNncYHG.png)



_NOTE1:  This will not "zoom" the contents of the Monitorr UI.  These values will only display that many PX from your Monitorr page top to bottom, ie, "crop"._

_NOTE2:  If you want to apply custom CSS styling to the Monitorr UI, please see the WIKI section "Monitorr Settings":_ https://github.com/Monitorr/Monitorr/wiki/03-Monitorr-Settings#2-user-preferences



***

- **If you need help, please join us on DISCORD**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)