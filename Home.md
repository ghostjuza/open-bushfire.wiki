# Deutsch

## macOS Systemintegritätsschutz

Apple hat neue Sicherheitsrichtlinien für Apps seit dem Betriebssystem [macOS Mojave](https://www.apple.com/de/macos/mojave/) eingeführt, die dazu führen, dass diese nicht mehr auf Daten im Library Ordner des Benutzers zugreifen dürfen.
 
Um auf diese Daten dennoch zugreifen zu können, muss die App explizit für den Zugriff autorisiert werden. Wie das funktioniert, zeigt dir folgendes Video.

Wer jedoch den [Systemintegritätsschutz](https://support.apple.com/de-de/HT204899) bereits deaktiviert hat, benötigt die im Video gezeigte Einstellung nicht!

Klick auf das Video um das Video anzuschauen:  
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



