nach Erfolgreicher Einbindung der Sensoren in Homeassistant nach:
https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant

werden manche Sensoren nicht mehr ausreichend oft aktualisiert und bleiben mit falschen (alten) Werten stehen.
Diese Sensoren sollte man nullen, damit die Statistik in HA nicht falsche Sachen verarbeitet.

z-master42 hat dies ebenfalls sehr gut bereits eingebunden.
Ich zeige nur einen parallel Weg auf, ich habe so pro "nullung" eine YAML-Automation erstellt in HA.

``

