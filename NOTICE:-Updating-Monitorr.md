last edited 09 APR 18 by @seanvree

## Update ALERT 1 (09 APR 2018):

**Configuration change:** 

Starting with version 1.5.2 we added the feature to enable hot-links on the main Monitorr page for both "Standard" and "Ping only" check types:

<img src="https://i.imgur.com/sZzL95G.png" width="50%">


**If you are updating from any version prior to version 1.5.2, you will need to make a small change in your Monitorr settings.** After updating proceed to the Montiorr Settings page "Services Configuration", you will notice that the new "Link Enabled" drop-down menu will be enabled for all your services.  However, there will be no input field for your link to the right.  Simply change the "Link Enabled" option to "No", then immediately to "Yes" again.  If you previously had a link associated with that services it will appear in the input field. **Do this with ALL your services FIRST before clicking "submit".** IF you do NOT want a link associated with that service, change the option to NO.  

<img src="https://i.imgur.com/zySxVbe.gif" width="50%">


## Update ALERT 2 (04 APR 2018):

**Monitorr 1.0 was released on 04 APR 2018.  If you are updating from any version prior to 1.0, updating via the UI by clicking on “check for update” in the footer MAY FAIL.**  

**Issue**:  Beginning with version 1.0 several core functions have changed with respect to how Monitorr stores and manages the user’s personalized settings.  Prior to 1.0 settings were stored in the config.php file. We have migrated to individual .json files and a secure db file which supplies the authentication method to access the new settings UI.  Given this, **it is NOT possible to “migrate” or convert your current settings to the new Monitorr 1.0**.  

**Resolution**:  If you are upgrading to 1.0 from ANY previous version, it is highly recommended to remove your local repository, and re-clone from GitHub or Dockerhub to ensure you have a fully functional local repository moving beyond v1.0. 

Please understand until v1.0 this software has been in beta, and we expected this to occur. Furthermore, we thank you for helping us develop this software.   

**If you need help, please join us here on DISCORD**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)