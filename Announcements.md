# Announcements

## 5-May-17
### Entreprise Highlighter
A new script has appeared in the repo this week, the Entreprise Highlighter. As the name suggests it aims at highlighting cases created for Entreprise customers by making them blink (yep, just like when you were [surfing the net in the 90s](https://www.youtube.com/watch?v=s1_yx_Eg9v4) using Netscape 3 under Windows 95).

> Note: It requires the view to have the "Entreprise customer" column in order to be able to detect and blink the lines (as of today this is the case for "CS: Solutions Support Engineers EMEA").


## 26-Apr-17
### New tool: the Browser 🔥!
No need to install anything anymore to benefit from the script, just unzip a file and use ServiceCloud, with all the scripts pre-installed and pre-configured.

Check [ServiceCloud Browser :fire:](https://github.com/tuxfre/esko-SC-scripts/wiki/ServiceCloud-Browser) for more details.

(_note: the browser currently supports Windows 64bits only_)

## 20-Apr-17
### Spring Cleaning
As some of you have noticed ([see issue 21](https://github.com/tuxfre/esko-SC-scripts/issues/21)), there were some wiki pages that were broken. This has now been fixed.

I used the opportunity to clean the home page and make Better Chatter Tabs and Better Files Widget "official". They now have their own wiki pages and entries on the home page. Don't hesitate to install and test them.


## 29-Mar-17
I'm aware that it's been a while since anything was posted here... probably means the scripts aren't that bad and don't need much upgrades or bug fixes 😂.
But brace yourselves, because, today, there will be a lot of reading to compensate for the previous silence.

### New feature for "Local Links" userscript: OS detection
From today on the local links userscript is more intelligent (less stupid) and knows which OS your browser is running on. That means it'll only show you the relevant link (Mac or Windows). If for some reason the script is unable to determine your OS, you'll be presented with both links (Mac and Windows).

Your browser should automatically update the userscript to this latest version (**v12**) withing 24-48h.


_(see https://github.com/tuxfre/esko-SC-scripts/commit/93722b17a8e8377bcb92deb543df47e336bcba06 for technical details of this change)_

### New scripts floating around
There have been tests of various magnitude for two new userscripts:
* ServiceCloud Better Chatter Tabs.user.js
* ServiceCloud Better Files Widget.user.js

Both are still in pre-release phase within the Solutions Team (_thanks girls and guys!_) and suffer a great lack of documentation (as in "_no documentation whatsoever_").
Feel free to try them out, but expect some issues and changes as they aren't released yet.


#### And what do they do?

#### ServiceCloud Better Chatter Tabs.user.js
Simple, it turns this:

![before](https://cloud.githubusercontent.com/assets/600530/24445136/3378c384-1469-11e7-8e3a-d4898235400b.png)

into that

![after](https://cloud.githubusercontent.com/assets/600530/24445135/335c1c3e-1469-11e7-83de-3939c3235785.png)


No options, no complex use... just a cleaner Chatter toolbar.


#### ServiceCloud Better Files Widget.user.js
This one actually comes from user requests (thanks EVCR & JF). It offers:
* a bigger file list, displaying all files by default (instead of only the 4 more recent files)
* direct links to the files (no more nagging info page before you can view your screenshots)
* a "Delete" function in the file's context drop-down menu
* a direct file preview (for most images and PDFs) when you hover the file name within ServiceCloud's interface (no browsing, no Finder/Windows Explorer, no tabs) 
##### Known limitations: if you have a weird screen resolution/configuration it may be that the placement of the preview overlaps the link causing what JF called the "disco" effect (preview blinking). There is currently an [issue](https://github.com/tuxfre/esko-SC-scripts/issues/20) open for that, but unfortunately no solution...


## 22-dec-16
### 1. Christmas present for the Key Users
The scripts were made compatible with the Accept Sandbox URL, it means that now we can test and anticipate changes better.

All the changes pushed in this week's update (see below) have already been tested successfully on the sandbox!



### 2. New ServiceCloud edit form layout **_FIXED_**!
The script has been adapted and quickly tested.

Please update your scripts from the repository.

For example, using TamperMonkey (our recommended plug-in) you can force the update by using the "Check for userscript updates" menu item.

![screen shot 2016-12-22 at 10 03 13](https://cloud.githubusercontent.com/assets/600530/21420496/605e62be-c82e-11e6-8b7c-bc24a24c2873.png)


Check commit [6bb79d2](https://github.com/tuxfre/esko-SC-scripts/commit/6bb79d2091b61aac213cee375753e0e6726ca5ed) for details or go to [issue 16](https://github.com/tuxfre/esko-SC-scripts/issues/16)
 

***
#Older posts


## 21-dec-16
### New ServiceCloud edit form layout
As some of you have noted (thanks TD) a new layout of the edit form has broken the declutter script. When one selects an item in the Status dropdown the items shown or hidden don't bear any contextual relation to the status.

BEVI is aware of the issue and working on a fix (see [issue 16](https://github.com/tuxfre/esko-SC-scripts/issues/16)).

Due to limited time it may not be release before early 2017.


## 13-nov-16
### Safari upgrades
If you have recently upgraded Safari on your Mac, please remember to check if there's no update for TamperMonkey. 
It could, under some circumstances, cause the userscripts not to work.

We do not provide support in installing or upgrading Safari and/or Tampermonkey, please check [this page](https://support.apple.com/en-us/HT203051) for more infos Safari and extension management.

## 19-apr-16
### Another external library issue
If you tried to install or update some userscripts today you may have faced a "404" error. That was because one of the external libraries used in the script was moved.

The scripts were adapted to reflect this change. 

_Thanks to Tom (TD) for spotting this one!_

## 12-apr-16
### Telescope updated
After 4 beta versions, the telescope userscript received an important update today. Now, when you click on a customer code, you will see a popup menu with shortcuts to more informations about this customer:

![popup](https://cloud.githubusercontent.com/assets/600530/14459367/c5dd4004-00b7-11e6-9cfa-f49380b64ce9.png)

You can also configure (using the gear icon ![gear](https://cloud.githubusercontent.com/assets/600530/14376563/931162ae-fd6a-11e5-9846-54ecfea1b443.png)) which view of the licensing system you want to see by default when clicking the third link (License overview, Activated licenses, Certificate licenses (dongles) or Forced deactivations).
As with previous versions, you can still chose which TBP server to use in the preferences.
And as always, please remember to refresh (CTR+R/CMD+R) all the currently opened ServiceCloud pages when you modify a setting.

## 07-apr-16
### Local links updated
Following issue #12, the local link scripts was updated. It now features the usual "gear icon" for configuration next to the Windows jobfolder link. This allows user to pick which server (EMEA, NALA, APAC) they want to open when clicking a link.

![Prefs](https://cloud.githubusercontent.com/assets/600530/14348877/8c66baa4-fcbf-11e5-9e83-8e69e43e33ff.png)

The documentation is to be updated shortly, in the meantime, please refer to this post.

***

### Preference library location changed
It appeared today that the site "openuserjs.org" which hosts the library used to offer the preference panes to some scripts isn't properly functioning. As a workaround, all scripts using that library were quickly updated to use an alternate location for this script (directly from the author's github). If you experience issues with the preference panes, or with scripts using preference panes, please deinstall them and reinstall them in order to be sure they are using the new location for this library.

Here are the potentially affected scripts:
* ServiceCloud Telescope Status.user.js
* ServiceCloud Refresh List.user.js
* ServiceCloud Clean View Dropdown.user.js
* ServiceCloud Local Links.user.js

Really sorry for the trouble.


## 26-mar-16
### Beta branch
Today a beta branch was added to the repo. It's meant for very early testing and will be unstable. **It is not recommended using it for "normal" support operations.** Some selected users will be directed to beta scripts for testing purposes. See the dedicated [wiki page](https://github.com/tuxfre/esko-SC-scripts/wiki/%C3%9CBER-BETA) for more details.

## 16-mar-16
### Declutter updated
Following [@andsesko](https://github.com/andsesko)'s very good suggestion in [issue #4](https://github.com/tuxfre/esko-SC-scripts/issues/4), the script was rewritten from scratch.

This version now uses the value of the "Status" field to determine what should be visible/hidden. 
This means that for example, when you pick "Sent to License", you'll see only the sections "Case Information" and "License Information", all the rest will be hidden.

It also comes with an exciting and innovative new feature. When a section is folded, its fold/unfold link will display [+] whereas when it's unfolded the link will display [-]. :wink: 

> The script comes with defaults for each item in the "Status" dropdown. Some of these presets were determined in an arbitrary fashion, if they don't suit your needs please open an issue so we can discuss it.



## 15-mar-16
### Highlighter updated
An update to the date detection algorithm was made. The highlighter should now support all the dates formats in use in the organisation.
Some formats are still not recognized, and may never be. Currently we advise against using:
* English (Australia)
* English (India)
* Spanish (Mexico)

as these ServiceCloud locales can't be distinguished from the English (US) locale.
## 14-mar-16
### Telescope Status updated
Following [issue #5](https://github.com/tuxfre/esko-SC-scripts/issues/5), the Telescope script was updated to version 5 (iso 3, due to a last minute bug and a small change).
This new version adds an extra preference to define which server to look at:
![extra pref](https://cloud.githubusercontent.com/assets/600530/13748777/8dff1ac4-e9fe-11e5-80fc-09c47fa7292b.png)

Depending on browser/extension settings, and on caching the script may take up to 24h to update on your machine.

>**Once updated, by default the system uses the european server.
>If you want to change the server you have to go to the preferences of the userscript, select your server in the dropdown list, click save, then click close and finally force a refresh of the page (CTRL+R or CMD+R).**

Please report any issues with this new preference in [issue #5](https://github.com/tuxfre/esko-SC-scripts/issues/5).