Jede Lieferung birgt die Möglichkeit eines Transportschadens. <br>
Tritt dieser Fall ein muss eine Retoure in SAP erstellt werden, mit welcher eine Abholung in Auftrag gegeben wird. <br>

Der Schadensverursacher muss haftbar gehalten werden, indem eine Haftbarhaltung übersendet wird. Das SCM Tool kann automatisch eine Haftbarhaltung auf einem Kopfbogen als .docx Datei auf dem Desktop ausgeben, wenn die Nummer der entsprechenden SAP Retoure wie folgt im Tool auf dem Tab "Data" angegeben wird.


![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/2e20759d-1d13-4f88-96d6-c509271f0c75)

Im DropDown wird mit der Marke/ Brand ausgewählt, auf welchem Kopfbogen die Haftbarhaltung erstellt werden soll. <br>
Mit einem Klick auf "Haftbarhaltung" wird das Makro gestartet. Im nächsten Fenster muss der Dienstleister ausgewählt werden, der für den Transportschaden haftbar gehalten werden soll.

<br>

> [!IMPORTANT]  
> Bei Erstellung der SAP Retoure per VA01 sollte im Feld Bestellnummer der Retoure die Rechnungs-Nr. und die Lieferschein-Nr. angeben werden, denn aus diesem Feld werden die Nummern in der Haftbarhaltung hinterlegt. Dabei spielt es keine Rolle in welcher Reihenfolge/ Syntax die Nummern angegeben werden. Eine 7-stellige Nummer wird als Rechnungs-Nr. erkannt und eine 8-Stellige-Nr., welche mit einer 1 beginnt, wird als Lieferschein-Nr. erkannt. Dementsprechend kann in dieses Feld z.B. zusätzlich auch eine Bestellnummer des ursprünglichen Auftrags eingetragen werden.


![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/09febd25-83ae-4078-be5c-df309ecb4a36)
<br>
Die Rechnungs-Nr. wird im zu erstellendem Beleg als Haftbarhaltung Nr. verwendet.:
<br><br>
![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/6151f46f-8704-4906-86b7-febafc036d7c)

<br>

> [!IMPORTANT]  
> Auch die Art der Beschädigung kann automatisch aus dem SAP Retouren-Beleg ausgelesen werden. Die Informationen, welche als Formularkopftext hinterlegt sind, werden automatisch in die Haftbarhaltung übernommen.

![grafik](https://github.com/adakordev/SCM-Tool/assets/31490758/2e109d99-0cfd-4f20-9b33-ae77013e4ca6)

<br>

Die neu erstellte Datei auf dem Desktop wird automatisch geöffnet um ggf. Ergänzungen durchführen zu können.


[SCM Tool ‐ Main Menu](https://github.com/adakordev/SCM-Tool/wiki/SCM-Tool-%E2%80%90-Main-Menu)