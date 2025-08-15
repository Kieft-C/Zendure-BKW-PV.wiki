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