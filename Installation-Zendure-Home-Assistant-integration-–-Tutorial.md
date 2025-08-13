Dieses Tutorial führt durch die Installation der offiziellen Zendure-Integration von FireSon in Home Assistant und ermöglicht die Automatisierung von Zendure-Geräten.

### Vorraussetzung:
- Homeassistant, als Basis system laufend
- Home Assistant Community Store (HACS) muss installiert sein und erreichbar sein
- Home Assistant Zendure integration version mind. v1.1.3
  - aktuelle Version via https://github.com/Zendure/Zendure-HA (FireSons Integration wurde von zendure übernommen)

#### Step 1: Installtion von HACS (wenn nicht bereits installiert)
- https://hobbyblogging.de/home-assistant-hacs-installation

#### Step 2: Hinzufügen der Zendure Integration via HACS
- Nachdem HACS eingerichtet ist, können Sie die Zendure-Integration ganz einfach hinzufügen, indem Sie hier klicken: [LINK](https://my.home-assistant.io/redirect/hacs_repository/?owner=Zendure&repository=Zendure-HA&category=integration)

- Zugriff auf HACS:
  - Wenn Sie zum ersten Mal darauf zugreifen, müssen Sie sich möglicherweise mit Ihrem GitHub-Konto autorisieren.
- Fügen Sie die Zendure-Integration hinzu:
  - Klicken Sie im HACS-Bereich oben rechts auf die drei Punkte.
  - Fügen Sie das folgende benutzerdefinierte Repository als Integration hinzu: https://github.com/FireSon/Zendure-HA.
- Installieren Sie die Zendure-Integration:
  - Klicken Sie auf die Schaltfläche „Installieren“ oder „Herunterladen“ oder "erneut herunterladen"
  - HACS lädt die Zendure-Integration automatisch herunter und installiert sie in Ihrer Home Assistant-Instanz.
    - Es gibt hier die Möglichkeit auch "eine andere Versionen" herunter zuladen und ggf. bei Problemen zurück zu springen, falls der neue Release fehler aufzeigen sollte

<img width="534" height="485" alt="{39BB6EE7-E25A-48AE-95D5-95ED969B8B2B}" src="https://github.com/user-attachments/assets/d48ac97a-d12a-497d-a2d5-0a227b160f3b" />
<img width="547" height="499" alt="{66393052-93C7-4BC9-BC32-2200772DE14A}" src="https://github.com/user-attachments/assets/a8468fe1-756e-425f-837d-ab708eb618e3" /><br>
- HA wird anschließend einen Neustart erbitten, falls nicht, führt diesen manuell aus

#### Step 3: Einrichtung der Zendure Integration
- Gehe zu "Einstellungen" -> "Geräte & Dienste" - > "+ Integration hinzufügen" und dort Zendure Integration suchen
- Dann öffnet sich ein Fenster welches Daten abfragt zur Einrichtung:
<img width="448" height="461" alt="grafik" src="https://github.com/user-attachments/assets/15a4e6f2-10be-4eff-8c7d-d1d6ac53bece" /><br>
- Zendure Token:
  - Der Token-API-Schlüssel findet Ihr in dem Zendure-Konto in der Zendure App
  - Zendure App -> Profil -> "Autorisierung-Cloud-Schlüssel" dieser wird für euch erstellt und darf mit niemanden geteilt werden
- "P1 Sensor für Smart Matching"
  - möchtet Ihr die zendure Integration nicht zur Datenanzeige nutzen, sondern auch zur Nulleinspeiseregelung, gebt Ihr hier die Entität an, welche zum Abgleich der Nulleinspeisung genutzt werden soll
  - bei mir ist ein Shelly 3em pro und der total active power sensor
  - möglich ist aber hier jeder sensor der den entsprechend Wert liefert zum abgleich
- MQTT-Kommunikation loggen
  - bietet sich an dies einzuschalten, falls man zum troubleshot ein Debug-Log erstellt, werden diese Informationen  mit im Logfile geschrieben
- Lokalen Mosquitto MQTT AddOn verwenden
  - möchte man sich von der Cloud abkoppeln, muss dies optional aktiviert werden
  - **HINWEIS**: erweiterte Kenntnisse und Schritte nötig, nichts für einsteiger!
  - wenn ihr dies aktiviert, folgt ein weiteres popup was weitere daten abfragt.
  - Mosquitto AddOn muss vorab installiert worden sein [LINK](https://www.home-assistant.io/integrations/mqtt/)
<img width="441" height="614" alt="grafik" src="https://github.com/user-attachments/assets/48e2540e-a461-4904-b66a-3d0b977acca3" /><br>
    - mqttserver: ist die IP von euerem HA-Server
    - mqttport: 1883 (standard-port)
    - mqttuser: user den Ihr im mosquitto addon angelegt habt oder bei HA "Einstellungn"->"personen"->"Benutzer"
    - mqttpsw: zugehöriges passwort zum angelegten user
    - Wifi SSID: euer lokaler WLAN Name (bevorzugt geraten wird zu 2,4Ghz)
    - Wifi Passwort: das dazugehörige passwort zum WLAN
  - wenn Ihr dies alles richtig eingetragen habt und "ok" gedrückt habt, tauchen nun im besten Falle eure Geräte in einer Liste

// Via MQTT Explorer lässt sich prüfen ob die Daten aus dem HA Server abgerufen werden können und man kann somit prüfen ob die Daten korrekt sind. https://mqtt-explorer.com/

- Es werden folgende Geräte getrennt angelegt:
  - Zendure Manager, mit folgenden Auswahl möglichkeiten.
<img width="304" height="470" alt="{7084A36D-E444-445B-8943-C4500A6B32BF}" src="https://github.com/user-attachments/assets/e9c6f276-a3ff-4247-8f24-e960fc417296" /><br>
    - smarte Leistungsregelung - ist die Nulleinspeisung mit dem Abgleich eures P1-Power Sensors
  - jeder Akku wird separat aufgelistet
  - Jedes "Kopf" Zendure Gerät wird einzeln aufgelistet (zb.: Hyper, oder SF800 etc.)
  - jedes "Kopf" gerät muss noch eine Geräte Sicherungsgruppe (oder Fusegroup) zu geordnet bekommen, ohne diese Zuordnung funktioniert der Smartmatch Mode **NICHT (!)**
    - daher erforderliche nächste Aktion, sonst funktioniert nichts: Gehen Sie zu jedem Gerät und wählen Sie dessen „Gerätesicherungsgruppe“ aus. Wenn sich die Geräte in derselben Phase befinden, können Sie „Sicherungsgruppe max. Y Watt“ auswählen, wobei Y die maximale Leistung ist, die der Wechselstromanschluss verarbeiten kann. Gehen Sie dann zum zweiten Gerät und wählen Sie: „Teil von Gerät X Sicherungsgruppe“. Auf diese Weise können Sie Geräte gruppieren, und die Integration stellt sicher, dass sie zusammen die maximale Leistung nicht überschreiten. Wenn ein Gerät allein steht, wählen Sie einfach „Gerät hat eigenen Stromkreis oder eigene Phase“.