nach Erfolgreicher Einbindung der Sensoren in Homeassistant nach:
https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant

werden manche Sensoren nicht mehr ausreichend oft aktualisiert und bleiben mit falschen (alten) Werten stehen.
Diese Sensoren sollte man nullen, damit die Statistik in HA nicht falsche Sachen verarbeitet.

z-master42 hat dies ebenfalls sehr gut bereits eingebunden.
Ich zeige nur einen parallel Weg auf, ich habe so pro "nullung" eine YAML-Automation erstellt in HA.

``#Batterie Ladeleistung Nullen`
`- id: '<deineAutomationID>'`
  `alias: Batterieladung nullen`
  `description: ''`
  `triggers:`
  `- entity_id:`
    `- sensor.outputpackpower`
    `above: 0`
    `trigger: numeric_state`
  `conditions:`
  `- condition: not`
    `conditions:`
    `- condition: state`
      `entity_id: sensor.packinputpower`
      `state: '0'`
    `- condition: state`
      `entity_id: sensor.outputpackpower`
      `state: '0'`
  `actions:`
  `- metadata: {}`
    `data:`
      `qos: '0'`
      `topic: <appKey>/<deviceID>/state`
      `payload: '{"packInputPower":0}'`
    `action: mqtt.publish`
  `- action: mqtt.publish`
    `metadata: {}`
    `data:`
      `evaluate_payload: false`
      `qos: 0`
      `retain: false`
      `topic: <appKey>/<deviceID>/state`
      `payload: '{"outputPackPower":0}'`
  `mode: single``

