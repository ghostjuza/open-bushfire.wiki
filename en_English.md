# macOS prevents Bushfire from opening
`2022-10-04`

The process only has to bedone once, then the app always starts normally.  

### Finder message

<img width="334" alt="Bildschirmfoto 2022-07-17 um 15 37 04" src="https://user-images.githubusercontent.com/1547159/193921024-1fbfe008-b836-4b3f-a8fa-34be4c686fd9.png">  
  
* Click `Show in Finder`.  
* Then `Right Mouse` click on the app.  

### App context menu

<img width="344" alt="Bildschirmfoto 2022-07-17 um 15 37 20" src="https://user-images.githubusercontent.com/1547159/193921266-b2fa3e81-38ce-48d4-8d29-ae108b61c593.png">  

* Then click `Open` here.  
* Click `Open` on the next dialog box.  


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

![](https://image.jimcdn.com/app/cms/image/transf/none/path/s39f9c06364fe6749/image/i5c4bbcb0570b43b2/version/1579949443/deaktiviere-die-safari-icloud-synchronisierung-systemeinstellungen-icloud.png)

Disable iCloud sync:

* `Systemeinstellungen` > `iCloud`
* ab macOS 12 (Monterey):  
  `Systemeinstellungen` > `Apple-ID` > `iCloud`  
* deaktiviere `Safari`