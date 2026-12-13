# Einsteigerleitfaden: Solarbetriebene Mesh-Knoten bauen

In den vergangenen zwei Jahren habe ich beim Bau von solarbetriebenen Outdoor-Knoten viel darüber gelernt, wie man Akkus möglichst energieeffizient lädt und was an unseren grauen Wintertagen hier in Schottland funktioniert und was nicht.

Zunächst die Mindestanforderungen, die ich für einen kleinen Solarknoten wie den Heltec T114, Seeed XIAO nRF oder ein RAK-Gerät empfehlen würde. (Verwendet keine ESP32-basierten Boards: Sie brauchen zu viel Strom, sodass eurem Knoten früher oder später die Energie ausgeht.)

## Solarpanel: Mindestanforderungen

| Eigenschaft | Empfehlung |
|---|---|
| Nennleistung | Absolutes Minimum: **6 W**, unabhängig von der Panelspannung |
| Paneltyp | **Monokristallin** (beste Haltbarkeit und hoher Wirkungsgrad von > 22,5 %) |
| Akkukapazität | **> 6.600 mAh bei 4,2 V** |

Bei der Panelspannung gibt es allerdings zwei unterschiedliche Ansätze: **5 V** oder **12–18 V**.

## Solarpanels mit 5-V-USB-Ausgang

Das sind Komplettlösungen mit USB-Ausgang, die direkt mit dem Knoten oder über eine Powerbank verbunden werden können. Bei manchen Anwendern funktionieren sie gut, solange das Panel für mindestens **10 W** ausgelegt ist und nach Süden eine freie, unverschattete Ausrichtung bietet.

Ich bin allerdings nicht sicher, wie effizient sie an grauen Wintertagen sind. Viele Panels werden mit 10 W beworben, obwohl sie diese Leistung offensichtlich nicht erreichen. Diese Paneltypen verwenden die integrierte Ladeschaltung des Knotens, um die Akkus auf 4,2 V zu laden. Damit bieten sie eine einfache Komplettlösung für die solare Stromversorgung.

![Solarpanel mit USB-Ausgang](bilder/image1.png)

## Solarpanels mit 12–18-V-Ausgang

Mit einem 12-V-Panel lässt sich bei schwachem Umgebungslicht mehr nutzbare Energie gewinnen. An grauen Tagen erreichen 6-V-Panels bei brauchbarer Stromstärke oft kaum 4,4 V. Da die eingebaute Ladeschaltung 5 V benötigt, können wir unter diesen Bedingungen keine nutzbare Leistung aus dem Panel beziehen.

Ein 12–18-V-Panel liefert unter denselben Bedingungen dagegen noch 6–10 V. Diese Spannung ist für einen direkten Anschluss an den Knoten zu hoch. Deshalb benötigen wir einen Spannungsregler.

Nach vielen Versuchen habe ich eine Lösung zusammengestellt, die das ganze Jahr über funktioniert und effizient sowie robust genug für abgelegene Router- oder Repeater-Knoten im Freien ist. Sie basiert auf gekapselten monokristallinen **18-V-Panels mit 6–10 W**.

![Monokristallines Solarpanel](bilder/image2.png)

Schauen wir uns kurz die Grundkomponenten an, die ein Solarknoten mit einer Panel-Ausgangsspannung von mehr als 5 V benötigt:

![Grundaufbau eines Solarknotens](bilder/image3.png)

Um an grauen Tagen möglichst viel Energie aus dem Panel herauszuholen, brauchen wir einen effizienten Laderegler. Viele Lademodule werden als **MPPT-Regler (Maximum Power Point Tracking)** angeboten. Sie passen den Strom, der dem Panel entnommen wird, automatisch an die vom Panel erzeugte Spannung an. Solche fertigen Module gibt es beispielsweise bei Amazon oder AliExpress für ungefähr **6 £**. Sie bieten eine gut funktionierende, sofort einsetzbare Lösung.

![Ladereglerplatine](bilder/image4.png)

MPPT-Regler entnehmen nur so viel Strom, wie das Panel liefern kann, ohne dass seine Spannung zu stark einbricht. Dadurch sind sie wesentlich effizienter als Lösungen mit einem festen Ladestrom.

Die oben gezeigte Platine basiert auf dem **CN3791-Laderegler-IC**. Das 12–18-V-Panel wird einfach an einen der Solareingänge angeschlossen und der Anschluss **BAT** mit der Akkuzelle beziehungsweise den Akkuzellen verbunden. Vom zweiten BAT-Anschluss auf der Reglerplatine führt die Verbindung dann zum Akku-Eingang des Knotens.

