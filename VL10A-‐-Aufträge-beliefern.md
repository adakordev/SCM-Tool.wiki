Mit dem Button VL10A hast du die Möglichkeit Aufträge direkt aus dem Tool zu beliefern, ohne ins SAP zu müssen.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/5afea92c-df42-44c5-89de-787b4fae1d43)

Du selektierst einfach die entsprechenden Zellen in der Spalte „A“ auf Tabellenblatt AuftragsListe und drückst VL10A

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/0bb8d90e-dc56-40ed-9929-200d55de0afa)

Wichtig ist zu beachten, dass die selektierten Positionen alle das gleiche Lieferdatum haben müssen, damit alle selektierten Aufträge mitgenommen werden.

Es können entweder nur 1 Auftrag selektiert und per Button VL10A werden, oder viele. Es wurden auch schon weit über 50 Aufträge selektiert und per VL10A Makro versendet, etc.

Ein weiteres Beispiel zum Verständnis:

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/5264544c-0469-491f-846c-9b5cae3265b1)

Soweit ich mich erinnere, funktioniert das SAP interne VL10A Auftragsbasiert, nicht Positionsbasiert.

Wenn ihr also den Auftrag in Zelle A2 markiert habt und VL10A drückt, dann beachtet bitte, dass, soweit ich mich erinnere, alle Positionen des Auftrags beliefert werden.  Position in Zeile 3 wird auch beliefert, auch wenn nur Zeile 2 markiert ist, da es sich um den gleichen Auftrag handelt. (-> Auftragsbasiert, nicht Positionsbasiert)

Möchtet ihr wie unter Punkt 1 beschrieben mehrere Aufträge zusammen versenden, aber das Lieferdatum ist noch unterschiedlich, kann das Datum per SCM Tool für entsprechende Positionen angeglichen werden. Siehe das Drop Down Menü bei Multi.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/993b486d-e848-40a5-9211-07c32fa8d1a9)

Unterschied Lieferdatum Single / Lieferdatum All:

Lieferdatum Single:

In Spalte „J“ wird das LieferDatum in der Excel Datei einfach in das gewünschte Datum verändert, hier als Beispiel 01.05.2024. (Zelle J63 +J64)

Selektiere danach die entsprechenden Zellen in der Spalte „A“, bei welchen das Lieferdatum angepasst werden soll.

Wähle im DropDown Lieferdatum Single aus und drücke den Button „Multi“. Das Datum wird Positionsbasiert geändert, also nur die Positionen im Auftrag, welche du in der Excel markiert hast. Nicht alle Positionen im Auftrag.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/63d53556-069b-45ec-b9b9-96c2f35e03c3)

Liederdatum All:

In diesem Fall müssen keine Aufträge/ Zellen markiert werden, es werden ALLE Positionen der aktuellen Excel Liste im SAP auf das Datum geändert, welches zur jeweiligen Position in Excel Spalte „J“ zu finden ist. (Wenn ich Lieferdatum All genutzt habe, dann meistens, wenn ich zuvor per Tool gefiltert habe. Siehe Button Filter.)

Übrigens, nach LieferDatum Single könnte ihr einen Auftrag in Spalte „A“ markieren und dann auf Order drücken.

Auf diesem Weg gelangt ihr sofort in den SAP Auftrag. (oder Delivery, solltet ihr eine Lieferscheinliste/ In Packing offen haben.)

Selektiert ihr ein Material in Spalte „G“ und drückt MD04, MMBE, oder MM03, öffnet sich diese Transaktion für den jeweiligen Artikel, usw.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/9477a97f-d703-4545-8e54-7165d75515a5)

[Home](https://github.com/adakordev/SCM-Tool/wiki)
