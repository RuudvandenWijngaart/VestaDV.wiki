* Invoer data: _C:\Vesta\PD\VestaDV-master\data_
  * Vesta leest .csv bestanden, de .xls bestanden kunnen gebruik worden ter intrepetatie voor de gebruiker.
* Het gaat om de .csv bestanden…
  * ####_elek.csv
  * ####_gas.csv
  * TypeInfo.csv
  * OverigeKosten.csv

Stappenplan:
1. Open de .xls bestanden
2. Voer je gewenste wijzigingen door (sla op onder een nieuwe naam, ‘####.xls’)
3. Maak nieuwe .csv bestanden voor de gewenste wijzigingen, geef deze de namen ‘####_elek.csv’ en ‘####_gas.csv’ 
4. Pas de naamgeving aan in de Basis.dms file naar de desbetreffende .csv bestanden
    * '####' wordt gedefinieerd in de parameter ‘prijzenbron’, zie hiervoor de scriptfile ‘Basis.dms’ in de folder _Vesta\PD\VestaDV-master\Runs\DefaultSettings_
5. Controleer of de aanpassingen gelukt zijn door te navigeren in de GUI naar…
    * _VestaRun\Invoer\energieprijzen\Elektriciteit\Table_