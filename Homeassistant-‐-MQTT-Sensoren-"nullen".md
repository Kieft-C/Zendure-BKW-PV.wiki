Nach erfolgreicher Einbindung der MQTT Sensoren in Homeassistant
- https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant -

...werden manche Sensoren nicht mehr ausreichend oft aktualisiert und bleiben mit alten (falsch wirkenden) Werten stehen.
Diese Sensoren kann man "nullen", damit die Statistik in HA korrekter dargestellt wird.

z-master42 hat dies ebenfalls sehr gut bereits erläutert.
Ich zeige einen zweiten Weg, wie ich meine "Nullung" durchführe in HA.

In HA unter "Einstellungen" -> "Automationen & Szenen" -> "+ Automation erstellen" (unten rechts) -> "Neue Automation erstellen"
dann über die drei Punkte oben rechts "in YAML bearbeiten" und den Code dort einfügen.

Zusätzlich <appKey>/<deviceID>/state abändern, wie in der mqtt.yaml.
Darauf achten das beim kopieren des Codes alle Einrückungen, Groß- und Kleinschreibungen und Bestandteile bestehen bleiben.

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
alias: Batterieentladung nullen
description: ""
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
        state: "0"
actions:
  - metadata: {}
    data:
      qos: "0"
      topic: <appKey>/<deviceID>/state
      payload: "{\"outputPackPower\":0}"
    action: mqtt.publish
mode: single
```
Automation: #OutputpackPower auf 0 nach 180sec Inaktivität
```
alias: Setze outputpackpower auf 0 nach 300 Sekunden Inaktivität
description: >-
  Setze den Sensor outputpackpower auf 0, wenn er sich 180 Sekunden lang nicht
  ändert.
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
      qos: "0"
      payload: "{\"outputPackPower\":0}"
      topic: <appKey>/<deviceID>/state
mode: single
```
Automation: #OutputHomePower auf 0 nach 300sec Inaktivität
```
alias: Setze outputhomepower auf 0 nach 300 Sekunden Inaktivität
description: >-
  Setze den Sensor outputhomepower auf 0, wenn er sich 180 Sekunden lang nicht
  ändert.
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
      qos: "0"
      payload: "{\"outputHomePower\":0}"
      topic: <appKey>/<deviceID>/state
mode: single
```
Automation: PackInputPower auf 0, nach 180 sek. inaktivität

```
alias: Setze packinputpowerauf 0, wenn er sich 180 Sekunden lang nicht ändert.
description: Setze den packinputpowerauf 0, wenn er sich 180 Sekunden lang nicht ändert.
triggers:
  - entity_id:
      - sensor.packinputpower
    for:
      hours: 0
      minutes: 0
      seconds: 300
    trigger: state
  - trigger: numeric_state
    entity_id:
      - sensor.packinputpower
    below: 1000
conditions: []
actions:
  - action: mqtt.publish
    data:
      qos: "0"
      payload: "{\"packInputPower\":0}"
      topic: <appKey>/<deviceID>/state
mode: single
````

Automation: #solarinputpower auf 0 nach 180sec Inaktivität
```
alias: Setze solarInputPower auf 0, wenn er sich 180 Sekunden lang nicht ändert.
description: Setze den solarInputPower auf 0, wenn er sich 180 Sekunden lang nicht ändert.
triggers:
  - entity_id:
      - sensor.solarinputpower
    for:
      seconds: 180
    trigger: state
conditions: []
actions:
  - action: mqtt.publish
    data:
      qos: "0"
      payload: "{\"solarinputpower\":0}"
      topic: <appKey>/<deviceID>/state
mode: single
```

Automation: #solarpower1 auf 0 nach 180sec Inaktivität
```
alias: Setze solarpower1 auf 0, wenn er sich 180 Sekunden lang nicht ändert
description: >-
  Setze den Sensor solarpower1 auf 0, wenn er sich 180 Sekunden lang nicht
  ändert.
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
      qos: "0"
      payload: "{\"solarPower1\":0}"
      topic: <appKey>/<deviceID>/state
mode: single
```
Automation: #solarpower2 auf 0 nach 180sec Inaktivität
```
alias: Setze solarpower2 auf 0, wenn er sich 180 Sekunden lang nicht ändert
description: >-
  Setze den Sensor solarpower2 auf 0, wenn er sich 180 Sekunden lang nicht
  ändert.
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
      qos: "0"
      payload: "{\"solarPower2\":0}"
      topic: <appKey>/<deviceID>/state
mode: single

```