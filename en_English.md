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

