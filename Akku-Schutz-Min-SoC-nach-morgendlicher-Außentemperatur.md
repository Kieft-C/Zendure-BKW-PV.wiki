HA Automation für zwei Hyper, kann natürlich abgewandelt werden für nur ein Gerät.

Vorraussetzungen:
- Homeassistant ;-)
- Zendure Integration
- Sensor der Außentemperatur liefert 

Mein setup:
Hyper A - Outdoor, daher aggressivere Anhebung<br>
Hyper B - Indoor

```
alias: Z0 - Akku Schutz Min SoC nach morgendlicher Außentemperatur (A/B getrennt)
description: >
  Setzt die minimalen SoC-Grenzwerte der Hyper-Akkus abhängig von der
  Außentemperatur einmal täglich um 06:00 Uhr. Schickt nur eine
  Benachrichtigung, wenn sich Werte tatsächlich ändern.
triggers:
  - at: "06:00:00"
    trigger: time
conditions: []
actions:
  - choose:
      - conditions:
          - condition: template
            value_template: >
              {{ soc_min_a_new != soc_min_a_old or soc_min_b_new !=
              soc_min_b_old }}
        sequence:
          - if:
              - condition: template
                value_template: "{{ soc_min_a_new != soc_min_a_old }}"
            then:
              - target:
                  entity_id: number.hyper_2000_min_soc
                data:
                  value: "{{ soc_min_a_new }}"
                action: number.set_value
          - if:
              - condition: template
                value_template: "{{ soc_min_b_new != soc_min_b_old }}"
            then:
              - target:
                  entity_id: number.hyper_2000_b_min_soc
                data:
                  value: "{{ soc_min_b_new }}"
                action: number.set_value
          - data:
              title: Min SoC Anpassung
              message: >
                Außentemperatur: {{ temp | round(1) }} °C Hyper A: {{
                soc_min_a_old }} % → {{ soc_min_a_new }} % Hyper B: {{
                soc_min_b_old }} % → {{ soc_min_b_new }} %
            action: notify.persistent_notification
variables:
  temp: "{{ states('sensor.aussentemperatur_www') | float(999) }}"
  soc_min_a_new: |
    {% if temp > 20 %}
      5
    {% elif temp > 15 %}
      10
    {% elif temp > 10 %}
      20
    {% elif temp > 5 %}
      30
    {% elif temp > 0 %}
      40
    {% else %}
      50
    {% endif %}
  soc_min_b_new: |
    {% if temp > 20 %}
      5
    {% elif temp > 15 %}
      5
    {% elif temp > 10 %}
      10
    {% elif temp > 5 %}
      15
    {% elif temp > 0 %}
      20
    {% else %}
      25
    {% endif %}
  soc_min_a_old: "{{ states('number.hyper_2000_min_soc') | float(0) }}"
  soc_min_b_old: "{{ states('number.hyper_2000_b_min_soc') | float(0) }}"
mode: single
````