Fertig.

## Akkus

Ein normaler Knoten, also im **Client-Modus**, kann bis zu **500 mAh pro Tag** verbrauchen. Wir brauchen deshalb einen Speicher für die überschüssige Solarenergie, damit der Knoten auch nachts funktioniert.

Für einen Outdoor- oder Gartenknoten empfehle ich mindestens **6.600 mAh Akkukapazität**, beispielsweise zwei parallel geschaltete 18650-Zellen mit jeweils 3.300 mAh. Damit sollte der Energiepuffer ausreichen, um rund **10–12 extrem trübe Tage** im Dezember oder Januar zu überstehen, wenn die Tageslichtdauer am kürzesten ist.

Wenn ihr einen **Router-Knoten** baut, solltet ihr die Kapazität auf ungefähr **12.000 mAh** verdoppeln, weil der Router-Modus in der Regel deutlich mehr Energie benötigt als der Client-Modus.

Wenn ihr Li-Ion-Zellen parallel schaltet, verbindet die Pluspole jeweils über flinke **1-A- oder 2-A-Sicherungen** miteinander, falls eine Zelle ausfällt. Schaltet niemals zwei unterschiedliche Zellen parallel, beispielsweise von verschiedenen Herstellern oder mit unterschiedlicher Kapazität.

![Parallelschaltung der Akkuzellen](bilder/image5.png)

**Wichtig:** Vor dem Parallelschalten müssen alle Zellen auf dieselbe Spannung geladen sein. Unterschiedliche Zellspannungen können zu starker Erwärmung und einem Brand führen.

Verwendet für 18650-Akkus immer einen hochwertigen Batteriehalter wie den unten gezeigten. Solche Halter besitzen kräftige Messingkontakte und gewährleisten eine zuverlässige Verbindung zu den Zellpolen.

![Batteriehalter für 18650-Zellen](bilder/image6.png)

Manche verwenden lieber eine einzelne Zelle mit besonders hoher Kapazität als Energiespeicher. Diese flachen Akkuzellen sind teurer, funktionieren aber genauso gut wie mehrere 18650-Zellen.

![Flache Akkuzelle](bilder/image7.png)

Beachtet außerdem, dass Temperaturen unter **−10 °C** die Beweglichkeit der Ladungsträger in Lithium-Ionen-Zellen stark verringern. Erwartet nicht, dass euer Knoten bei deutlich niedrigeren Temperaturen zuverlässig funktioniert. Die Zellen sollten sich jedoch wieder erholen, wenn die Umgebungstemperatur steigt.

## Bauteile für ein 18-V-Stromversorgungssystem

