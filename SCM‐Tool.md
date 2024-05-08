Das **SCM Tool** basiert auf VBA Code und automatisiert Arbeitsabläufe zwischen SAP Transaktionen und Excel. <br>
Es bietet viele Funktionen, welche die täglichen Arbeitsabläufe erleichtern.

Nachfolgend werden einige davon vorgestellt, welche die meisten SCM Kollegen nützlich finden könnten. <br>
Diese Liste ist ein kleiner Auszug der tatsächlich verfügbaren Makros im SCM Tool.

### Einrichtung

+ [Skriptunterstützung](https://github.com/adakordev/SCM-Tool/wiki/Einrichtung-%E2%80%90-Skriptunterst%C3%BCtzung) <br/>
+ [Layouts](https://github.com/adakordev/SCM-Tool/wiki/Einrichtung-%E2%80%90-Layouts)

### Menü - Toolnutzung 

+ [Open Orders ‐ Liste mit Aufträgen aus SAP ziehen](https://github.com/adakordev/SCM-Tool/wiki/Open-Orders-%E2%80%90-Liste-mit-Auftr%C3%A4gen-aus-SAP-ziehen)
+ [StockCheck ‐ Bestandsprüfung der Open Orders Liste](https://github.com/adakordev/SCM-Tool/wiki/StockCheck-%E2%80%90-Bestandspr%C3%BCfung)<br/>
+ [Lieferdatum der Auftragspositionen ändern](https://github.com/adakordev/SCM-Tool/wiki/Lieferdatum-bei-Auftragspositionen-%C3%A4ndern)
+ [VL10A ‐ Aufträge beliefern](https://github.com/adakordev/SCM-Tool/wiki/VL10A-%E2%80%90-Auftr%C3%A4ge-beliefern)<br/>
+ [Haftbarhaltung ‐ nach erfolgtem Transportschaden](https://github.com/adakordev/SCM-Tool/wiki/Haftbarhaltung-%E2%80%90-nach-erfolgtem-Transportschaden)

### Open Orders

Welcher Kunde bestellte welche Artikel, wie viele Stück und wann sollen diese wohin geliefert werden? <br>
Zu Beginn werden Auftragsdaten und -Mengen benötigt, anhand welcher ein Überblick der aktuellen Situation möglich ist. <br>

Diese Auftragsdaten holen wir uns bequem über das SCM Tool. <br>
Zunächst wechseln wir per Klick zum Tab "Data". <br>

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/41e2a585-b6c5-4aa2-ac27-36ae301fd763)
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/75cbe902-7e72-49e7-8e90-65808542fadf)


In diesem Tab werden hauptsächlich Daten aus SAP in die Tool-Excel kopiert um mit diesen arbeiten zu können. <br>

Um eine Datenabfrage zu starten, muss der kleine runde RadioButton links vom jeweiligen Button markiert sein. Ist das der Fall startet ein Klick auf den eckigen Button die SAP Abfrage. Siehe linkes Bild unten, Radiobutton links ist markiert und Open Orders kann mit einem Klick gestartet werden.

Als Beispiel möchten wir die In Packing Liste "SHARP DE Alle" ziehen. In der Ausgangsposition ist der RadioButton, links neben dem Button "Open Orders" selektiert. <br><br>
Um die In Packing Suche zu starten, muss aber der RadioButton jeweils neben dem Button markiert sein, zu welchem die Suche gestartet werden soll. <br>

Mit einem Klick auf In Packing, wurde der RadioButton links von In Packing selektiert. Wird Button In Packing ein weiteres mal gedrückt, startet die SAP Abfrage zu In Packing.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/aed4d1e4-6c5d-42ed-abe5-f898e96de3f4) 
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/d7c0de1e-3c6d-40c9-8024-ebe3e8edab68)

> [!IMPORTANT]  
> Merke.: Erster Klick ändert den selektierten RadioButton, zweiter Klick startet das Makro.

Der Sinn dieser RadioButtons links ist, dass sie den Inhalt des DropDown Menüs ändern. <br>
Im DropDown kann genauer ausgewählt werden, für welche Marke und Zeitraum die Abfrage durchgeführt werden soll. <br>
Es gibt unterschiedliche Parameter für Open Orders, In Packing, Fakturadaten, StockList usw.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/4070e610-fa3f-4ec6-b0e0-d6e429937f21)

Das tatsächliche Makro um die Daten aus SAP zu holen wird ausgelöst, indem auf den Button geklickt wird, bei welchem der runde Radiobutton bereits selektiert ist.

<br>

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM-Tool-%E2%80%90-Main-Menu)

<br>

### StockCheck


Nachdem eine Open Orders Liste gezogen wurde, möchten wir in Erfahrung bringen, welche Artikel dieser AuftragsListe auf Lager und somit lieferbar sind sowie welche nicht. Mit Hilfe des Tools können wir alle Artikel der Liste sehr schnell auf Verfügbarkeit in einem bestimmten Lager prüfen.
<br><br>

In diesem Beispiel wurde eine **O**pen **O**rders Liste für VESTEL White gezogen.
<br>

Wird auf den **${\color{yellow}DropDown}$** Button gedrückt, werden alle Läger aufgelistet, welche sich in der gezogenen OO *(Open Orders)* Liste befinden. Wir wählen mit einem Klick in diesem Beispiel 1400 / 1000 aus. (1400 = Lager / 1000 = Werk)
Oder ein anderes Lager aus der Liste. <br><br>
Es ist auch möglich ein anderes Lager per Hand für die Suche einzufügen, solange folgende Syntax beachtet wird.: <br>
"#### / ####"

 
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/9a775bd0-575b-41c7-a3e2-6a97b5c2f0c0)


