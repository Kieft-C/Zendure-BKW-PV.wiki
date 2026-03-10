## TroubleShot Sammlung:

#### Integration sieht funktional aus, aber Überschuss Laden hängt bei 50W oder startet nicht mehr richtig
Gegenfalls wurden Sensoren / Entitäten deaktiviert die für einen sauberen Betrieb benötigt werden.
Mindestens benötigt werden:
- *gridInputPower (Stromnetz-/Offgrid-Eingangsleistung)
- *outputHomePower (Ausgangsleistung)
- *packInputPower (BatterieAusgangsLeistung)
- *outputPackPower (BatterieEingangsLeistung)
- *socLimit
- *outputLimit
- inputLimit
- *minSoc
- *socSet
- *socStatus
- *pass
- *electricLevel
- *acMode
- *hemsState
- für Geräte mit PV *solarInputPower
- optional *gridOffPower ist nötigt wenn offGrid Steckdose genutzt wird

***

#### Zendure Manager Erläuterung:
"off"
* AC In & AC Out Werte pro Geräte Einstellung werden nutzbar
* ignoriert fuse Gruppen Zuordnung

"manual"
* Der manuelle Power Wert im Zendure Manager wird zur Enntladung genutzt, über die definierte Sicherungsgruppe

"smart"<br>
* Versucht, den zugewiesenen Leistungssensor bei 0 W (Nulleinspeisung) zu halten (mit exakter Entlade- oder Ladeleistung der Geräte in der Sicherungsgruppe)<br>
* Überschuss-Laden ist aktiv, wenn Überschuss erkannt wird, lädt er das Gerät mit diesem

"smart discharging"
* wie „Smart“, jedoch Überschuss Laden deaktiviert

"smart charging"
- wie „Smart“, jedoch ohne Null-Einspeisung/0-W-System und nur mit Überschuss Laden aktiv

***

#### Zendure Manager - Smart - Strategie der Leistungsverteilung (bei mehr als einem Gerät)
Verwendet ein Gerät so lang wie möglich und wechselt Sie nicht zu oft zwischen den Geräten.
Bis 85% Geräteauslastung wird nur ein Gerät genutzt, darüber teilt sich die Leistung gleichmäßig auf.

Für die Verteilung wird der relative SOC für alle Geräte berechnet  => kWh * (electricLevel-minsoc).
Dieser SOC wird in Schritten von 0,5 kWh berechnet, um häufiges Umschalten zu vermeiden. Wenn ein Gerät den 
SOC-Min-Grenzwert erreicht hat, wird es nicht mehr für die Verteilung verwendet.

Zum Entladen der Geräte oder verwendet in der Reihenfolge des größten relativen 
SOC.
Zum Laden der Geräte oder verwendet in der Reihenfolge des kleinsten relativen 
SOC.
Auf diese Weise bleibt die maximale „Spitzenleistung” so lange wie möglich verfügbar.

(Stand ist ggf. ab Version 1.2.X nicht mehr so korrekt)

***

#### BLE Verbindung wird nicht angezeigt bzw. nur sporadisch und damit klappt Umschaltung auf lokal MQTT nicht
  - vermutlich liegt es an der schlechten Reichweite von Bluetooth Stick & Zendure Device
  - einfachste Lösung: Abstand verringern und/oder fenster/türen öffnen bei der Umschaltung von Cloud zu lokal
  - mittels https://github.com/agittins/bermuda kann man die Geräte Signalstärke via RSSI Angabe besser einschätzen<br>
<img width="335" height="90" alt="{A66A49C1-32CB-4A41-8F61-CFCB57A9FFB6}" src="https://github.com/user-attachments/assets/3d92447b-fff3-45e1-94bc-3640b2361d96" /><br>


***

#### Sollten eure Geräte/Batterien nur teilweise auftauchen und/oder ggf. nur teilweise Entitäten Werte anzeigen
  1. Bei "Eintellungen" -> "Geräte und Dienste" -> "Zendure Integration" -> Drei punkte "neu laden" drücken<br>
   <img width="429" height="354" alt="{947E89C9-4346-4FC7-A73A-CE1A23F6A983}" src="https://github.com/user-attachments/assets/65bdd161-1cb0-4b80-b3d6-7338a467f181" /><br>
  2. anschließend HA neustarten und dann sollte es korrekt angezeigt werden

***

