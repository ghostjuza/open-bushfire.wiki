# macOS verhindert Öffnen von Bushfire =
`2022-10-04`

Der Vorgang muss nur einmalig erledigt werden, dann startet die App immer ganz normal.  

### Meldung im Finder

* Auf Button `Im Finder zeigen` oder `OK` klicken.  

<img width="344" alt="MeldungImFinder" src="https://user-images.githubusercontent.com/1547159/193921024-1fbfe008-b836-4b3f-a8fa-34be4c686fd9.png">  
  
### App-Kontextmenü

* Dann mit der `Rechten Maustaste` auf die App klicken.  
* Hier dann auf `Öffnen` klicken.  

<img width="344" alt="AppContextMenu" src="https://user-images.githubusercontent.com/1547159/193921266-b2fa3e81-38ce-48d4-8d29-ae108b61c593.png">  

### Bestätigen, um Bushfire zu starten

* Beim nächsten Dialogfenster ebenso auf `Öffnen` klicken.  


# Bushfire löscht keine Safari-Daten ?
`2022-10-04`

Apple hat neue Sicherheitsrichtlinien für Apps seit dem Betriebssystem `macOS Mojave` eingeführt, die dazu führen, dass diese nicht mehr auf Daten im Library Ordner des Benutzers zugreifen dürfen.
 
Um auf diese Daten dennoch zugreifen zu können, muss die App explizit für den Zugriff autorisiert werden. Wie das funktioniert, zeigt dir folgendes Video.

### Video Festplattenvollzugriff (Mojave)
[![Watch the video](https://img.youtube.com/vi/fuvpc645mXU/hqdefault.jpg)](https://youtu.be/fuvpc645mXU)

**Wer jedoch den [Systemintegritätsschutz](https://support.apple.com/de-de/HT204899) bereits `deaktiviert` hat, benötigt die im Video gezeigte Einstellung nicht!**

### Status Systemintegritätsschutz feststellen

* öffne `Terminal.app`  
* tippe `csrutil status`  

### Status Systemintegritätsschutz festlegen

Als Status sollte `enabled` oder `disabled` angezeigt werden. Wenn der Status `unknown` angezeigt wird, sollte dieser eindeutig festgelegt werden.  

* starte deinen Mac im `Recovery-Modus`
* öffne `Terminal`
* tippe `csrutil enable` oder `csrutil disable` 
* Mac neu starten

### Festplattenvollzugriff

Ist oder wird der Systemintegritätsschutz aktiviert (`enable`) muss Bushfire zur App-Liste für den Festplattenvollzugriff hinzugefügt werden. [siehe Video Festplattenvollzugriff](https://github.com/ghostjuza/open-bushfire/wiki/de_Deutsch#video-festplattenvollzugriff-mojave)

* bis macOS 10.14 (Mojave):  
  `Systemeinstellungen` > `Sicherheit` > `Datenschutz` > `Vollzugriff auf Festplatte`
* ab macOS 10.15 (Catalina):  
  `Systemeinstellungen` > `Sicherheit` > `Datenschutz` > `Festplattenvollzugriff`
* ab macOS 12 (Monterey):  
  `Systemeinstellungen` > `Sicherheit & Datenschutz` > `Datenschutz` > `Festplattenvollzugriff`
* `Bushfire.app` hinzufügen

Wenn du den Systemintegritätsschutz deaktivierst (`disable`), benötigst du **\_keinen\_** Festplattenvollzugriff!


# Safari mit Deiner iCloud verbunden ?
`2022-10-04`

Wenn der Safari Browser mit Deiner iCloud verbunden ist, können keine Safari Daten von Bushfire gelöscht werden.
 
Du musst die iCloud-Synchronisierung deaktivieren!

![](https://image.jimcdn.com/app/cms/image/transf/none/path/s39f9c06364fe6749/image/i5c4bbcb0570b43b2/version/1579949443/deaktiviere-die-safari-icloud-synchronisierung-systemeinstellungen-icloud.png)

iCloud Synchronisierung deaktivieren:

* `Systemeinstellungen` > `iCloud`  
* ab macOS 10.15 (Catalina)  
  `Systemeinstellungen` > `Apple-Account` > `iCloud`  
* ab macOS 11 (Big Sur)  
  `Systemeinstellungen` > `Apple-ID` > `iCloud`  
* deaktiviere `Safari`
