Welcher Kunde bestellte welche Artikel, wie viele Stück und wann sollen diese wohin geliefert werden? <br>
Zu Beginn werden Auftragsdaten und -Mengen benötigt, anhand welcher ein Überblick der aktuellen Situation möglich ist. <br>

Diese Auftragsdaten holen wir uns bequem über das SCM Tool. <br>
Zunächst wechseln wir per Klick zum Tab "Data". <br>

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/41e2a585-b6c5-4aa2-ac27-36ae301fd763)
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/75cbe902-7e72-49e7-8e90-65808542fadf)


In diesem Tab werden hauptsächlich Daten aus SAP in die Tool-Excel kopiert um mit diesen arbeiten zu können. <br>

Um eine Datenabfrage zu starten, muss der kleine runde RadioButton links vom jeweiligen Button markiert sein. Siehe Bild unten. Ist das der Fall startet ein Klick auf den eckigen Button die SAP Abfrage. Siehe linkes Bild unten, Radiobutton links ist markiert und Open Orders kann mit einem Klick gestartet werden.

Als Beispiel möchten wir die In Packing Liste "SHARP DE Alle" ziehen. In der Ausgangsposition ist der RadioButton, links neben dem Button "Open Orders" selektiert. <br><br>
Um die In Packing Suche zu starten, muss aber der RadioButton jeweils neben dem Button markiert sein, zu welchem die Suche gestartet werden soll. <br>

Mit einem Klick auf In Packing, wurde der RadioButton links von In Packing selektiert. Wird Button In Packing ein weiteres mal gedrückt, startet die SAP Abfrage zu In Packing.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/aed4d1e4-6c5d-42ed-abe5-f898e96de3f4) 
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/d7c0de1e-3c6d-40c9-8024-ebe3e8edab68)

> [!IMPORTANT]  
> Merke.: 1. Klick ändert den selektierten RadioButton, 2. Klick startet das Makro

Der Sinn dieser RadioButtons links ist, dass sie den Inhalt des DropDown Menüs ändern. <br>
Im DropDown kann genauer ausgewählt werden, für welche Marke und Zeitraum die Abfrage durchgeführt werden soll. Es gibt unterschiedliche Parameter für Open Orders, In Packing, Fakturadaten, StockList usw.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/4070e610-fa3f-4ec6-b0e0-d6e429937f21)

Das tatsächliche Makro um die Daten aus SAP zu holen wird ausgelöst, indem auf den Button geklickt wird, bei welchem der runde Radiobutton bereits selektiert ist.

<br>

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM-Tool-%E2%80%90-Main-Menu)

<br>


