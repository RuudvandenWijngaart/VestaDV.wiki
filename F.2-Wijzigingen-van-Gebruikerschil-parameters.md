[[Gebruikerschil parameters|F.1 Gebruikerschil parameters]] zijn model parameters die gedefinieerd worden in de in te lezen run script file zelf in plaats van door verschillende run files aangeroepen model component scripts. Alle schil parameters zijn te vinden in de `container Parameters` in %projdir%\Runs\Run4Combi_2016_Referentie.dms zelf (en in aan te passen kopieën daarvan), tbv het eenvoudig kunnen dupliceren en wijzigen van deze run configuraties

#Wijzigen benodigde capaciteit vanuit het primaire net voor gebiedsopties.

Stappen:

1. Maak in de file-explorer een kopie van `%projdir%\Runs\Run4Combi_2016_Referentie.dms`, bijvoorbeeld naar `%projdir%\Runs\Run-x.dms`

2. Open GeoDmsGui.exe en/of (her)laad de nieuwe configuratiefile, mbv File->Open Configuration File en kies de nieuwe `%projdir%\Runs\Run-x.dms`

3. Ga in de TreeView naar de container `/Parameters/Bijstook/Vermogensaandelen`.

4. Press Ctrl-E: In Crimson Editor wordt nu de bijbehorende configuratie code geopend. Activeer Crimson Editor om deze code te zien. Zie ook [[Navigeren van de GeoDMS GUI naar de programmacode | C.1.3 Vesta configuratiestructuur en de GUI#Navigeren van de GeoDMS GUI naar de programmacode:]].

5. Wijzig nu bijvoorbeeld de hoeveelheid capaciteit die vanuit de primaire bron nodig is, bijvoorbeeld van 0.30 naar 0.50. Zie [[http://www.objectvision.nl/geodms/modellers-guide/modellers-guide-basic-structure-and-syntax]] voor info over de GeoDMS script syntax.

6. Vraag nu in de GeoDMS GUI het containeritem `/RunContext/Y2020/EndState/GebiedsOptie` op. De GeoDmsGui.exe kan worden gebruikt om syntax of rekenregel fouten in de gewijzigde configuratie op te sporen.

7. Sluit de GUI af. De volgende stappen betreffende doorrekening met de batch-variant van Vesta.

8. Pas `%projdir%\Runs\RunList.bat` aan door deze met een tekst editor te openen en de lijst van uit te voeren run files te wijzigen. Zie ook [[D.1 Rekenen met de batch procedure]]

9. Voor het genereren van alle resultaten van een run, kan vanuit de File Explorer de batch file `%projdir%\Runs\RunAll.bat` gestart worden. Zie [[D.1 Rekenen met de batch procedure]]. Deze batch file roept de RunList.bat aan die voor meerdere run files mbv GeoDmsRun.bat alle resultaten in run file specifieke folders laat genereren. Het uitrekenen van de resultaten voor alle zichtjaren (2010, 2020, 2030, 2040, 2050) van een run duurt ongeveer een half uur. 

9. Voor het samenvoegen en verwerken van meerdere run resultaten, zie [[E.1 Samenvoegen Resultaten]] en [[E.2 Verwerking resultaten in Excel]].

#Wijzingen Aansluitbijdrage en vastrecht

Zie de stappen in de eerste sectie, muv:

3. Ga in de TreeView naar de container `/Parameters/NMDA_Prijzen`

5. Wijzig nu de `/Parameters/NMDA_Prijzen/Aansluitbijdrage/Maximum2010` en/of `/Parameters/NMDA_Prijzen/Vastrecht/Maximum2010`. Aan de rekenregels is te zien dat de bedragen zijn uitgedrucht zijn in Euro's van 2010.

#Wijzingen discontovoeten privaat en/of maatschappelijk rendement.

Zie de stappen in de eerste sectie, muv:

3. Ga in de TreeView naar de container `/Parameters/Discontovoeten`

5. Wijzig nu bijvoorbeeld `/Parameters/Discontovoeten/DiscontoVoet_mr` naar 1% per jaar. 

#Wijzingen parameters ZonneBoiler en/of Zon-PV