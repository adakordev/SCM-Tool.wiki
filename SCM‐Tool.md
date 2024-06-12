Das **SCM Tool** basiert auf VBA Code und automatisiert Arbeitsabläufe zwischen SAP Transaktionen und Excel. <br>
Es bietet viele Funktionen, welche die täglichen Arbeitsabläufe erleichtern.  <br><br>
Vor der ersten Nutzung müssen einige Vorbereitungen getroffen werden.

### Einrichtung

+ [Skriptunterstützung](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#skriptunterst%C3%BCtzung) <br/>
+ [Layouts](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#layouts)

<br>

Nachfolgend werden einige Funktionen vorgestellt, welche die meisten SCM Kollegen nützlich finden könnten. <br>
Diese Liste ist ein kleiner Auszug der tatsächlich verfügbaren Makros im SCM Tool und soll den Einstieg erleichtern.

<br>

## Main Menu 

+ [Open Orders ‐ Liste mit Aufträgen aus SAP ziehen](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#open-orders)
+ [StockCheck ‐ Bestandsprüfung der Open Orders Liste](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#stockcheck)<br/>
+ [Lieferdatum der Auftragspositionen ändern](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#lieferdatum)
+ [VL10A ‐ Aufträge beliefern](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#vl10a)<br/>
+ [Haftbarhaltung ‐ nach erfolgtem Transportschaden](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#haftbarhaltung)

+ [Open Orders ‐ Brand und Lager](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#open-orders---nach-brand-und-lager)



***
<br>

### Skriptunterstützung


Bei neuen Nutzern muss eine SAP Meldung ausgeschaltet werden, welche jedes Mal unnötigerweise aufploppt, wenn ein Makro gestartet wird.

Zunächst den Button ganz rechts mit den Zahnrädern/ Einstellungen drücken. Auch wenn es bei euch ggf. anders aussieht, z.B. ein Button der rot, grün, blau ist, es ist der Button ganz rechts in der Leiste.

Den ersten Eintrag Optionen wählen.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/fa7fe1b8-9da0-462f-929c-b924336be0cb)

Neues Fenster öffnet sich:

Barrierefreiheit & Skripting
Skriptunterstützung
Die Häkchen setzen, wie im nachfolgenden Bild zu sehen.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/af819466-46b0-4645-ae1d-3ba3c17cebbe)

Danach und im gleichen Fenster 1. Übernehmen und 2. OK

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/0404660f-7358-4725-8d36-f9729511004a)

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#main-menu)


***
<br>

### Layouts


Damit die Makros richtig funktionieren müssen in einigen relevanten SAP Transaktionen die Layouts angepasst werden. <br><br>
Die neuen Kollegen befragen Bitte einen Kollegen dazu und bitten kurz um Hilfe.

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#main-menu)


***
<br>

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

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#main-menu)


***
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

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#main-menu)


***
<br>

### Lieferdatum


Sollen mehrere Aufträge zusammen versendet werden, aber das Lieferdatum ist noch unterschiedlich, kann das Datum per SCM Tool für entsprechende Positionen angeglichen werden. Siehe das Drop Down Menü bei Multi.


![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/f50390af-c123-4329-a63f-d292bac4180b)

<br>

**Unterschied Lieferdatum Single / Lieferdatum All:**

+ Lieferdatum Single:

In Spalte „J“ wird das LieferDatum in der Excel Datei einfach in das gewünschte Datum verändert, hier als Beispiel von 29.03.2024 auf 01.05.2024. (Zelle J63 +J64)

Selektiere die entsprechenden Zellen in der Spalte „A“, bei welchen das Lieferdatum angepasst werden soll.

Wähle im DropDown Lieferdatum Single aus und drücke den Button „Multi“. Das Datum wird Positionsbasiert geändert, also nur die Positionen im SAP Auftrag, welche du in der Excel selektiert hast. Nicht alle Positionen im SAP Auftrag.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/23e55e9a-5ce6-4ea6-9a36-8a2c55e88db3)

Hält man Taste "STRG" gedrückt ist es möglich mehrere Zellen zu selektieren, auch welche nicht direkt untereinander aufgeführt sind. Beispiel "A62" und "A65"

<br><br>

+ Liederdatum All:

In diesem Fall müssen keine Aufträge/ Zellen markiert werden. Es werden ALLE Positionen der aktuellen Excel Liste im SAP auf das Datum geändert, welches zur jeweiligen Position in Excel Spalte „J“ zu finden ist. (Wenn ich Lieferdatum All genutzt habe, dann meistens, wenn ich zuvor per Tool gefiltert habe. Siehe Button Filter.)

<br><br>
Übrigens, nach LieferDatum Single könnte ihr einen Auftrag in Spalte „A“ markieren und dann auf Order drücken.

Auf diesem Weg gelangt ihr sofort in den SAP Auftrag. (oder Delivery, solltet ihr eine Lieferscheinliste/ In Packing offen haben.)

Selektiert ihr ein Material in Spalte „G“ und drückt MD04, MMBE, oder MM03, öffnet sich diese Transaktion für den jeweiligen Artikel, usw.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/f448876b-2054-47b2-a06f-9705cb71ae98)

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#main-menu)


***
<br>

### VL10A


Mit dem Button VL10A besteht die Möglichkeit Aufträge direkt aus dem Tool zu beliefern, ohne ins SAP zu müssen.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/5afea92c-df42-44c5-89de-787b4fae1d43)

Es werden einfach einfach die entsprechenden Zellen mit Auftragsnummern in der Spalte „A“ auf Tabellenblatt AuftragsListe selektiert und im Anschluss VL10A gedrückt.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/0bb8d90e-dc56-40ed-9929-200d55de0afa)

Wichtig ist zu beachten, dass die selektierten Positionen alle das gleiche Lieferdatum aufweisen müssen, damit alle selektierten Aufträge mitgenommen werden.

Es können entweder nur 1 Auftrag selektiert und per Button VL10A werden, oder viele. Es wurden auch schon weit über 50 Aufträge selektiert und per VL10A Makro versendet, etc.

Ein weiteres Beispiel zum Verständnis:

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/5264544c-0469-491f-846c-9b5cae3265b1)

