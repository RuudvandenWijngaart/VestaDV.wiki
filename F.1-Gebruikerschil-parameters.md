Gebruikerschil parameters zijn model parameters die gedefinieerd worden in de in te lezen runfile (en niet in een door verschillende run files geincludeerde model component scripts). Hiermee kan de modelleur gemakkelijk model parameters aanpassen en berekenen wat de effecten zijn voor de warmtevoorziening. Alle Gebruikerschil parameters zijn te vinden in de `container DefaultInstellingen`. De gebruikerschil parameters zijn op te slaan en in te laden via runfiles. 

Standaard wordt de runfile 'Referentie.dms' geopend. Deze runfile roepen 'basis.dms' en 'toekomst.dms' aan. Met deze twee bestanden kunnen parameters aangepast worden via de Crimson Editor. In 'basis' staan de uitgangswaarden gedefineerd die in het startjaar van de modelrun worden aangeroepen. In 'toekomst' kunnen toekomstige veranderingen worden gedefineerd (voor de jaren 2020, 2030, 2040 of 2050) die de waarden tenopzichte van het start jaar overschijven. 

In de figuur hieronder wordt bijvoorbeeld labelsprongen gedefineerd in de toekomst.

[[images/DefaultInstellingen.jpg]]

Deze labelsprongen worden aangeroepen in 2020 via de runfile

[[images/referentie.jpg]]

Er kunnen ook meerdere toekomstige veranderingen worden gedefineerd per jaar. Hiervoor moeten meeredere toekomst files worden aangemaakt (bijvoorbeeld toekomst_2030.dms en toekomst_2040.dms). Bij meerdere toekomstige veranderingen gelden het overervings principe: veranderingen in toekomstige jaren overschijven de waarden van de jaren ervoor. Indien er gebruik gemaakt wordt van meerdere toekomsten zullen deze wel aangeroepen moeten worden in de runfile (standaard 'referentie'.dms

## Stappenplan: veranderen gebruikerschil parameters.

Hieronder volgt een stappenplan voor het veranderen van gebruikerschil parameter. Als voorbeeld wordt het wijzingen van de aansluitbijdrage en vastrecht in het startjaar gepresenteerd. Deze stappenplan is een uitgebreide versie die dient als basis voor de usecases in [[F.2 Use Cases]].

1. Maak in de file-explorer een kopie van `%projdir%\Runs\Referentie.dms`, bijvoorbeeld naar `%projdir%\Runs\Run-x.dms`

2. Open GeoDmsGui.exe en/of (her)laad de nieuwe configuratiefile, mbv File->Open Configuration File en kies de nieuwe `%projdir%\Runs\Run-x.dms`

3. Ga in de TreeView naar de container `/Invoer/DefaultInstellingen/NMDA_Prijzen`

4. Press Ctrl-E: In Crimson Editor wordt nu de bijbehorende configuratie code geopend. Activeer Crimson Editor om deze code te zien.

5. Wijzig nu de `/Parameters/NMDA_Prijzen/Aansluitbijdrage/Maximum2010` en/of `/Parameters/NMDA_Prijzen/Vastrecht/Maximum2010`. Aan de rekenregels is te zien dat de bedragen zijn uitgedrucht in Euro's van 2010.

7. Sluit de GUI af. De volgende stappen betreffende doorrekening met de batch-variant van Vesta.

8. Pas `%projdir%\Runs\RunList.bat` aan door deze met een tekst editor te openen en de lijst van uit te voeren run files te wijzigen.

9. Voor het genereren van alle resultaten van een run, kan vanuit de File Explorer de batch file `%projdir%\Runs\RunAll.bat` gestart worden. Zie [[D.2 Rekenen met de batch procedure]]. Deze batch file roept de RunList.bat aan die voor meerdere run files mbv GeoDmsRun.bat alle resultaten in run file specifieke folders laat genereren. Het uitrekenen van de resultaten voor alle zichtjaren (2010, 2020, 2030, 2040, 2050) van een run duurt ongeveer een half uur. 

9. Voor het samenvoegen en verwerken van meerdere run resultaten, zie [[E.1 Samenvoegen Resultaten]] en [[E.2 Verwerking resultaten in Excel]].