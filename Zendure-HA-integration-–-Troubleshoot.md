## TroubleShot Sammlung:

### Sollten eure Geräte/Batterien nur teilweise auftauchen und/oder ggf. nur teilweise Entitäten Werte anzeigen
  1. Bei "Eintellungen" -> "Geräte und Dienste" -> "Zendure Integration" -> Drei punkte "neu laden" drücken<br>
   <img width="429" height="354" alt="{947E89C9-4346-4FC7-A73A-CE1A23F6A983}" src="https://github.com/user-attachments/assets/65bdd161-1cb0-4b80-b3d6-7338a467f181" /><br>
  2. anschließend HA neustarten und dann sollte es korrekt angezeigt werden

### Smartmode aus dem ZendureManager funktioniert nicht.
  - Integration mit mind. Version 1.1.3 installiert?
  - Fusegroup und/oder P1 Power Sensor korrekt angegeben?
  - HEMS deaktiviert in ZendureApp?

### Bei mir gibt es kein ZenSDK, wann kommt das Update?
  - ZenSDK ist die neue Kommunikationsart um die lokale Kommunikation via MQTT herzustellen
  - SF800 Pro & 2400AC können ZenSDK und vermutlich alle zukünfitgen Zendure Geräte
  - HUB1200, HUB2000, AIO2400, HYPER2000 und SF800 benötigen eine Bluetooth Verbindung für die Umstellung auf lokales MQTT und sind nicht ZenSDK kompatibel

### Bei mir funktioniert, trotz des Tutorials nicht alles richig und ich komme nicht weiter
  - dann ist es hilfreich ein Debug Log zu erstellen und in Github ein Issue zu eröffnen
  1. Jeder hat mit der Nutzung von HACS ein Profil bei Github, damit könnt ihr euch einloggen
  2. "New Issue" erstellen mit: https://github.com/Zendure/Zendure-HA/issues/new/choose
  3. Problem dort möglichst genau aber dennoch kurz beschreiben und Debug Log mit anhängen

### Wie erstelle ich ein DebugLog ?
  1. Bei "Eintellungen" -> "Geräte und Dienste" -> "Zendure Integration" -> Drei punkte oben rechts in der Statusleiste "Debug-Protokoll aktivieren" drücken<br><img width="800" height="150" alt="{96EFB17B-F198-41F6-9B43-906463360849}" src="https://github.com/user-attachments/assets/9214ec4d-b8ab-45df-8825-589046577711" /><br>
  2. anschließend sollte diese zeile auftauchen:<br>
<img width="750" height="150" alt="{F49AFBF5-1F22-4619-9BDE-6C1B1CD50791}" src="https://github.com/user-attachments/assets/9c18fa35-1324-4afa-a1d7-e5694250be3d" /><br>
  3. sobald Ihr wieder es deaktiviert, wird das Debug-Logfile lokal auf euer Gerät gespeichert

