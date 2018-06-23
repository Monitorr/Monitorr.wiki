last edited 23 JUN 18 by @seanvree


***


- ## Update ALERT 1 _(23 JUN 2018)_:

**BUG Discovered:** 

**BLUF**:  Please back-up your custom.css file located at:  _[Monitorr install path]/assets/data/css/custom.css_

**Issue**:  Monitorr version 1.7 will soon be released in the late June 2018 timeframe.  Due to a code bug, when updating to this version from ANY previous version, the update process will overwrite your custom.css file.  

**Resolution**:  Please copy the file _[Monitorr install path]/assets/data/css/custom.css_ BEFORE updating to version 1.7.x.  After the update is complete, simply restore that file to the same location overwriting the custom.css file that was updated.  This bug has been resolved in version 1.7 and this process will no longer be needed in future updates. 

We sincerely apologize for this mistake.  

Cheers - @Seanvree

***



- ## Update ALERT 2 _(09 APR 2018)_:

**Configuration change:** 

Starting with version 1.5.2 we added the feature to enable hot-links on the main Monitorr page for both "Standard" and "Ping only" check types:

<img src="https://i.imgur.com/sZzL95G.png" width="50%">


**If you are updating from any version prior to version 1.5.2, you will need to make a small change in your Monitorr settings.** After updating proceed to the Monitorr Settings page "Services Configuration", you will notice that the new "Link Enabled" drop-down menu will be enabled for all your services.  However, there will be no input field for your link to the right.  Simply change the "Link Enabled" option to "No", then immediately to "Yes" again.  If you previously had a link associated with that services it will appear in the input field. **Do this with ALL your services FIRST before clicking "submit".** IF you do NOT want a link associated with that service, change the option to NO.  

<img src="https://i.imgur.com/zySxVbe.gif" width="50%">

