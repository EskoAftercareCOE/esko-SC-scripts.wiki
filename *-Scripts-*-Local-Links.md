# Local Links 

| **description** | changes jobfolder links to direct system links (file:// or smb://) |
| ---: | :--- |
| **install/source** | [:floppy_disk:](https://github.com/tuxfre/esko-SC-scripts/raw/master/ServiceCloud%20Local%20Links.user.js "Install the script") • [:page_with_curl:](https://github.com/tuxfre/esko-SC-scripts/blob/master/ServiceCloud%20Local%20Links "See the source") |
| **config** | Use the gear icon (![gear](https://cloud.githubusercontent.com/assets/600530/14376563/931162ae-fd6a-11e5-9846-54ecfea1b443.png)) on the right of ServiceCloud's top toolbar to choose which server you use (EMEA, NALA, APAC) |
| **status** | **Working** |
| **tested with** | Firefox + GM / Safari + TM :+1: / Chrome + TM |
| :bangbang: **known limitations** :bangbang:| Requires a few workarounds with Firefox and Chrome ([see below](https://github.com/tuxfre/esko-SC-scripts/wiki/*-Scripts-*-Local-Links#notes-regarding-firefox)) |
| **todo**|  Test |
| **note 1**|  If you adjust the settings, please use the reload function from your browser (CMD+R or CTRL+R) in order for the new settings to be taken into account. |

## Notes regarding Firefox
By default, Firefox doesn't allow opening local links from the browser, this is a choice made by the developers from the Mozilla Foundation for security reasons.

We can circumvent these security measures, but it requires some intervention from the user:

1. Save the the linked text file "[user.js](https://raw.githubusercontent.com/tuxfre/esko-SC-scripts/master/.resources/user.js)" on your local hard drive (beware of double extensions, make sure it is exactly named "user.js")
2. Close Firefox
3. Move the file "user.js" to your [Firefox profile folder](http://kb.mozillazine.org/Profile_folder_-_Firefox#Navigating_to_the_profile_folder).
4. Install the userscript as usual, by clicking on the floppy disk [:floppy_disk:](https://github.com/tuxfre/esko-SC-scripts/raw/master/ServiceCloud%20Local%20Links.user.js "Install the script").
5. The first time you will click on a local link (starting either with smb:// or file://) Firefox will ask you which application you wish to use:![Launch application dialog (Windows)](https://cloud.githubusercontent.com/assets/600530/13671362/d592676a-e6cf-11e5-9cc3-886585437bc5.png)
  * under Windows you should browse to the binary of the Windows Explorer (c:\Windows\explorer.exe)
  * under Mac OS you should choose the Finder (/System/Library/CoreServices/Finder.app) 

## Notes Regarding Google Chrome
By default, Chrome doesn't allow opening local links from the browser, like with Firefox, this is a choice made by the developers for security reasons.

In some cases, we can bypass some of these limitations using an extension called "[LocalLinks](https://chrome.google.com/webstore/detail/locallinks/fkkidcgelfcjmebocoaicnelkbnpgpmm)". But unlike with Firefox, this solution doesn't allow to open the folder within the system file browser (Windows Explorer or Mac OS Finder).