Das SAP interne VL10A funktioniert Auftragsbasiert, nicht Positionsbasiert.

Wenn der Auftrag in Zelle A2 markiert und VL10A gedrückt wurde, sollte beachtet werden, dass alle Positionen des Auftrags beliefert werden. Die nicht selektierte Position in Zeile 3 wird auch beliefert, auch wenn nur Zeile 2 selektiert ist, da es sich um den gleichen Auftrag handelt. *(-> Auftragsbasiert, nicht Positionsbasiert)* <br><br>

Möchtet ihr wie oben beschrieben mehrere Aufträge zusammen versenden, aber das Lieferdatum ist noch unterschiedlich, kann das Datum per SCM Tool für entsprechende Positionen angeglichen werden. 

[Lieferdatum bei Auftragspositionen ändern](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#lieferdatum)

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#main-menu)


***
<br>

### Haftbarhaltung


Jede Lieferung birgt die Möglichkeit eines Transportschadens. <br>
Tritt dieser Fall ein muss eine Retoure in SAP erstellt werden, mit welcher eine Abholung in Auftrag gegeben wird. <br>

Der Schadensverursacher muss haftbar gehalten werden, indem eine Haftbarhaltung übersendet wird. Das SCM Tool kann eine Haftbarhaltung automatisch auf einem Kopfbogen als .docx Datei auf dem Desktop ausgeben, wenn die Nummer der entsprechenden SAP Retoure wie folgt im Tool auf dem Tab "Data" angegeben wird.


![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/2e20759d-1d13-4f88-96d6-c509271f0c75)

Im DropDown wird mit der Marke/ Brand ausgewählt, auf welchem Kopfbogen die Haftbarhaltung erstellt werden soll. <br>
Mit einem Klick auf "Haftbarhaltung" wird das Makro gestartet. Im nächsten Fenster muss der Dienstleister ausgewählt werden, der für den Transportschaden haftbar gehalten werden soll.

<br>

> [!IMPORTANT]  
> Bei Erstellung der SAP Retoure per VA01 sollte im Feld Bestellnummer der Retoure die Rechnungs-Nr. und die Lieferschein-Nr. angeben werden, denn aus diesem Feld werden die Nummern in der Haftbarhaltung hinterlegt. Dabei spielt es keine Rolle in welcher Reihenfolge/ Syntax die Nummern angegeben werden. Eine 7-stellige Nummer wird als Rechnungs-Nr. erkannt und eine 8-Stellige-Nr., welche mit einer 1 beginnt, wird als Lieferschein-Nr. erkannt. Dementsprechend kann in dieses Feld z.B. zusätzlich auch eine Bestellnummer des ursprünglichen Auftrags eingetragen werden.


![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/09febd25-83ae-4078-be5c-df309ecb4a36)
<br>
Die Lieferschein-Nr. wird im zu erstellendem Beleg als Haftbarhaltung Nr. verwendet.:
<br><br>
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/b474b248-fb43-46d4-ba62-e512d353ff4c)



