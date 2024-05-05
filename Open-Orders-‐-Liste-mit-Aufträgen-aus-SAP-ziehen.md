Welcher Kunde bestellte welche Artikel, wie viele Stück und wann sollen diese wohin geliefert werden? <br>
Zu Beginn werden Auftragsdaten und -Mengen benötigt, anhand welcher ein Überblick der aktuellen Situation möglich ist. <br>

Diese Auftragsdaten holen wir uns bequem über das SCM Tool. <br>
Zunächst wechseln wir per Klick zum Tab "Data". <br>

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/03c22abb-0ce1-4e80-8656-c032498f7a40)

In diesem Tab werden hauptsächlich Daten aus SAP in die Tool-Excel kopiert um in weiteren Schritten mit diesen arbeiten zu können. <br><br>
Damit die gewünschten Daten aus SAP gezogen werden, vorab eine kurze Erklärung zu den markierten runden RadioButtons. <br>
Je nachdem, welcher Button aktiviert ist, siehe schwarzer Punkt im Kreis, hat Einfluss darauf, welche Optionen im DropDown Menü angezeigt werden. <br>
In diesem Fall sind die Open Orders Optionen aktiviert.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/fbf731fb-bd4c-44bc-afcb-85ae5db5dc9d)

Wird zum Beispiel der Button links von In Packing gedrückt, ändern sich die Optionen im Dropdown Menü.:

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/4070e610-fa3f-4ec6-b0e0-d6e429937f21)

<br>
Es muss nicht unbedingt der runde RadioButton gedrückt werden um die Auswahl im DropDown Menü zu ändern. <br><br>

Ist, wie in diesem Beispiel-Bild oben, der In Packing RadioButton aktiv und wir möchten zu Open Orders switchen, reicht es einfach den Open Orders Button zu drücken, woraufhin der entsprechende Open Orders Button RadioButtton selektiert wird. <br>
Es wird empfohlen die runden RadioButtons nur als Anzeige des aktuellen Status zu nutzen, und mit den größeren Buttons wie "Open Orders", oder "In Packing", etc. zu arbeiten, was schneller und bequemer ist. <br>

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/4c901209-c4b6-46da-b6c6-8ea92ab86cdd)
<br>

**Das tatsächliche Makro um die Daten aus SAP zu holen wird ausgelöst, indem auf den Button geklickt wird, bei welchem der runde Radiobutton bereits selektiert ist.**

<br>

[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM-Tool-%E2%80%90-Main-Menu)

<br>


