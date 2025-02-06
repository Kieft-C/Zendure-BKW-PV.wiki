### MPTT Tracker - Modulauswahl & Ausrichtungen

//Infos folgen

### **Akku / BMS / SoC**
[surfer1264](https://github.com/surfer1264)
bereits sehr gute Erläuterungen zu den Zendure Akkus (LiFePo4) geschrieben:
- [Lademanagement und Kalibrierung](https://github.com/surfer1264/Zendure-Stuff/wiki/Lademanagement-und-Kalibrierung)
- [Allgemeines zu LiFePO Akkus](https://github.com/surfer1264/Zendure-Stuff/wiki/Der-AB2000)
- [Winterbetrieb](https://github.com/surfer1264/Zendure-Stuff/wiki/Winterbetrieb)
- [Erfahrungsbericht 30.11.2024](https://github.com/surfer1264/Zendure-Stuff/wiki/Erfahrungsbericht-30.11.2024)

externer Link zu Test von Zendure Akku's
- [Zendure AB2000 Akku im Test – beheizbarer Akku für den Winterbetrieb Quelle: https://www.smartzone.de/zendure-ab2000-akku-test/](https://www.smartzone.de/zendure-ab2000-akku-test/)
- [LiFePO4-Spannungsdiagramm: Ein umfassender Leitfaden ](https://www.vatrerpower.com/de-de/blogs/news/lifepo4-voltage-chart-a-comprehensive-guide?srsltid=AfmBOooBK2GyR6zGrwyXU7kgwF149K2jQ2Oc0kMagV7JPyH8dYJtsclC)

Ich empfehle jedem, der "Probleme" bzw. Fragen hat, dies durchzulesen, es hilft zum Grundverständnis,
wie LiFePo4 Akku's funktionieren bzw. behandelt & überwacht werden sollten für eine lange Zukunft.

Fehlen tut in der Betrachtung von "surfer1264" die neuen Funktionen bzw. Produkte "[HYPER2000](https://www.zendure.de/products/hyper-2000?_gl=1*1yn7s2z*_up*MQ..*_gs*MQ..&gclid=EAIaIQobChMI5IvR5OaviwMV6kpBAh2ItxZdEAAYASAAEgJcwfD_BwE)" bzw. "[ACE1500](https://www.zendure.de/products/ace-1500?_gl=1*q0ypmq*_up*MQ..*_gs*MQ..&gclid=EAIaIQobChMI5IvR5OaviwMV6kpBAh2ItxZdEAAYASAAEgJcwfD_BwE)".
Beide Produkte ermöglichen ua. ein Laden über das Netz (AC).

Zendure hat interpretiert zwei Erfahrungsschritte in den letzten Jahren gemacht:
1. wurde festgestellt, dass die 1.Generation ohne Heizung (AB1000) in Europa mit den Temperaturen Probleme bekommen kann und durch zu lange Kältephasen nicht geladen werden konnte. So ist die Entladung vorran geschritten und es kam zur ungewollten Tiefentladung und man konnte nichts dagegen tun. -> Resultat AB2000 und ganz neu AB1000S (bzw. AB2000S) welche eine Heizung bekommen haben.

2. die Heizung allein bringt keine stetige Sicherheit und der Drift vom nicht ausgreiften BMS führt trotzdessen zur ungewollten Tiefentladung.
Der Zendure (AllinOne Speicher) AIO2400 ist leider wohl stark betroffen in dem Winter 2024/2025.
Der Speicher besitzt ebenfalls eine Heizung, aber durch mangelende Ladung durch PV-Strom und fehlende Ladungfunktion via Netz (AC) ist binnen Wochen die Zellen im Akku immer weiter abgedriftet. Es wurde die min. Zell-Entladespannung unterschritten und das BMS hat den Akku "geschlossen".
Sodass selbst bei eingehender PV-Leistung oder dem zusätzlich erwerbaren Ladegerät es nicht mehr zu retten ist. Ein Totalausfall, leider.

**_(!) Tiefentladene LiFePo4 Akkus sollte man NIE laienhaft versuchen zu laden, da sich bei der Tiefentladung die Zellchemie auflöst. Diese kann ggf. sich wieder fangen beim "beleben" aber die Gefahr ist groß das er unkontrolliert heiß wird und sich aufbläht. (!)_**

3. Durch die AC-Ladefunktion vom Hyper & Ace erfolgt bei erreichen der min. Zell-Entladespannung eine "Safety-Ladung".
Diese AC-Safetyladung erfolgt unabhängig von dem vorherigen Modi / Einstellungen und hat nichts mit der Akku-Kalibirierung zu tun.
Er lädt den Akku auf die zuletzt persönlich gewählten eingestellten untere SoC Grenze. (Standardmäßig bei 10%).
Dies bedeutet, wenn man die SoC Grenze auf 35% setzt und lange die 100% nicht erreicht hat, der Akku abgedriftet und die Ladestandsanzeige nicht mehr korrekt stimmt, lädt er soviel Leistung in den Akku, bis die errechneten 35% Ladung wieder hergestellt sind.

------------
### Homeassistant
- MQTT Sensorwerte, welche "hängen" geblieben sind "nullen"

[https://github.com/Kieft-C/Zendure-BKW-PV/wiki/Homeassistant-%E2%80%90-MQTT-Sensoren-%22nullen%22](https://github.com/Kieft-C/Zendure-BKW-PV/wiki/Homeassistant-%E2%80%90-MQTT-Sensoren-%22nullen%22)