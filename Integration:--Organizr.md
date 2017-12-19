Last edit: 19 DEC 17 by @seanvree

**The following guide will explain how to integrate Monitorr into the homepage of Organizr**

Example here:
![](https://i.imgur.com/wpO2zzu.png)
The Organizr REPO can be found here:  https://github.com/causefx/Organizr

**Notes**:

a.  You will need to be able to access your Monitorr page publically via yourdomain.com/monitorr/index.php. If you cannot / or are unwilling to do this. Stop here, this will NOT work for you. 

b.  If you have authentication enabled on Organizr AND monitorr (ie, you have Organizr auth in place, AND you have Monitorr behind a webserver that requires AUTH), depending on your webserver, you MIGHT be prompted to authenticate twice.

<br>

**1**.  Ensure your Monitorr installation is working properly first.

**2**.  Ensure you Organizr installation is working as well.

**3**.  Add Custom HTML to Organizr Homepage: Organizr settings -> Homepage settings -> HTML

**4**.  Add the following Custom HTML:

```
<br>
<div style="overflow:hidden; height:320px">    
	<embed style="height:calc(100% + 80px)" width='100%' src='https://yourdomain.com/monitorr/index.php' />
</div>
<br>
```

Screenshot:

![](https://i.imgur.com/l7enBXe.png)



**5**.  Adjust the "height" measurement to the proper height you want the frame to be displayed within Organizr.  
NOTE:  This will not "zoom" the contents of your monitor page.  This setting will only display that many PX from your Monitorr page top to bottom, ie, "crop". 

Let us know if you have any problems!