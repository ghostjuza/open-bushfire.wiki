# macOS prevents Bushfire from opening
`2022-10-04`

The process only has to bedone once, then the app always starts normally.  

### Finder message

* Click `Show in Finder` or `OK`.  

<img width="344" alt="FinderMessage" src="https://user-images.githubusercontent.com/1547159/194080979-47cb14c1-b975-4764-b589-c41331e9a476.png">

### App context menu

* Then `Right Mouse` click on the app.  
* Then click `Open` here.  

<img width="344" alt="AppContextMenu" src="https://user-images.githubusercontent.com/1547159/194081130-9e33f64d-0983-40de-8bb1-8e89e098994f.png">

### Confirm to launch Bushfire

* Click also `Open` on the next dialog box.  

<img width="344" alt="ConfirmOpen" src="https://user-images.githubusercontent.com/1547159/194082197-c6c05253-ee04-4aba-83ec-1199c0567cb5.png">


# macOS System Integrity Protection
`2022-10-04`

Apple has introduced new security policies for apps since operating system `macOS Mojave`, which prevent them from accessing data in the user's library folder.
 
In order to still be able to access this data, the app must be explicitly authorized for access. The following video shows you how this works.

### Video Full Disk Access (Mojave)

[![Watch the video](https://img.youtube.com/vi/4PbOT6VwOu0/hqdefault.jpg)](https://youtu.be/4PbOT6VwOu0)

**However, if you already have [System Integrity Protection](https://support.apple.com/en-us/HT204899) deactivated, you don't need the setting shown in the video!**

### Determine status of System Integrity Protection

* open `Terminal.app`  
* type `csrutil status`  

### Set System Integrity Protection status

The status should show `enabled` or `disabled`. If the status `unknown` is displayed, it should be clearly stated.  

* start your Mac in `Recovery-Modus`
* open `Terminal`
* type `csrutil enable` oder `csrutil disable` 
* Reboot Mac

### Full Disk Access

If System Integrity Protection is or will be `enabled`, Bushfire must be added to the Full Disk Access app list. [see video Full Disk Access](https://github.com/ghostjuza/open-bushfire/wiki/en_English#video-full-disk-access-mojave)

* bis macOS 10.14 (Mojave):  
  `Systemeinstellungen` > `Sicherheit` > `Datenschutz` > `Vollzugriff auf Festplatte`
* ab macOS 10.15 (Catalina):  
  `Systemeinstellungen` > `Sicherheit` > `Datenschutz` > `Festplattenvollzugriff`
* ab macOS 12 (Monterey):  
  `Systemeinstellungen` > `Sicherheit & Datenschutz` > `Datenschutz` > `Festplattenvollzugriff`
* `Bushfire.app` hinzufügen

If you `disable` the System Integrity Protection, you **\_don't need\_** Full Disk Access!


# Safari is connected to your iCloud ?
`2022-10-04`

If the Safari browser is connected to your iCloud, no Safari Data can be deleted from Bushfire.  

You need to deactivate iCloud sync!

![](https://image.jimcdn.com/app/cms/image/transf/none/path/s39f9c06364fe6749/image/i8893480741043edd/version/1579949422/deactivate-syncing-safari-data-to-icloud-system-preferences-icloud.png)

Disable iCloud sync:

* `Systemeinstellungen` > `iCloud`
* ab macOS 12 (Monterey):  
  `Systemeinstellungen` > `Apple-ID` > `iCloud`  
* deaktiviere `Safari`