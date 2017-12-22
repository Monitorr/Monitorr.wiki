Last edit: 22 DEC 17 by @jonfinley

**The following guide will explain how to integrate Monitorr into the homepage of Organizr**

Example here:
![](https://i.imgur.com/7vAZJbS.png)
The Organizr REPO can be found here:  https://github.com/causefx/Organizr

**Notes**:

a.  You will need to be able to access your Monitorr page publically via yourdomain.com/monitorr/index.php. If you cannot / or are unwilling to do this. Stop here, this will NOT work for you. 

b.  If you have authentication enabled on Organizr AND monitorr (ie, you have Organizr auth in place, AND you have Monitorr behind a webserver that requires AUTH), depending on your webserver, you MIGHT be prompted to authenticate twice.

c. As of v.0.11.0 we have added a "minimum" version of the index.php file.  This file is in the root repo as **index.min.php**. Using this file instead of the main index.php requires no extra configuration.  This will enable you to display your Monitorr UI without the header title and footer information as depicted above. Either one will work, but when using it as an iframe, you might find it more helpful. 

<br>

**DIRECTIONS**:

**1**.  Ensure your Monitorr installation is working properly first.

**2**.  Ensure you Organizr installation is working as well.

**3**.  Add Custom HTML to Organizr Homepage: Organizr settings -> Homepage settings -> HTML

**4**.  Add the following Custom HTML:

```

<div style="overflow:hidden; height:300px">    
	<embed style="height:calc(100% + 80px)" width='100%' src='https://yourdomain.com/monitorr/index.min.php' />
</div>

```

Screenshot:

![](https://i.imgur.com/8OCdZTE.png)



**5**.  Adjust the "height" measurement to the proper height you want the frame to be displayed within Organizr. 
 
NOTE:  This will not "zoom" the contents of your monitor page.  This setting will only display that many PX from your Monitorr page top to bottom, ie, "crop". 

Let us know if you have any problems!