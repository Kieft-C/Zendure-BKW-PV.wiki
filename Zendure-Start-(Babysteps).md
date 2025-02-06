nach Erfolgreicher Einbindung der Sensoren in Homeassistant nach:
https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant

werden manche Sensoren nicht mehr ausreichend oft aktualisiert und bleiben mit falschen (alten) Werten stehen.
Diese Sensoren sollte man nullen, damit die Statistik in HA nicht falsche Sachen verarbeitet.

z-master42 hat dies ebenfalls sehr gut bereits eingebunden.
Ich zeige nur einen parallel Weg auf, ich habe so pro "nullung" eine YAML-Automation erstellt in HA.
In HA Einstellungen -> Automationen & Szenen -> + Automation erstellen -> "Neue Automation erstellen"
dann über die drei Punkte oben rechts "in YAML bearbeiten" und den Code einfügen.
Zusätzlich <appKey>/<deviceID>/state abändern, wie in der mqtt.yaml.
Und wie immer, extrem auf die Anordnungen & Einrückungen des Codes achten beim kopieren/bearbeiten.

Automation "#Batterie Ladeleistung Nullen"
```
alias: Batterieladung nullen
description: ""
triggers:
  - entity_id:
      - sensor.outputpackpower
    above: 0
    trigger: numeric_state
conditions:
  - condition: not
    conditions:
      - condition: state
        entity_id: sensor.packinputpower
        state: "0"
      - condition: state
        entity_id: sensor.outputpackpower
        state: "0"
actions:
  - metadata: {}
    data:
      qos: "0"
      topic: <appKey>/<deviceID>/state
      payload: "{\"packInputPower\":0}"
    action: mqtt.publish
  - action: mqtt.publish
    metadata: {}
    data:
      evaluate_payload: false
      qos: 0
      retain: false
      topic: <appKey>/<deviceID>/state
      payload: "{\"outputPackPower\":0}"
mode: single
```

Automation "#Batterie Entladeleistung Nullen"
```
- id: '<deineAutomationID>'
  alias: Batterieentladung nullen
  description: ''
  triggers:
  - entity_id:
    - sensor.packinputpower
    above: 0
    trigger: numeric_state
  conditions:
  - condition: not
    conditions:
    - condition: state
      entity_id: sensor.outputpackpower
      state: '0'
  actions:
  - metadata: {}
    data:
      qos: '0'
      topic: <appKey>/<deviceID>/state
      payload: '{"outputPackPower":0}'
    action: mqtt.publish
  mode: single
```
Automation: #OutputpackPower auf 0 nach 300sec Inaktivität
```
- id: '<deineAutomationID>'
  alias: Setze outputpackpower auf 0 nach 300 Sekunden Inaktivität
  description: Setze den Sensor outputpackpower auf 0, wenn er sich 180 Sekunden lang
    nicht ändert.
  triggers:
  - entity_id:
    - sensor.outputpackpower
    for:
      hours: 0
      minutes: 0
      seconds: 300
    trigger: state
  conditions: []
  actions:
  - action: mqtt.publish
    data:
      qos: '0'
      payload: '{"outputPackPower":0}'
      topic: <appKey>/<deviceID>/state
  mode: single
```
Automation: #OutputHomePower auf 0 nach 300sec Inaktivität
```
- id: '<deineAutomationID>'
  alias: Setze outputhomepower auf 0 nach 300 Sekunden Inaktivität
  description: Setze den Sensor outputhomepower auf 0, wenn er sich 180 Sekunden lang
    nicht ändert.
  triggers:
  - entity_id:
    - sensor.outputhomepower
    for:
      hours: 0
      minutes: 0
      seconds: 300
    trigger: state
  conditions: []
  actions:
  - action: mqtt.publish
    data:
      qos: '0'
      payload: '{"outputHomePower":0}'
      topic: <appKey>/<deviceID>/state
  mode: single
```
Automation: #solarpower1 auf 0 nach 180sec Inaktivität
```
- id: '<deineAutomationID>'
  alias: Setze solarpower1 auf 0, wenn er sich 180 Sekunden lang nicht ändert
  description: Setze den Sensor solarpower1 auf 0, wenn er sich 180 Sekunden lang
    nicht ändert.
  triggers:
  - entity_id:
    - sensor.solarpower1
    for:
      seconds: 180
    trigger: state
  conditions: []
  actions:
  - action: mqtt.publish
    data:
      qos: '0'
      payload: '{"solarPower1":0}'
      topic: <appKey>/<deviceID>/state
  mode: single
```
Automation: #solarpower2 auf 0 nach 180sec Inaktivität
```
- id: '<deineAutomationID>'
  alias: Setze solarpower2 auf 0, wenn er sich 180 Sekunden lang nicht ändert
  description: Setze den Sensor solarpower2 auf 0, wenn er sich 180 Sekunden lang
    nicht ändert.
  triggers:
  - entity_id:
    - sensor.solarpower2
    for:
      seconds: 180
    trigger: state
  conditions: []
  actions:
  - action: mqtt.publish
    data:
      qos: '0'
      payload: '{"solarPower2":0}'
      topic: <appKey>/<deviceID>/state
  mode: single
```