- **Solarpanel:** [Amazon UK, B0140OO99O](https://www.amazon.co.uk/dp/B0140OO99O)
- **Laderegler:** [Amazon UK, B0CW9V7WW6](https://www.amazon.co.uk/dp/B0CW9V7WW6)

## Wetterfeste Gehäuse

Zum Schutz des Knotens vor Wind und Wetter empfehle ich ein richtig abgedichtetes Gehäuse mit **IP65 oder besser**. Solche Gehäuse gibt es bei Amazon, AliExpress oder eBay ab ungefähr **10–30 £**. Ich verwende das unten gezeigte Amazon-Modell, das in verschiedenen Größen erhältlich ist.

![Wetterfestes Elektronikgehäuse](bilder/image8.png)

[Beispielgehäuse bei Amazon UK](https://www.amazon.co.uk/dp/B0BZCQRYQ2)

Das Gehäuse muss groß genug sein für Knoten, Laderegler, Akku beziehungsweise Akkuhalter und sämtliche Kabel.

Normalerweise müsst ihr zwei Löcher bohren: eines an der Unterseite für das Stromkabel vom Solarpanel und eines oben für den Antennenanschluss.

Die untere Öffnung sollte mit einer festziehbaren **Kabelverschraubung** abgedichtet werden. Für den Antennenanschluss oben benötigt ihr je nach Antennentyp ein kurzes **IPEX-auf-SMA-K-Kabel** oder ein **IPEX-auf-N-Kabel**.

| IPEX auf SMA | IPEX auf N |
|---|---|
| ![IPEX-SMA-Adapterkabel](bilder/image9.png) | ![IPEX-N-Adapterkabel](bilder/image10.png) |

Nach dem Einbau und Festziehen des Antennenanschlusses könnt ihr die Kontaktstelle zwischen Stecker und Gehäuse vorsichtig mit etwas Dichtmittel abdichten, eventuell sogar mit Epoxidharz. Achtet darauf, dass nichts auf die funktionalen Teile des Steckers gelangt, insbesondere nicht auf Gewinde oder innere Kontakte. So entsteht eine gute wasserdichte Abdichtung.

## Knoten im Vergleich: RAK, Heltec und Seeed XIAO

RAK-Geräte verbrauchen im Allgemeinen weniger Strom als Heltec-Geräte. Allerdings liegen der **Heltec T114 V2** und der **Seeed XIAO in der nRF-Version** beim Stromverbrauch nicht allzu weit dahinter. Alle drei sind deshalb eine gute Grundlage für einen Solarknoten.

Beim Energieverbrauch hat **MeshCore** einen Vorteil: Das Protokoll sendet Datenpakete seltener als **Meshtastic** und arbeitet dadurch energieeffizienter. Es ist also möglich, dass Knoten mit MeshCore weniger Solarleistung benötigen.

## Den richtigen Standort auswählen

Auf unserem Breitengrad zieht die Sonne überwiegend über den südlichen Himmel. Deshalb braucht ihr einen Standort mit möglichst freier Sicht nach Süden.

Aus funktechnischer Sicht sollte der Knoten möglichst hoch angebracht werden. Ein höherer Standort verbessert oft zugleich die Chance auf eine gute Südausrichtung mit ausreichend Sonnenlicht.

Vermeidet nach Norden ausgerichtete Hänge. Dort kann es im Winter schwierig werden, genügend Licht aus südlicher Richtung einzufangen.

Wenn ihr den Knoten an einem Baum oder Pfosten befestigt, eignen sich breite, kräftige Kabelbinder. Sie sind günstig, halten zuverlässig und beschädigen den Baum nicht allzu stark. Außerdem gibt es sie in verschiedenen Farben passend zu Rinde oder Anstrich.

Wenn ihr einen **unauffälligen („Stealth“-)Knoten** baut, also einen, der dort eigentlich nicht stehen soll, könnt ihr Gehäuse und Antenne so lackieren, dass sie besser mit der Umgebung verschmelzen. Fast alle zentralen Mesh-Router in Schottland sind solche versteckten Knoten, mit einer Ausnahme: **FLYN**, der sich ganz offen vor aller Augen versteckt!

## Solarpanel richtig ausrichten

Verwendet die Kompassfunktion eures Smartphones, um das Panel nach Süden auszurichten. Achtet darauf, dass der Blick zum Himmel beziehungsweise in Richtung der Sonne vom gewählten Standort möglichst wenig verdeckt ist.

Für unseren Breitengrad sollte die **vertikale Neigung ungefähr 25°** betragen. Richtet die Panelfläche zunächst zum Horizont aus und kippt dann die Oberkante um etwa **25–30° nach hinten**. Damit ist die Ausrichtung im Wesentlichen erledigt.

## Fernverwaltung

Wenn euer Solarknoten eigenständig arbeitet und nicht über WLAN oder Bluetooth verbunden ist, solltet ihr unbedingt die **Fernverwaltung** einrichten.

Damit könnt ihr euch über das Mesh mit dem Knoten verbinden und bei Bedarf Einstellungen ändern. Wie das geht, steht auf den Websites von Meshtastic beziehungsweise MeshCore.

## Solarknoten mit WLAN

Wenn ihr einen Solarknoten mit WLAN bauen möchtet, müsst ihr sowohl die Leistung des Solarpanels als auch die Akkukapazität deutlich erhöhen. Der Stromverbrauch liegt ungefähr beim **Drei- bis Fünffachen** eines normalen Knotens.

Als Faustregel würde ich ein **15–20-W-Solarpanel** und eine Akkukapazität von **mindestens 15.000 mAh** als Ausgangspunkt empfehlen.

*Diese Schätzung basiert auf dem Stromverbrauch eines Heltec V3.*

---
![Profile views](https://hits.sh/github.com/gh4chris/Off_grid-Solar-Nodes.svg?style=flat-square&label=Profile%20Views&color=green)   
![Profile views](https://hits.sh/github.com/gh4chris/Off_grid-Solar-Nodes.svg?style=plastic&view=today-total)
