De volgende hoofdfolders, ook wel directories genoemd, worden door Vesta MAIS benoemd en gebruikt:

## Project Directory

De Project Directory, ook wel PD genoemd, bevat de data van het model die nodig zijn om de berekeningen uit te voeren. In de code van Vesta MAIS wordt de folder aangeroepen als `%projDir%` of `%ProjDataDir%`. _Wanneer de gebruiker precies dezelfde installatie instructies gevolgd heeft als in onderdeel [[B.1 Installeren]] wordt met `%ProjDataDir%` dus het volgende pad aangeroepen op je computer: `C:\Vesta\PD\VestaDV-master\`._

Vesta MAIS staat op Github (https://github.com/RuudvandenWijngaart/VestaDV), een platform dat de mogelijkheid biedt om op een transparante manier toegang te verschaffen tot verschillende open-source toepassingen. In het geval van Vesta MAIS wordt het gebruikt om het model voor iedereen toegankelijk te maken. De PBL versie van Vesta MAIS wordt op Github aangeduid als de ‘master’ versie, dit is de productieversie van Vesta. Het is voor de gebruiker ook mogelijk om verder te gaan met de ontwikkeling (uitvoeren van runs, parameters wijzigen) van het model in een zogeheten ‘clone’. Dit is een exacte kopie van de master versie. Echter, het geeft de eigenaar de mogelijkheid wijzigingen aan te brengen in de clone die geen invloed hebben op de master versie. 

[[images/screendump_github_vestadv.jpg]]  
  
Hierboven is de startpagina van de VestaDV-github te zien. Om de clone binnen te halen, kies 'Download Zip' (blauwe knop). Unzip dit bestand op een lokale machine en unzip de bestanden uit de zip file. 

De opzet van de mappen in de clone is hetzelfde als binnen de master versie en essentieel voor het functioneren van het model. Wanneer de clone geopend wordt (../PD/VestaDV-master) dan moeten de volgende mappen zichtbaar zijn:

1. **batch**: De folder bevat bestanden om Vesta MAIS in batch mode te runnen 

2. **data**: Een deel van de invoerbestanden voor Vesta MAIS is te vinden in deze map, met name de invoerbestanden van energiekentallen voor de bebouwingstypes en de prijsscenario’s voor energiedragers. De energiekentallen worden opgegeven voor woningen en utiliteit, de kentallen voor glastuinbouw zijn opgenomen in het kentallenbestand voor utiliteit. De energiedragers die worden meegenomen zijn gas, biomassa, kolen en elektriciteit en de huidige uitgangspunten zijn gebaseerd op de [[WLO (2015)|http://www.wlo2015.nl/]].

3. **doc**: documenten aangaande het functioneel ontwerp

4. **html**: metadata behorende bij bestanden - containeritems

5. **model**: Deze folder bevat de model configuratie, de kern van het model. De code is geschreven in de GeoDMS syntax en opgeslagen in .dms bestanden (Data Model Server bestanden), de file extensie die wordt gebruikt binnen GeoDMS. Meer informatie over de GeoDMS syntax is te vinden op: http://www.objectvision.nl/geodms

6. **py**: code om Vesta MAIS-resultaten samen te voegen ten behoeve van bijvoorbeeld verdere verwerking in Excel.

7. **Runs**: De rekenregels voor het model staan binnen de model map, de run-specifieke instellingen worden vastgesteld in aparte .dms bestanden. Deze .dms bestanden staan in de map ‘Runs’, waarbij een run wordt vastgesteld op basis van drie verschillende bestanden. Dit zijn de volgende bestanden:
   * Runfile, bijvoorbeeld "Referentie.dms"
   * De basisinstellingen, standaard te vinden in "Basis.dms" in de map 'DefaultSettings'
   * De basisinstellingen voor toekomstige jaren, standaard te vinden in "Toekomst.dms" in de map 'DefaultSettings'

## LocalData Directory
Bij Vesta MAIS doorrekeningen wordt een aanzienlijke hoeveelheid data gegenereerd (tot tientallen GB), een groot deel van deze data is tijdelijk. Hiervoor heeft Vesta MAIS een folder nodig om de tussenresultaten op te slaan, LD (**L**ocal **D**ata) dir genoemd. Deze tussenresultaten worden, afhankelijk van de instellingen in de code, wel of niet bewaard. 

_In de code van Vesta MAIS en de GUI wordt de folder aangeroepen als `%LocalDataDir%`.
Wanneer de gebruiker precies dezelfde installatie instructies gevolgd heeft als in onderdeel [[B.1 Installeren]] wordt met `%LocalDataDir%` dus het volgende pad aangeroepen op je computer: `C:\Vesta\LD\VestaDV-master\`._

Ook de logfile van de runs wordt opgeslagen binnen deze mapstructuur (`%LocalDataDir%\log`). De logfile is van belang om eventuele problemen tijdens het runnen te kunnen opsporen (zoek op term error of/en warning). Aan de logfile wordt alleen tekst toegevoegd, verwijder deze logfile eventueel om met een schone lei verder te gaan.