#### Nach Update von der HA Integration geht nichts mehr, davor lief es ohne Probleme
  - <img width="421" height="210" alt="478582010-4022380b-d594-42d3-89ea-81cbe1f26bc8" src="https://github.com/user-attachments/assets/70377d09-b433-4fc4-a08e-b435604fdf7d" /><br>
  - vermutlich hast du von einer sehr alten Version auf eine relativ neue ge-updatet
  - mit Einführung des Zendure-API-Tokens ist die Integration nicht mehr mit dem ZweiAccount möglich und muss konfiguriert werden
  - bitte lösche die Integration und einmal aus HACS ebenfalls entfernen und arbeite anschließend das Tutorial durch: [LINK](https://github.com/Kieft-C/Zendure-BKW-PV/wiki/Installation-Zendure-Home-Assistant-integration-%E2%80%93-Tutorial)

***

#### Smartmode aus dem ZendureManager funktioniert nicht.
  - Integration mit mind. Version 1.1.3 installiert?
  - Fusegroup und/oder P1 Power Sensor korrekt angegeben?
  - HEMS deaktiviert in ZendureApp?
  - Zendure Gerät hat neusten Updates bekommen?
***

#### Die Umschaltung auf lokal gelingt mir nicht
  - Bluetooth Stick ist korrekt installiert, in HA erkannt und in Reichweite zum Zendure Gerät?
  - bei der Umschaltung von Cloud auf lokal mind. 5min gewartet ?
    - die Umschaltung & das Update der BLE Daten erfolgt nur alle 5min, daher hier bitte entsprechend geduld mitbringen 
<img width="351" height="92" alt="{E3ECC259-6152-4BCA-8659-EE84652A6438}" src="https://github.com/user-attachments/assets/9642cc11-70e5-4c4c-95af-3315e8f847a1" /><br>
  - steht bei dem Zendure Kopf Gerät eine Bluetooth MAC-Adresse? Dies ist das zeichen, dass die BLE Verbindung vorhanden ist
  - ist die Entität "Verbindungsstatus: Verbunden" bei Cloud? falls nein -> Integration neu konfigurieren und Daten prüfen 
<img width="371" height="59" alt="{8784A806-DF82-46F7-80EC-D7CD00DFD37C}" src="https://github.com/user-attachments/assets/b4410c86-2b52-4c22-af49-279d14150a18" />

***

#### Bei mir gibt es kein ZenSDK, wann kommt das Update?
  - ZenSDK ist die neue Kommunikationsart um die lokale Kommunikation via MQTT herzustellen
  - SF800 Pro & 2400AC können ZenSDK und vermutlich alle zukünfitgen Zendure Geräte
  - HUB1200, HUB2000, AIO2400, HYPER2000 und SF800 benötigen eine Bluetooth Verbindung für die Umstellung auf lokales MQTT und sind nicht ZenSDK kompatibel

***

#### Bei mir funktioniert "nichts", trotz des Tutorials nicht alles richig und ich komme nicht weiter, aber meine Daten zur Installation stimmen 100%
  - dann ist es hilfreich ein Debug Log zu erstellen und in Github ein Issue zu eröffnen mit dem DebugLog als Anhang
  1. Debug-Protokollierung aktivieren bei Zendure HA Integration
  2. Integration löschen, aber nicht auch HACS löschen nur bei "Geräte & Dienste"
  3. Neustart von HA (nicht vom gesamten System) und wartet nach dem Neustart und laufenden System 5min, das auch wirklich alles initalisiert wurde
  4. Installiert die Zendure Integration erneut bei "geräte & Dienste"
  5. nach 5-10min kann Debug Log deaktiviert werden, da dann genügend Daten gesammelt worden
  6. jeder hat mit der Nutzung von HACS ein Profil bei Github, damit könnt ihr euch einloggen
  7. "New Issue" erstellen mit: https://github.com/Zendure/Zendure-HA/issues/new/choose
  8. Problem dort möglichst genau aber dennoch kurz beschreiben und Debug Log mit anhängen

***

#### Bei mir funktioniert "Dies" oder "Das" nicht, aber der rest geht, ich versteh schon wieder nicht was los ist
  - dann ist ebenfalls hilfreich ein Debug Log zu erstellen und in Github un dem DebugLog als Anhang
  1. gehe 1:1 genauso vor bei der vorherigen TroubleShoot Anleitung
  2. schalte / probiere an den Entitäten die nicht funktionieren wie sollten hin und her. Aber mit MIND. 5min Abstand mit jedem Schaltvorgang
  3. anschließend geht es weiter wie bei 5.Punkt oben

***

#### Wie erstelle ich ein DebugLog ?
  1. Bei "Eintellungen" -> "Geräte und Dienste" -> "Zendure Integration" -> Drei punkte oben rechts in der Statusleiste "Debug-Protokoll aktivieren" drücken<br><img width="800" height="150" alt="{96EFB17B-F198-41F6-9B43-906463360849}" src="https://github.com/user-attachments/assets/9214ec4d-b8ab-45df-8825-589046577711" /><br>
  2. anschließend sollte diese zeile auftauchen:<br>
<img width="750" height="150" alt="{F49AFBF5-1F22-4619-9BDE-6C1B1CD50791}" src="https://github.com/user-attachments/assets/9c18fa35-1324-4afa-a1d7-e5694250be3d" /><br>
  3. sobald Ihr wieder es deaktiviert, wird das Debug-Logfile lokal auf euer Gerät gespeichert

***

#### MQTT Logging zeigt bei Umschaltung von "CLOUD" zu "LOCAL" - Device XXXXX nicht authorisiert
  0. Einstellungen -> Personen -> Benutzer: Check ob das Device XXXXX nicht dort aufgelistet ist, dann:
  1. Starte DeBugLog der Zendure Integration
  2. Starte HA neu
  3. NeuLaden der Zendure Integration via dreiPunkte Menü bei Geräte&Dienste
  4. Check in Einstellungen -> Personen -> Benutzer ob das Device XXXXX angelegt wurde, falls ja:
  5. Umschaltung von Communication CLOUD zu LOCAL durchführen