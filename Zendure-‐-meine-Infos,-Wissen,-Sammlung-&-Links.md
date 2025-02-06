### MPTT Tracker - Modulauswahl & Ausrichtungen

Die technischen Angaben bei Solarmodulen sind für verschiedene Betrachtungspunkte und können nicht durchmischt werden.
1. Die "STC" Leistung is die Angabe welche im Idealzustand erreicht wird, bei perfekten Winkel, Bescheinung, Temperatur etc. - dies erreicht man selten bis nie in unseren Breiten.
2. Die "NOCT" Leistung ist realistischer, ich nehme mir aber, um safe zu sein meist die Mitte von NOCT&STC Angaben.

 Das Testen unter festgelegten Idealbedingungen, STC,
 und das Testen unter festgelegten Normalbedingungen, NOCT.

![The-difference-between-STC-and-NOCT-in-photovoltaic-modules](https://github.com/user-attachments/assets/c7de4d25-31f8-421a-a18d-d78ce1b7c80d)
Die Solareinstrahlung an einem Sommertag in Mitteleuropa beträgt rund 700 W/m2.


<!--EndFragment-->
</body>
</html>


Die Leerlaufspannung Voc ist die Spannung welche max. erreicht wird, aber durch geringe Temperaturen erhöht wird.
Die Leerlaufspannung ist so hoch, wenn noch keine Sonne direkt das Panel trifft. Also es noch nicht arbeitet (Klemmspannung) aber schon gern "loslegen" würde.
Dementsprechend liegt eine Spannung schon an.
Deine 435 Module haben ein Voc bei STC von 51,8V
mit Temperatur Koeffizient -0,24%/K heißt das bei 0°C.
STC geht von 25°C aus, heißt -0,24% * -25K) = 6% on top.
Voc bei 0°C = ~54,91V, da der HUB2000 eine Spannung von 60V abkann, ist hier alles gut.
Wenn du die Module parallel verschaltest, was ja eh nur sinnig wäre.
Damit ist die Spannung abgehakt.
Nun zum Strom:
Der max. Strom fließt ebenfalls nur wenn die Idealzustände im NOCT und STC erreicht sind.
Sobald du einen nicht perfekten Winkel & Ausrichtung lokal hättest, muss man es runter skalieren.
Dies lässt sich nicht gut berechnen mit einfachen mitteln.
Der HUB2000 verarbeitet bis zu 26A und diese sind ja extrem variabel von früh bis spät.
Daher ist es anzuraten Module auch in Ost/Süd/West aufzuteilen, dass nicht gleich beschienen werden.
Sodass der MPPT je nach Ausrichtung & Uhrzeit immer gut "bedient" wird.
Da es bifiziale Module sind, ist der strom immer höher als die NOCT Angabe, aber auch nicht so hoch wie bei der STC +10% Angabe. Daher wäre hier meine goldene Mitte die STC Angabe selbst. Heißt 10,64A bekommst du an Isc raus bzw. Arbeitsstrom Impp 9,99A.
Diese Werte erreicht man def. aber NUR wenn du 12/13 Uhr die Module genau gen Süden & Winkel zur Sonne ausgerichtet hast.
Und jetzt musst du lokal erstmal deine Ausrichtung zur Peak Zeit bewerten und durchgehen ob Sie im Sommer deutlich massiver sein wird. Und dann rausfinden ob du diese idealwerte pro Modul bekommst.
WEnn nicht und du eher sogar eine Aufteilung nur ansatzweise durchführen kannst, würde ich ohne mit der Wimper zu zucken 3x Module pro MPPT anschließen.
Sodass selbst wenn von 10,64A x 3 = 31,92A theoretisch erreicht werden würden, aber nie wirklich mehr als 2 Panels "gut" ausgerichtet sind, es auch nicht mehr als die ~20A geben kann, dafür aber über den gesamten Tag rel. stabil. Sodass man sogar eher sagen kann.
Wenn es dein Platz zulässt, könntest du 4x pro MPPT machen.
Zwei gen Ost und Zwei gen West die unterschiedlich angewinkelt sind zur Sonne.
Man kann da ne Menge raus holen.
Aber die meisten haben stumpf ein Hausdach im Kopf, wo alles plan nebeneinander liegt und die Peak Leistung Nie erreicht wird weil die Ausrichtung & Winkel nicht stimmen zur Sonne. Und dies kompensieren Sie einfach durch Quantität.
Hoffe du hast nun ein mehr Gefühl und verstehst, dass die Frage nicht so easy gestellt werden kann.
Du schreibst zwar Süd-Ost Ausrichtung.
Aber vielleicht ist diese ja nicht voll plan gleichmäßig und du kannst es zu deinem Vorteil ausnutzen.
Generell überdimensioniert man seine PV Anlage, damit dann am Ende immer eine gute "über den Tag" leistung bekommt, da der MPPT nur das nimmt was er verarbeiten kann, er kann nicht wirklich überlastet werden.
Und dann solltest du mit dem MPPT Strom immer sehr hoch an der Kotzgrenze sein, regelt dieser es auf die maximale Leistung eh noch runter, als zweiten Schutz.
Also angenommen du hast deine 54,91V * 26A ausgereizt, durch 3x Module, die alle beschienen werden und ausgenutzt wird, wären dies 1.497,66 W,
Der Hub lässt aber maximal 1200W zu:
Dies ist wie eine doppelte Sicherheit.
Weil man elektrotechnisch die Leistung immer aus zwei Werten bekommt. Spannung und Strom.
Wenn der Strom hoch ist, wird die Spannung gering sein.
1200W zb.: 2x 20A Module wäre die Spannung =
1200 / 40A = 30V, dies geht aber nicht, da der MPPT max. 26A verarbeiten kann.
Sodass die Rechnung richtig wäre: 30V * 26A = 780W anstelle 1200W.
Und daher ist eine hohe Spannung relevant, damit der Strom gering ist und dann die Gesamtleistungs beschränkung greift, bevor der MPPT Strom regler es runter cuttet.
Deswegen kann man mit "falschen" Modulen auch alles anschließen und ggf. nie die Werte erreichen die man glaubt gekauft zu haben.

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