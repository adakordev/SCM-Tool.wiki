
Sollen mehrere Aufträge zusammen versendet werden, aber das Lieferdatum ist noch unterschiedlich, kann das Datum per SCM Tool für entsprechende Positionen angeglichen werden. Siehe das Drop Down Menü bei Multi.


![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/8de5506a-b650-4636-a3fd-ff8dc33477d3)

<br>

**Unterschied Lieferdatum Single / Lieferdatum All:**

+ Lieferdatum Single:

In Spalte „J“ wird das LieferDatum in der Excel Datei einfach in das gewünschte Datum verändert, hier als Beispiel 01.05.2024. (Zelle J63 +J64)

Selektiere die entsprechenden Zellen in der Spalte „A“, bei welchen das Lieferdatum angepasst werden soll.

Wähle im DropDown Lieferdatum Single aus und drücke den Button „Multi“. Das Datum wird Positionsbasiert geändert, also nur die Positionen im Auftrag, welche du in der Excel selektiert hast. Nicht alle Positionen im Auftrag.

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


[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM-Tool-%E2%80%90-Main-Menu)