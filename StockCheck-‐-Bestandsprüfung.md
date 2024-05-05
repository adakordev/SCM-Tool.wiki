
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