Der StockCheck wird mit einem Klick auf den Button **Stock** gestartet.

 
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/cf448e17-f630-45a6-9fcb-6813c05320a6)



Nach ein paar Sekunden stellen wir fest, dass sich die Spalten „L“ und „M“ verändert haben. <br><br>

In Zelle „L1“ sehen wir „1400“. Das bedeutet, dass die in Spalte „L“ aufgeführten Mengen auf Lager 1400 frei verfügbar sind. *(für den jeweiligen Artikel in der jeweiligen Zeile)* Die Zellen in Spalte "L" sind nach einem StockCheck stets grau. Es ist lediglich eine kleine visuelle Bestätigung, dass ein StockCheck stattfand.

In Spalte M sehen wir den gesamten Bedarf am jeweiligen Artikel der Zeile, der gesamten Liste. In Zelle „G846“ sehen wir Artikel 10785691.
Würden wir die Spalte „G“ nach diesem Artikel 10785691 filtern und die bestellten Mengen aus Spalte „K“ zusammenzählen, würden wir auf 192 Stück kommen. <br><br>

Diesen Wert 192 Stück liefert das Makro bereits in Spalte „M“ für jeden Artikel der jeweiligen Zeile, sodass wir wissen, wie viel Gesamtmenge des Artikels in der gesamten AuftragsListe benötigt werden.

Sollte der Bestand für einen Artikel in Spalte „L“ geringer sein als der Bedarf in Spalte „M“ bedeutet das, dass nicht alle Positionen der AuftragsListe ausgeliefert werden können. Wenn insgesamt der Bedarf höher ist, als die vorhandene Menge, wird die Zelle mit der Bedarfsmenge in Spalte „M“ rot markiert.
<br><br>
Natürlich können Positionen trotzdem ausgeliefert werden, solange der Bestand reicht. Es ist nur auf einen Blick ersichtlich, dass abgewägt werden muss, welche Positionen beliefert werden sollen und welche leer ausgehen.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/d83fa0ac-def3-41b5-831e-0406dc5bdc70)


Liefert ihr nun zum Beispiel Positionen aus, beachtet bitte, dass sich in diesem Fall natürlich die auf Lager verfügbaren Mengen und die Bedarfsmengen geändert haben. <br>
Das wird dann sichtbar, wenn ihr nochmals einen StockCheck laufen lässt.


[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM-Tool-%E2%80%90-Main-Menu)
***

