Hier mein gesamter Dashboard Code.<br>
(Stand 20.04.2025)

Als Dashboard Integrationen aus HACS habe ich geladen:<br>
https://github.com/custom-cards/bar-card<br>
https://github.com/AmoebeLabs/flex-horseshoe-card<br>
https://github.com/kalkih/mini-graph-card<br>
https://github.com/FireSon/Zendure-HA<br>
https://github.com/FL550/dwd_weather<br>
https://github.com/mampfes/ha_epex_spot<br>
https://github.com/BJReplay/ha-solcast-solar<br>

````type: sections
title: PV
cards: []
sections:
  - type: grid
    cards:
      - show_current: true
        show_forecast: true
        type: weather-forecast
        entity: weather.hamburg_fu
        forecast_type: daily
        secondary_info_attribute: humidity
        forecast_slots: 5
      - type: custom:bar-card
        title: erwartete PV Leistung
        entities:
          - entity: sensor.solcast_pv_forecast_prognose_heute
            name: Heute
          - entity: sensor.solcast_pv_forecast_prognose_morgen
            name: Morgen
          - entity: sensor.solcast_pv_forecast_prognose_tag_3
            name: in 3T
          - entity: sensor.solcast_pv_forecast_prognose_tag_4
            name: in 4T
          - entity: sensor.solcast_pv_forecast_prognose_tag_5
            name: in 5T
        entity_row: false
        direction: up
        stack: horizontal
        severity:
          - color: Red
            from: 0
            to: 2
          - color: orange
            from: 2.1
            to: 3
          - color: null
            from: 3.1
            to: 5
          - color: Green
            from: 5.1
            to: 10
        max: 8
        height: null
        width: 60%
        positions:
          name: outside
          value: outside
          minmax: "off"
          icon: "off"
        decimal: 1
      - type: custom:mini-graph-card
        entities:
          - entity: sensor.hyper_2000_solar_input_power
        name: MPPT1+2 [last 6mon]
        chart_type: bar
        show:
          graph: false
          extrema: true
        color_thresholds:
          - value: 0
            color: orange
        points_per_hour: 2
        hours_to_show: 4320
      - square: false
        type: grid
        cards:
          - type: custom:mini-graph-card
            entities:
              - entity: sensor.hyper_2000_solar_power1
            name: MPPT1 (PV1+2) [last 6mon]
            chart_type: bar
            show:
              graph: false
              extrema: true
            color_thresholds:
              - value: 0
                color: lightgreen
            points_per_hour: 2
            hours_to_show: 4320
          - type: custom:mini-graph-card
            entities:
              - entity: sensor.hyper_2000_solar_power2
            name: MPPT2 (PV3+4) [last 6mon]
            chart_type: bar
            show:
              graph: false
              extrema: true
            color_thresholds:
              - value: 0
                color: lightblue
            points_per_hour: 2
            hours_to_show: 4320
        columns: 2
      - type: energy-solar-graph
    column_span: 1
  - type: grid
    cards:
      - type: energy-distribution
        link_dashboard: true
      - type: energy-usage-graph
      - type: history-graph
        entities:
          - entity: sensor.hyper_2000_output_home_power
          - entity: sensor.shellypro3em_xxx_total_active_power
          - entity: sensor.ab_discharge_real
          - entity: sensor.hyper_2000_pack_input_power
        hours_to_show: 2
  - type: grid
    cards:
      - square: false
        type: grid
        cards:
          - type: gauge
            entity: sensor.hyper_2000_pack_input_power
            name: Leistung aus Akku
            max: 1200
            needle: true
            severity:
              green: 0
              yellow: 300
              red: 600
          - type: gauge
            entity: sensor.hyper_2000_output_pack_power
            max: 800
            severity:
              green: 400
              yellow: 200
              red: 0
            needle: true
            name: Ladeleistung Akku
          - type: gauge
            entity: sensor.hyper_2000_output_home_power
            name: Leistung an Whg
            needle: true
            max: 1200
            severity:
              green: 0
              yellow: 300
              red: 600
          - type: gauge
            needle: true
            max: 120
            severity:
              green: 0
              yellow: 30
              red: 60
            entity: sensor.hyper_eigenverbrauch
            unit: W
          - type: gauge
            needle: true
            max: 1200
            severity:
              green: 0
              yellow: 300
              red: 600
            entity: sensor.ab_discharge_real
            unit: W
          - type: gauge
            needle: true
            max: 1200
            severity:
              green: 0
              yellow: 300
              red: 600
            entity: sensor.ab_charge_real
            unit: W
          - type: gauge
            entity: sensor.shellypro3em_xxx_temperature
            needle: true
            name: Temp Shelly 3EMPro
            min: 0
            max: 75
            severity:
              green: 0
              yellow: 30
              red: 50
          - type: gauge
            entity: sensor.hyper_2000_hyper_tmp
            needle: true
            max: 60
            min: -10
            name: Temp Hyper
            severity:
              green: 0
              yellow: 40
              red: 50
        columns: 4
      - type: custom:mini-graph-card
        name: Σ Batterie [2d]
        entities:
          - entity: number.hyper_2000_soc_set
            show_line: false
            show_points: false
            show_state: true
          - entity: sensor.hyper_2000_electric_level
            show_line: true
            show_points: true
            show_state: true
        color_thresholds:
          - value: 75
            color: "#008800"
          - value: 50
            color: "#d35400"
          - value: 25
            color: "#ff0000"
        hours_to_show: 48
        line_width: 2
        smoothing: false
        points_per_hour: 60
        show:
          name: true
          labels: true
          legend: false
          show_indicator: true
        font_size: 55
        align_state: right
        align_header: center
        align_icon: left
        font_size_header: 15
      - square: false
        type: grid
        cards:
          - type: horizontal-stack
            cards:
              - type: custom:mini-graph-card
                entities:
                  - entity: sensor.bat1_min_vol
                    name: AB1000S
                    show_state: false
                  - entity: sensor.bat1_max_vol
                    show_state: false
                hours_to_show: 168
                smoothing: false
                show:
                  fill: false
                  labels: true
                  extrema: true
                  graph: false
                  name: true
                  icon: false
                  legend: false
                  state: false
                font_size: 80
                font_size_header: 10
              - type: custom:flex-horseshoe-card
                entities:
                  - entity: sensor.bat1_soc_level
                    area: BAT1
                  - entity: sensor.bat1_min_vol
                  - entity: sensor.bat1_max_vol
                  - entity: sensor.bat1_max_temp
                  - entity: sensor.bat1_power
                  - entity: sensor.bat1_batcur
                  - entity: sensor.bat1_total_vol
                show:
                  horseshoe_style: lineargradient
                layout:
                  states:
                    - id: 0
                      entity_index: 0
                      xpos: 50
                      ypos: 57
                      styles:
                        - font-size: 4.0em;
                    - id: 1
                      entity_index: 1
                      xpos: 31
                      ypos: 35
                      styles:
                        - font-size: 1.5em;
                    - id: 2
                      entity_index: 2
                      xpos: 70
                      ypos: 35
                      styles:
                        - font-size: 1.5em;
                    - id: 3
                      entity_index: 3
                      xpos: 50
                      ypos: 23
                      styles:
                        - font-size: 1.5em;
                    - id: 4
                      entity_index: 4
                      xpos: 50
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                    - id: 5
                      entity_index: 5
                      xpos: 17
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                    - id: 6
                      entity_index: 6
                      xpos: 85
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                  areas:
                    - id: 0
                      entity_index: 0
                      xpos: 50
                      ypos: 75
                      styles:
                        - font-size: 2.5em;
                horseshoe_scale:
                  min: 0
                  max: 100
                color_stops:
                  "40": red
                  "100": green
          - type: horizontal-stack
            cards:
              - type: custom:mini-graph-card
                entities:
                  - entity: sensor.bat2_min_vol
                    show_state: false
                    name: AB2000
                  - entity: sensor.bat2_max_vol
                    show_state: false
                hours_to_show: 168
                show:
                  fill: false
                  labels: false
                  extrema: true
                  graph: false
                  name: true
                  icon: false
                  legend: true
                  state: false
                font_size: 80
                font_size_header: 10
              - type: custom:flex-horseshoe-card
                entities:
                  - entity: sensor.bat2_soc_level
                    area: BAT2
                  - entity: sensor.bat2_min_vol
                  - entity: sensor.bat2_max_vol
                  - entity: sensor.bat2_max_temp
                  - entity: sensor.bat2_power
                  - entity: sensor.bat2_batcur
                  - entity: sensor.bat2_total_vol
                show:
                  horseshoe_style: lineargradient
                layout:
                  states:
                    - id: 0
                      entity_index: 0
                      xpos: 50
                      ypos: 57
                      styles:
                        - font-size: 4.0em;
                    - id: 1
                      entity_index: 1
                      xpos: 31
                      ypos: 35
                      styles:
                        - font-size: 1.5em;
                    - id: 2
                      entity_index: 2
                      xpos: 70
                      ypos: 35
                      styles:
                        - font-size: 1.5em;
                    - id: 3
                      entity_index: 3
                      xpos: 50
                      ypos: 23
                      styles:
                        - font-size: 1.5em;
                    - id: 4
                      entity_index: 4
                      xpos: 50
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                    - id: 5
                      entity_index: 5
                      xpos: 17
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                    - id: 6
                      entity_index: 6
                      xpos: 85
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                  areas:
                    - id: 0
                      entity_index: 0
                      xpos: 50
                      ypos: 75
                      styles:
                        - font-size: 2.5em;
                horseshoe_scale:
                  min: 0
                  max: 100
                color_stops:
                  "40": red
                  "100": green
          - type: horizontal-stack
            cards:
              - type: horizontal-stack
                cards:
                  - type: custom:mini-graph-card
                    entities:
                      - entity: sensor.bat3_min_vol
                        name: AB2000
                        show_state: false
                      - entity: sensor.bat3_max_vol
                        show_state: false
                    hours_to_show: 168
                    smoothing: false
                    show:
                      fill: false
                      labels: true
                      extrema: true
                      graph: false
                      name: true
                      icon: false
                      legend: true
                      state: false
                    font_size: 80
                    font_size_header: 10
              - type: custom:flex-horseshoe-card
                entities:
                  - entity: sensor.bat3_soc_level
                    area: BAT3
                  - entity: sensor.bat3_min_vol
                  - entity: sensor.bat3_max_vol
                  - entity: sensor.bat3_max_temp
                  - entity: sensor.bat3_power
                  - entity: sensor.bat3_batcur
                  - entity: sensor.bat3_total_vol
                show:
                  horseshoe_style: lineargradient
                layout:
                  states:
                    - id: 0
                      entity_index: 0
                      xpos: 50
                      ypos: 57
                      styles:
                        - font-size: 4.0em;
                    - id: 1
                      entity_index: 1
                      xpos: 31
                      ypos: 35
                      styles:
                        - font-size: 1.5em;
                    - id: 2
                      entity_index: 2
                      xpos: 70
                      ypos: 35
                      styles:
                        - font-size: 1.5em;
                    - id: 3
                      entity_index: 3
                      xpos: 50
                      ypos: 23
                      styles:
                        - font-size: 1.5em;
                    - id: 4
                      entity_index: 4
                      xpos: 50
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                    - id: 5
                      entity_index: 5
                      xpos: 17
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                    - id: 6
                      entity_index: 6
                      xpos: 85
                      ypos: 93
                      styles:
                        - font-size: 1.5em;
                        - opacity: 0.75;
                  areas:
                    - id: 0
                      entity_index: 0
                      xpos: 50
                      ypos: 75
                      styles:
                        - font-size: 2.5em;
                horseshoe_scale:
                  min: 0
                  max: 100
                color_stops:
                  "40": red
                  "100": green
        columns: 1
    column_span: 1
  - type: grid
    cards:
      - square: false
        type: grid
        cards:
          - type: gauge
            entity: sensor.shellypro3em_xxx_total_active_power
            needle: false
            max: 3500
            name: Restbezug (Shelly)
          - type: energy-self-sufficiency-gauge
          - type: energy-solar-consumed-gauge
        columns: 3
      - square: false
        type: grid
        cards:
          - type: tile
            entity: select.zendure_manager_operation
            features_position: bottom
            vertical: false
          - type: tile
            entity: sensor.hyper_2000_connection_status
            features_position: bottom
            vertical: false
        columns: 2
      - type: horizontal-stack
        cards:
          - type: tile
            name: Heat ABs
            show_entity_picture: false
            hide_state: false
            vertical: false
            entity: binary_sensor.hyper_2000_heat_state
            features_position: bottom
          - type: tile
            show_entity_picture: true
            vertical: false
            name: HypWifi
            features_position: bottom
            entity: binary_sensor.hyper_2000_wifi_state
          - type: tile
            features_position: bottom
            vertical: false
            entity: sensor.hyper_2000_pack_state
            name: HypStatus
      - type: horizontal-stack
        cards:
          - type: tile
            entity: sensor.hyper_2000_remain_out_time
            vertical: false
            name: t bis MinSoC
            hide_state: false
            show_entity_picture: false
            features_position: bottom
          - type: tile
            entity: sensor.hyper_2000_remain_input_time
            vertical: false
            name: t bis MaxSoc
            hide_state: false
            show_entity_picture: false
            features_position: bottom
      - type: horizontal-stack
        cards:
          - type: tile
            show_entity_picture: false
            hide_state: false
            vertical: false
            entity: binary_sensor.hyper_2000_pass
            features_position: bottom
            name: Bypass
          - type: tile
            entity: sensor.electriclevel_at_100_time
            features_position: bottom
            vertical: false
            name: Count 100% in 14d
      - type: tile
        show_entity_picture: true
        vertical: false
        entity: sensor.energy_import_daily
        name: Import Daily
      - type: tile
        show_entity_picture: true
        vertical: false
        entity: sensor.energy_import_monthly
        name: Import Montly
      - type: tile
        show_entity_picture: true
        vertical: false
        entity: sensor.energy_export_daily
        name: Export Daily
      - type: tile
        show_entity_picture: true
        vertical: false
        entity: sensor.energy_export_monthly
        name: Export Monthly
      - type: horizontal-stack
        cards:
          - type: tile
            show_entity_picture: false
            hide_state: false
            vertical: false
            entity: sensor.pv_kwh_tag
            features_position: bottom
            name: PV Day
          - type: tile
            show_entity_picture: true
            vertical: false
            name: PV Month
            features_position: bottom
            entity: sensor.pv_kwh_monat
          - type: tile
            features_position: bottom
            vertical: false
            entity: sensor.pv_kwh_jahr
            name: PV Jahr
      - type: history-graph
        entities:
          - entity: sensor.aussentemperatur_www
          - entity: sensor.hyper_2000_hyper_tmp
          - entity: sensor.BAT1_max_temp
          - entity: sensor.BAT2_max_temp
          - entity: sensor.shellypro3em_xxx_temperature
        hours_to_show: 24
        logarithmic_scale: false
        min_y_axis: -5
max_columns: 4
dense_section_placement: true
subview: false
````