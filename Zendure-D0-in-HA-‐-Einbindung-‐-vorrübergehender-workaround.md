
## Der "Zendure SM D0 Intelligenter D0-Zähler"<br>
...ist aktuell in der HA Zendure Integration noch nicht unterstützt. [https://github.com/Zendure/Zendure-HA](https://github.com/Zendure/Zendure-HA)<br>
<img width="300" height="300" alt="grafik" src="https://github.com/user-attachments/assets/8e586b85-bc0e-409a-8685-a98cc3cf3306" /> <br>

Durch Zufall (Danke Olli S.) & Hilfe habe ich einen Workaround gefunden wie man diesen doch in HA einbinden & als Power-Sensor für die Zendure Integration nutzen kann.
Vorrausetzung: HA mit Mosquitto MQTT Broker und angelegten Benutzer in HA (nicht "Person")

### Schritt 1: ZendureApp<br>
<img width="278" height="366" alt="grafik" src="https://github.com/user-attachments/assets/68ba90aa-a5da-46f8-87a6-371b50f9ae10" /><br>
in offizieller Zendure App MQTT bei D0 Sensor aktivieren und folgende Daten eintragen:<br>
MQTT Broker: Eure IP-Adresse vom Homeassistant-Server<br>
MQTT Port: 1883<br>
MQTT User: Username aus HA<br>
MQTT PW: PW zum Usernamen aus HA<br>

### Schritt 2: MQTT Explorer<br>
via MQTT Explorer ([https://mqtt-explorer.com/](https://mqtt-explorer.com/)) kann man die selben Daten nutzen und schauen ob generell der MQTT Broker auf dem HA läuft und nach 5min warten sollte dort auch der Punkt "Zendure" auftauchen.<br>
<img width="1009" height="618" alt="grafik" src="https://github.com/user-attachments/assets/cd658a4c-f9b0-4052-8a6e-cb1b7ca1a7c3" /><br>

### Schritt 3: HA<br>
Wenn dies dort erfolgreich auftauchte, kann HA neugestartet werden und unter "Geräte" in HA sollte ein neues MQTT Gerät gefunden werden welches 3 Entitäten besitzt: 
- Aktuelle Leistung
- Verbrauchte Energy (Summenzähler seit Nutzung des D0's)
- Eingespeiste Energy (Summenzähler seit Nutzung des D0's)

Der Leistungssensor kann so für die Zendure HA Intergration zum power-sensor Abgleich genutzt werden um den Smart-Betrieb umzusetzen.

### Schritt 4: Energy Dashboard<br>
Die beiden Energy Entitäten **KÖNNTEN NICHT** ohne weiteres im Energy Dashboard eingebunden werden. (Netzbezug- & einspeisung).
Woraround hier könnte sein drei Teile in der configuration.yaml hinzuzufügen:

Teil 1:<br>
```
template:
  - sensor:
      - name: "D0 Netzleistung Bezug"
        unique_id: d0_bezug
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        value_template: >
          {{ max(states('sensor.ZENDUREtotalpowersensorHIEReinsetzen') | float(0), 0) }}

      - name: "D0 Netzleistung Einspeisung"
        unique_id: d0_einspeisung
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        value_template: >
          {{ max(-1 * (states('sensor.ZENDUREtotalpowersensorHIEReinsetzen') | float(0)), 0) }}
```
Teil 2:
```
sensor:
  - platform: integration
    source: sensor.d0_netzleistung_bezug
    name: D0 Netzbezug Energie
    unit_prefix: k
    round: 3
    method: trapezoidal
    unit_time: h

  - platform: integration
    source: sensor.d0_netzleistung_einspeisung
    name: D0 Netzeinspeisung Energie
    unit_prefix: k
    round: 3
    method: trapezoidal
    unit_time: h
```
Teil 3:
```
template:
  - sensor:
      - name: "D0 Netzbezug Gesamt"
        unique_id: d0_netzbezug_gesamt
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total_increasing
        value_template: "{{ states('sensor.d0_netzbezug_energie') | float(0) }}"

      - name: "D0 Netzeinspeisung Gesamt"
        unique_id: d0_netzeinspeisung_gesamt
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total_increasing
        value_template: "{{ states('sensor.d0_netzeinspeisung_energie') | float(0) }}"
```
Schritt 4:
🧪 Nach dem Neustart prüfen<br>
Developer Tools → States -> Alle Sensoren vorhanden?

Energy Dashboard<br>
Netzbezug → D0 Netzbezug Gesamt<br>
Einspeisung → D0 Netzeinspeisung Gesamt<br>

**Alle Angaben ohne Gewähr und möglicherweise ist dieser Artikel veraltet und die fantatischen Entwickler der Community Integration für Zendure haben es bereits implementiert. Bitte immer dort sowohl die Issue & Discussion Seite durchsuchen & lesen. Link siehe oben.**
