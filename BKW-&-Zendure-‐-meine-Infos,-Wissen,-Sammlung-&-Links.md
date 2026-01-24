vorab: Kurzglossar Solarmodul-Daten

Nennleistung (P<sub>max</sub>)<br>
Maximale elektrische Leistung des Moduls unter Standard-Testbedingungen (STC), angegeben in Watt peak (Wp).

Watt peak (Wp)<br>
Maßeinheit für die Spitzenleistung eines Solarmoduls unter STC.

Standard-Testbedingungen (STC)<br>
Referenzbedingungen für Leistungsangaben:
1.000 W/m² Einstrahlung, 25 °C Zelltemperatur, AM 1.5 Spektrum.

NOCT (Nominal Operating Cell Temperature)<br>
Typische Zelltemperatur im realen Betrieb bei 800 W/m² Einstrahlung und 20 °C Umgebungstemperatur.

Arbeitspunktspannung (V<sub>mpp</sub>)<br>
Spannung am Maximum Power Point (MPP), bei der das Modul seine höchste Leistung abgibt.

Arbeitspunktstrom (I<sub>mpp</sub>)<br>
Strom am Maximum Power Point.

Leerlaufspannung (V<sub>oc</sub>)<br>
Spannung des Moduls ohne angeschlossene Last (kein Stromfluss) bzw. kurz vor Beginn der Arbeit des MPPTs.

Kurzschlussstrom (I<sub>sc</sub>)<br>
Strom, der fließt, wenn die Modulklemmen kurzgeschlossen sind (Spannung = 0).

Maximum Power Point (MPP)<br>
Der optimale Betriebspunkt eines Moduls, bei dem Leistung = Spannung × Strom maximal ist.

MPPT (Maximum Power Point Tracking)<br>
Verfahren in Wechselrichtern oder Ladereglern zur kontinuierlichen Nachführung des Maximum Power Points (MPP) eines Solarmoduls oder Strings.  
MPPT passt Spannung und Strom dynamisch an wechselnde Einstrahlungs- und Temperaturbedingungen an, um die maximale Leistung zu erzielen.

Wirkungsgrad (%)<br>
Verhältnis zwischen abgegebener elektrischer Leistung und eingestrahlter Sonnenenergie auf die Modulfläche.

Temperaturkoeffizient (P/V/I)<br>
Gibt an, wie stark sich Leistung, Spannung oder Strom bei steigender Temperatur verändern (meist in %/°C).

Modultyp<br>
Art der Solarzellen, z. B. monokristallin, polykristallin oder Dünnschicht.

Toleranz (%)<br>
Abweichung der tatsächlichen Modulleistung von der angegebenen Nennleistung.

Systemspannung (max.)<br>
Maximal zulässige Spannung des Moduls im PV-System (z. B. 1.000 V oder 1.500 V).

Leistungsdegradation<br>
Jährlicher Leistungsabfall des Moduls über die Lebensdauer.

---
### MPTT Tracker - Modulauswahl & Ausrichtungen
Die technischen Angaben bei Solarmodulen sind für verschiedene Betrachtungspunkte und können nicht durchmischt werden.
1. Die "STC" Leistung is die Angabe welche im Idealzustand erreicht wird, bei perfekten Winkel, Bescheinung, Temperatur etc. - dies erreicht man selten bis nie in unseren Breiten.
2. Die "NOCT" Leistung ist realistischer, ich nehme mir aber, um safe zu sein meist die Mitte bei manchen Werten von den NOCT & STC Angaben.

 Das Testen unter festgelegten Idealbedingungen, STC,
 und das Testen unter festgelegten Normalbedingungen, NOCT.