<br>

> [!IMPORTANT]  
> Auch die Art der Beschädigung kann automatisch aus dem SAP Retouren-Beleg ausgelesen werden. Die Informationen, welche als Formularkopftext hinterlegt sind, werden automatisch in die Haftbarhaltung übernommen.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/2e109d99-0cfd-4f20-9b33-ae77013e4ca6)

<br>

Die neu erstellte Datei auf dem Desktop wird automatisch geöffnet um ggf. Ergänzungen durchführen zu können.


[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#main-menu)

***
<br>

### Open Orders - nach Brand und Lager

Wollte man z.B. eine Liste mit Aufträgen VESTEL White erstellen, welche nur Positionen mit Lager 1600 aufweisen, zog man bisher eine komplette VESTEL White Liste mit allen Lägern und „filterte“, im besten Fall per Tool Makro, nicht per Excel, auf die Lager 1600 Positionen.

Wenn man z.B. Lager 1600 in diese Textbox schreibt und Open Orders startet, während im DropDown VESTEL White selektiert ist, erreicht man den gleichen Effekt. 

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/47753942-5ad0-44d9-8d34-2e56740b681a)

Der Vorteil ist dabei, dass die Abfrage zum einen schneller durchgeführt wird, da weniger, tatsächlich nur die VESTEL White Lager 1600, Daten aus SAP geholt werden und zum anderen spart man sich den „Filter“ Schritt. <br><br>

> [!TIP]
> Lager in die Box schreiben und  2 Mal Enter drücken. Die Open Orders Suche startet gleich, ohne den Button mit der Maus klicken zu müssen. 

<br>

Gilt natürlich für alle Marken- und Lagerortkombinationen, welche sich in den jeweiligen Markenabfragen befinden. <br>

> [!IMPORTANT]  
> Wenn auf diesem Weg VESTEL White 1600 geholt und z.B. nach Artego gefiltert wird, muss klar sein, dass nicht alle Artego Positionen in die AuftragsListe geholt werden. Artego hat viele Positionen mit Lager 1220, die bei der 1600 Lager Auswahl nicht in der AuftragsListe aufgeführt werden. Zum anderen werden auch die Positionen nicht geholt, welche keinen(!) Lagerort aufweisen. Die Funktion sollte daher nur dann genutzt werden, wenn man mit den bestehenden Auftragsstrukturen vertraut ist, sowie bekannt ist, welche Kunden welche Lagerortkombinationen verwenden.

<br>

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM%E2%80%90Tool#main-menu)

<br>
