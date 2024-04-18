
Nachdem eine Open Orders Liste gezogen wurde, möchten wir in Erfahrung bringen, welche Artikel dieser AuftragsListe auf Lager und somit lieferbar sind sowie welche nicht. Mit Hilfe des Tools können wir alle Artikel der Liste sehr schnell auf Verfügbarkeit in einem bestimmten Lager prüfen.
<br><br>

In diesem Beispiel wurde eine **O**pen **O**rders Liste für VESTEL White gezogen.
<br>

Wird auf den **DropDown** Button gedrückt, sehen wir alle Läger, welche sich in der gezogenen OO Liste befinden. Wir wählen mit einem Klick in diesem Beispiel 1400 / 1000 aus. (Lager 1400 / Werk 1000)
Oder ein anderes Lager aus der Liste. Es ist auch möglich an anderes Lager per Hand einzufügen, solange die Syntax beachtet wird. #### / ####

 
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/9a775bd0-575b-41c7-a3e2-6a97b5c2f0c0)


Wir starten den StockCheck mit einem Klick auf den Button **Stock**

 
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/cf448e17-f630-45a6-9fcb-6813c05320a6)



Nach ein paar Sekunden sehen wir, dass sich die Spalten „L“ und „M“ verändert haben.

In „L1“ sehen wir „1400“, das bedeutet, dass die in Spalte „L“ aufgeführten Mengen, für den jeweiligen Artikel in der jeweiligen Zeile, auf Lager 1400 frei verfügbar sind.

In Spalte M sehen wir den gesamten Bedarf am jeweiligen Artikel der Zeile, der gesamten Liste. In Zelle „G846“ sehen wir Artikel 10785691.
Würden wir die Spalte „G“ nach diesem Artikel 10785691 filtern und die bestellten Mengen aus Spalte „K“ zusammenzählen, würden wir auf 192 Stück kommen.

Diesen Wert liefert das Makro bereits in Spalte „M“ für jeden Arikel der jeweiligen Zeile, sodass wir wissen, wie viel Gesamtmenge des Artikels in der gesamten AuftragsListe benötigt werden.

Sollte der Bestand für einen Artikel in Spalte „L“ geringer sein als der Bedarf in Spalte „M“ bedeutet das, dass nicht alle Positionen der Liste ausgeliefert werden können. Wenn der Bedarf höher ist, als die vorhandene Menge, wird die Zelle mit der bedarfsmenge in Spalte „M“ rot markiert.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/130603bd-afa4-4ff4-932a-1863a5dd776d)


Liefert ihr nun zum Beispiel Positionen aus, beachtet bitte, dass sich in diesem Fall natürlich die auf Lager verfügbaren Mengen und die Bedarfsmengen geändert haben. Das wird dann sichtbar, wenn ihr nochmals einen StockCheck laufen lässt.


[Home](https://github.com/adakordev/SCM-Tool/wiki)
***