![The-difference-between-STC-and-NOCT-in-photovoltaic-modules](https://github.com/user-attachments/assets/c7de4d25-31f8-421a-a18d-d78ce1b7c80d)

[Bildnachweis:](https://mjkpower.com/the-difference-between-stc-and-noct-in-photovoltaic-modules/)
Die Solareinstrahlung an einem Sommertag in Mitteleuropa beträgt rund 700 W/m2.

Ich nehme für die weitere Betrachtung ein existierendes Beispielmodul:

Solarmodul 435Wp Trina Solar Vertex S+ TSM-NEG9RC.27 Doppelglas

![475102400_29188068004125510_7729565483658516775_n](https://github.com/user-attachments/assets/ac6413bf-ef01-457b-953b-7bff1697910c)

Die Leerlaufspannung Uoc oder Voc ist die Spannung welche max. erreicht werden sollte, aber durch geringe Außentemperaturen erhöht wird.
Die Leerlaufspannung ist die höchste Spannung und liegt an, wenn noch keine Sonne direkt das Panel trifft.
Es "arbeitet" dann noch nicht, aber schon gern "loslegen" würde.
Dementsprechend liegt eine Spannung schon an, selbst wenn das PV-Modul noch nicht arbeitet.

Sobald Sonne auf das Modul trifft, reduziert sich die Spannung und wird zur Klemmspannung.
bzw. Spannung in Mpp als Umpp.
Klemmspannung genannt, weil die Leistung "angeklemmt" ist.

Exkurs:
Dies ist das selbe Prinzip wie bei Akkus, "in Benutzung" ist die Klemmspannung kleiner.
Je nachdem wie hoch der abgerufene Strom ist um die Leistung herzustellen, umso stärker bricht die Spannung ein.
Wenn der Akku in Ruhe ist, keine Leistung abgerufen wird, ist es die Leerlaufspannung.

Die 435er Module haben ein Voc bei STC von 51,8 V
Der Temperatur Koeffizient ist -0,24%/K. STC mit 25°C und man möchte die Spannung bei 0°C wissen, bedeutet = -0,24% * -25K = 6% on top.
Somit ist die Voc bei 0°C = ~54,91V.
Der Hyper verträgt max. 55 V und HUB1200 & 2000 max. 60 V.
Somit wäre man bei unter 0°C mit dem Hyper ggf. hier bereits an einer kritischen Spannung.

Bei Parallel Verschaltung von den Solarmodulen, was bei BKW üblich ist, ist damit die Spannung gleich und die Ströme addieren sich.

Nun zum Strom:
Der max. Strom fließt ebenfalls nur wenn die Idealzustände im NOCT und STC erreicht sind.
Sobald man einen nicht perfekten Winkel & Ausrichtung lokal hätte, muss man es runter skalieren.
Dies lässt sich nicht gut berechnen mit einfachen Mitteln.

Der HUB2000 verarbeitet bis zu 26A pro MPPT Eingang, der Hyper2000 kann 20,5A pro MPPT Eingang.
Die Ströme sind so extrem variabel und ändern sich mit jeder Sonnenstandsänderung bzw. Wetter.
Daher ist es anzuraten Module auch in Ost/Süd/West aufzuteilen, dass nicht gleich beschienen werden.
Sodass der MPPT je nach Ausrichtung & Uhrzeit immer gut "bedient" wird.

Da es bifiziale Module sind, ist der Strom immer höher als die NOCT Angabe, aber auch nicht so hoch wie bei der STC +10% Angabe.
Daher wäre hier meine goldene Mitte die STC Angabe selbst.
Heißt 10,64A bekommst du an Isc raus bzw. Arbeitsstrom Impp 9,99A.
Diese Werte erreicht man definitiv aber NUR wenn du 12/13 Uhr die Module genau gen Süden & Winkel zur Sonne ausgerichtet wären.

Man sollte lokal seine Ausrichtung zur Peak Zeit bewerten und durchgehen ob Sie im Sommer deutlich höher sein könnte.
Und dann interpretieren ob man die Idealwerte pro Modul erreichen würde.

Wenn nicht und du eher sogar eine Aufteilung nur ansatzweise durchführen kannst,
würde ich ohne mit der Wimper zu zucken 3x Module pro MPPT beim Einsatz vom HUB2000 anschließen.

Sodass selbst wenn von 10,64A x 3 = 31,92A theoretisch erreicht werden würden, aber nie wirklich mehr als 2 Panels "gut" ausgerichtet sind, es auch nicht mehr als die ~20A geben kann, dafür aber über den gesamten Tag rel. stabil.
Sodass man sogar eher sagen kann, wenn es dein Platz zulässt, könntest du 4x pro MPPT machen.
Zwei gen Ost und Zwei gen West die unterschiedlich ausgerichtet sind zur Sonne.
Man kann da so eine Menge mehr raus holen und über den Tag mehr Ertrag erhalten.

Aber die meisten haben stumpf ein Hausdach im Kopf, wo alles plan nebeneinander liegt und die Peak Leistung Nie erreicht wird weil die Ausrichtung & Winkel nicht stimmen zur Sonne. Und dies kompensieren Sie einfach durch Quantität.
Generell überdimensioniert man seine PV Anlage, damit dann am Ende immer eine gute "über den Tag" leistung bekommt,
da der MPPT nur das nimmt was er verarbeiten kann, er kann nicht wirklich überlastet werden.

Bei der Modulanzahl pro Ausrichtung/Uhrzeit sollte man mit dem MPPT Strom immer sehr hoch an der Kotzgrenze sein,
der HUB2000 regelt dieser es auf die maximale Leistung noch runter, als zweiten Schutz.

Also angenommen man hat die Werte ausgereizt mit 54,91V * 26A,
durch 3x Module, die alle beschienen werden und ausgenutzt wird, wären dies rechnerisch = 1.497,66 W,
Der Hub lässt aber maximal 1200W zu: Dies ist vermutlich eine zweite Sicherheit.

Die Leistung bekommt man immer aus zwei Werte: Spannung und Strom.
Wenn der Strom hoch ist, wird die Spannung gering sein.

Der HUB kann pro PV Eingan: 1200W wenn man jetzt 2x 20A Module annimmt wäre die Spannung = 1200 / 40A = 30V
dies geht aber nicht, da der MPPT max. 26A verarbeiten kann.
Sodass die Rechnung richtig daraus folgen würde 30V * 26A = 780 W anstelle 1200 W.

Und daher ist eine hohe ModulSpannung so relevant, damit der Strom möglichst gering ist und dann die Gesamtleistungs als 1.Grenze greift, bevor der MPPT Stromregler es runter cuttet und begrenzt obwohl das System in der Leistung mehr könnte.
Deswegen kann man mit "falschen" Modulen auch alles anschließen und ggf. nie die Werte erreichen die man glaubt gekauft zu haben.

### **Akku / BMS / SoC**
[surfer1264](https://github.com/surfer1264)
bereits sehr gute Erläuterungen zu den Zendure Akkus (LiFePo4) geschrieben:
- [Lademanagement und Kalibrierung](https://github.com/surfer1264/ZendureWiki/wiki/Lademanagement-und-Kalibrierung)
- [Allgemeines zu LiFePO Akkus](https://github.com/surfer1264/Zendure-Stuff/wiki/Der-AB2000)
- [Winterbetrieb](https://github.com/surfer1264/ZendureWiki/wiki/Winterbetrieb) + [WinterBetrieb Reloaded](https://github.com/surfer1264/ZendureWiki/wiki/Winterbetrieb-Reloaded)
- [Erfahrungsbericht 30.11.2024](https://github.com/surfer1264/ZendureWiki/wiki/Erfahrungsbericht-30.11.2024)

bzw. die Gesamtseite von Surfer12464
https://github.com/surfer1264/ZendureWiki/wiki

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