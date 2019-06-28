Om verschillende redenen kan het relevant zijn om met andere energieprijzen dan standaard in het model aangegeven te rekenen. Zo kan er gevarieerd worden met de elektriciteit en gasprijzen voor afnemers, de commodity prijzen voor warmteopwek en de kosten gerelateerd aan het uitkoppelen van restwarmte. Hieronder vind je in welke bestanden wat te vinden is en hoe je deze bestanden kunt aanpassen.

## Welke bestanden heb ik nodig?
* Invoer data: _C:\Vesta\PD\VestaDV-master\data_
  * Vesta leest .csv bestanden, de .xls bestanden kunnen gebruik worden ter intrepetatie voor de gebruiker.
* Het gaat om de .csv bestanden…
  * **####_elek.csv** voor de elektriciteitsprijzen voor afnemers.
  * **####_gas.csv** voor de gasprijzen voor afnemers.
  * **TypeInfo.csv** voor de uitkoppelingskosten voor restwarmte.
  * **OverigeKosten.csv** voor de kosten van commodities als biomassa en kolen.

## Stappenplan:

**Elektriciteits- en gasprijzen** 
1. Open de .xls bestanden
2. Voer je gewenste wijzigingen door (sla op onder een nieuwe naam, ‘####.xls’)
3. Maak nieuwe .csv bestanden voor de gewenste wijzigingen, geef deze de namen ‘####_elek.csv’ en ‘####_gas.csv’ 
4. Pas de naamgeving aan in de Basis.dms file naar de desbetreffende .csv bestanden
    * '####' wordt gedefinieerd in de parameter ‘prijzenbron’, zie hiervoor de scriptfile ‘Basis.dms’ in de folder _Vesta\PD\VestaDV-master\Runs\DefaultSettings_
5. Controleer of de aanpassingen gelukt zijn door te navigeren in de GUI naar…
    * _VestaRun\Invoer\energieprijzen\Elektriciteit\Table_

**Uitkoppelingskosten restwarmte en commodityprijzen biomassa en kolen**
* Open de bestanden **TypeInfo.csv** en **OverigeKosten.csv**
* Voor een uitvoerige beschrijving wat deze bestanden precies aansturen raadpleeg het Functioneel Ontwerp.