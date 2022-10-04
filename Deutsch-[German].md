# [2022-10-04] macOS Systemintegritätsschutz

Apple hat neue Sicherheitsrichtlinien für Apps seit dem Betriebssystem [macOS Mojave](https://www.apple.com/de/macos/mojave/) eingeführt, die dazu führen, dass diese nicht mehr auf Daten im Library Ordner des Benutzers zugreifen dürfen.
 
Um auf diese Daten dennoch zugreifen zu können, muss die App explizit für den Zugriff autorisiert werden. Wie das funktioniert, zeigt dir folgendes Video.

Wer jedoch den [Systemintegritätsschutz](https://support.apple.com/de-de/HT204899) bereits deaktiviert hat, benötigt die im Video gezeigte Einstellung nicht!

Klick auf das Video um es anzusehen:  
[![Watch the video](https://img.youtube.com/vi/fuvpc645mXU/hqdefault.jpg)](https://youtu.be/fuvpc645mXU)

Status Systemintegritätsschutz feststellen:  

* öffne `Terminal.app`  
* tippe `csrutil status`  

Als Status sollte `enabled` oder `disabled` angezeigt werden. Wenn der Status `unknown` ist, sollte der Status eindeutig festgelegt werden wie folgt:

* starte deinen Mac im `Recovery-Modus`
* öffne `Terminal`
* tippe `csrutil enable` oder `csrutil disable` 
* Mac neu starten

Wird der Systemintegritätsschutz aktiviert (`enable`) muss Bushfire zur App-Liste für den Festplattenvollzugriff hinzugefügt werden.

* `Systemeinstellungen` > `Sicherheit & Datenschutz` > `Datenschutz` > `Festplattenvollzugriff`
* `Bushfire.app` hinzufügen

Wenn du den Systemintegritätsschutz deaktivierst (`disable`), benötigst du keinen Festplattenvollzugriff!

# [2022-10-04] Safari mit Deiner iCloud verbunden ?

Wenn der Safari Browser mit Deiner iCloud verbunden ist, können keine Safari Daten von Bushfire gelöscht werden.
 
Du musst die iCloud-Synchronisierung deaktivieren!

![](https://image.jimcdn.com/app/cms/image/transf/none/path/s39f9c06364fe6749/image/i5c4bbcb0570b43b2/version/1579949443/deaktiviere-die-safari-icloud-synchronisierung-systemeinstellungen-icloud.png)

iCloud Synchronisierung deaktivieren:
* `Systemeinstellungen` > `iCloud`
* deaktiviere `Safari`
