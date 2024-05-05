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

[Lieferdatum bei Auftragspositionen ändern](https://github.com/adakordev/SCM-Tool/wiki/Lieferdatum-bei-Auftragspositionen-%C3%A4ndern)

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM-Tool-%E2%80%90-Main-Menu)
