De volgende hoofdfolders, ook wel directories genoemd, worden door Vesta MAIS benoemd en gebruikt:

## Project Directory

De Project Directory, ook wel PD genoemd, bevat de data van het model die nodig zijn om de berekeningen uit te voeren. Hier kan je bijvoorbeeld denken aan bestanden met de modelcode die beschrijven hoe het model bepaalde energieberekeningen moet maken. In de code van Vesta MAIS wordt de PD folder aangeroepen als `%ProjDir%` of `%ProjDataDir%`. _Wanneer de gebruiker precies dezelfde installatie instructies gevolgd heeft als in onderdeel [[B.1 Installeren]] wordt met `%ProjDir%` dus het volgende pad aangeroepen op je computer: `C:\Vesta\PD\VestaDV-[versienummer]\`._

De PD folder met de modeldata bestaat uit de volgende mappen:

1. **BagTools**: De folder bevat bestanden om regionaal te rekenen met Vesta MAIS

2. **batch**: De folder bevat bestanden om Vesta MAIS in batch mode te runnen

3. **CombineerRuns**: De folder bevat runfiles om strategieën zoals gedefinieerd in de  Startanalyse met elkaar te vergelijken. 

4. **data**: Een deel van de invoerbestanden voor Vesta MAIS is te vinden in deze map, met name de invoerbestanden van energiekentallen voor de bebouwingstypes en de prijsscenario’s voor energiedragers.

5. **doc**: Documenten aangaande het functioneel ontwerp. De folder bevat ook enkele python scripts om resultaten te kunnen verwerken in Excel.

6. **html**: Metadata behorende bij bestanden - container items

7. **model**: Deze folder bevat de model configuratie, de kern van het model. In deze map worden de rekenregels voor het model gedefinieerd. De code is geschreven in de GeoDMS syntax en opgeslagen in .dms bestanden (Data Model Server bestanden), de file extensie die wordt gebruikt binnen GeoDMS. Meer informatie over de GeoDMS syntax is te vinden op: http://www.objectvision.nl/geodms

7. **Runs**: De run-specifieke instellingen worden vastgesteld in eigen .dms bestanden. Met deze runs kan de gebruiker zelf scenario's ontwerpen en doorrekenen. Een run wordt vastgesteld op basis van drie verschillende bestanden, namelijk:
   * Runfile, bijvoorbeeld "Referentie.dms"
   * De basisinstellingen voor het startjaar, te vinden in "Basis.dms" in de map 'DefaultSettings'
   * De basisinstellingen voor toekomstige jaren, te vinden in "Toekomst.dms" in de map 'DefaultSettings'

## LocalData Directory
Bij Vesta MAIS doorrekeningen wordt een aanzienlijke hoeveelheid data gegenereerd (tot tientallen GB), een groot deel van deze data is tijdelijk. Hiervoor heeft Vesta MAIS een folder nodig om de tussenresultaten op te slaan, LD (Local Data) dir genoemd. Deze tussenresultaten worden, afhankelijk van de instellingen in de code, wel of niet bewaard. _In de code van Vesta MAIS en de GUI wordt de folder aangeroepen als `%LocalDataDir%`.
Wanneer de gebruiker precies dezelfde installatie instructies gevolgd heeft als in onderdeel [[B.1 Installeren]] wordt met `%LocalDataDir%` dus het volgende pad aangeroepen op je computer: `C:\Vesta\LD\VestaDV-[versienummer]\`._

Ook de logfile van de runs wordt opgeslagen binnen deze mapstructuur (`%LocalDataDir%\log`). De logfile is van belang om eventuele problemen tijdens het runnen te kunnen opsporen (zoek op term error of/en warning). Aan de logfile wordt alleen tekst toegevoegd, verwijder deze logfile eventueel om met een schone lei verder te gaan.