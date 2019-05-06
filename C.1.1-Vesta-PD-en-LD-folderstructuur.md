De volgende hoofdfolders, ook wel directories genoemd, worden door het Vesta systeem benoemd en gebruikt. 
Voor gerelateerde GeoDMS achtergrond informatie, zie ook: http://www.objectvision.nl/geodms/directories-and-placeholders

# Project Directory (%projDir%)

Het Vesta model staat op Github (https://github.com/RuudvandenWijngaart/VestaDV), een platform dat de mogelijkheid biedt om op een transparante manier toegang te verschaffen tot verschillende open-source toepassingen. In het geval van Vesta wordt het gebruikt om het model voor iedereen toegankelijk te maken. De PBL versie van Vesta wordt op Github aangeduid als de ‘master’ versie, dit is de productieversie van Vesta. Maar het is voor de gebruiker mogelijk om het model te raadplegen of zelfs verder te gaan met de ontwikkeling van het model in een zogeheten ‘clone’. Dit is een exacte kopie van de master versie, maar het geeft de mogelijkheid voor de eigenaar van deze clone om wijzigingen aan te brengen die geen invloed hebben op de master versie. Hierdoor kan de eigenaar van de clone versie verder gaan met de ontwikkeling van het model, zonder dat de master versie wijzigt.

[[images/screendump_github_vestadv.jpg]]  
  
Hierboven is de startpagina van de VestaDV-github te zien. Om de clone binnen te halen, kies 'Download Zip' (blauwe knop). Unzip dit bestand op een lokale machine en unzip de bestanden uit de zip file. 

De opzet van de mappen in de clone is hetzelfde als binnen de master versie en essentieel voor het functioneren van het model. Wanneer de clone geopend wordt (../PD/VestaDV-master) dan moeten de volgende mappen zichtbaar zijn:

**batch**: De folder bevat bestanden om Vesta in batch mode te runnen 

**cfg**: Deze folder bevat de model configuratie, de kern van het model. De code is geschreven in de GeoDMS syntax en opgeslagen in .dms bestanden (Data Model Server bestanden), de file extensie die wordt gebruikt binnen GeoDMS. Meer informatie over de GeoDMS syntax is te vinden op: http://www.objectvision.nl/geodms

**data**: Een deel van de invoerbestanden voor Vesta is te vinden in deze map, met name de invoerbestanden van energiekentallen voor de bebouwingstypes en de prijsscenario’s voor energiedragers. De energiekentallen worden opgegeven voor woningen en utiliteit, de kentallen voor glastuinbouw zijn opgenomen in het kentallenbestand voor utiliteit. De energiedragers die worden meegenomen zijn gas, biomassa, kolen en elektriciteit en de huidige uitgangspunten zijn gebaseerd op de [[WLO (2015)|http://www.wlo2015.nl/]].

**doc**: documenten aangaande het functioneel ontwerp

**html**: metadata behorende bij bestanden - containeritems

**py**: code om Vesta-resultaten samen te voegen ten behoeve van bijvoorbeeld verdere verwerking in Excel.

**Runs**: De rekenregels voor het model staan binnen de cfg map, de run-specifieke instellingen worden vastgesteld in aparte .dms bestanden. Deze .dms bestanden staan in de map ‘Runs’, waarbij een run wordt vastgesteld op basis van drie verschillende bestanden. Dit zijn de volgende bestanden:
* Runfile, bijvoorbeeld "Run4Combi_2016_Referentie.dms'
* UserInput1
* UserInput4

Gecombineerd bepalen deze dms-bestanden de belangrijkste instellingen voor een scenario, deze worden verder beschreven in [[B.3 Instellingen]]

**sql**: SQL-statements tbv energielabels

# LocalData Directory (%localDataDir%)
Bij Vesta doorrekeningen wordt een aanzienlijke hoeveelheid data gegenereerd (tot tientallen GB), een groot deel van deze data is tijdelijk. Hiervoor heeft Vesta een folder nodig om de tussenresultaten op te slaan, LD (**L**ocal **D**ata) dir genoemd. Deze tussenresultaten worden, afhankelijk van de instellingen in de code, wel of niet bewaard.


Ook de logfile van de runs wordt opgeslagen binnen deze mapstructuur (..\LD\VestaDV-master\log). De logfile is van belang om eventuele problemen tijdens het runnen te kunnen opsporen (zoek op term error of/en warning). Aan de logfile wordt alleen tekst toegevoegd, verwijder deze logfile eventueel om met een schone lei verder te gaan.

# SourceData Directory (%sourceDataDir% en %sourceDataProjDir%)
De SoureData folder wordt gebruikt voor (grote) (GIS-) bronbestanden die meestal niet door de gebruiker gewijzigd worden (eventueel wel geupdate). Denk hierbij aan de BAG (Basisregistraties Adressen en gebouwen ), de geothermie contour en de ruimtelijke verspreiding van puntbronnen. De folder is opgedeeld in de volgende subfolders:

**Aanbod**: de ruimtelijke data aangaande de gebiedsmaatregelen betreffende het aanbod van energie: de puntbronnen, WKO en de geothermie in het shp-bestandsformaat (een veel gebruikt en open GIS-formaat). Ook de ligging van de gasleidingen van Stedin (Utrecht, Zuid-Holland, deel Friesland) is in deze folder opgenomen en dient enkel ter referentie.

**BAG**: BAG-bestanden in intern fss-formaat. vbo.fss, pand.fss en nummeraanduiding.fss zijn de bestanden die feitelijk worden gebruikt en tevens grootste bestanden, waarbij vbo staat voor VerblijfsObject. De BAG kan worden geupdate, zie hiervoor: [[E.3.5 UseCase Importeren van nieuwe BAG data en het gebruik van de BAG import tool]]

**CBS**: Data aangaande Kerncijfers wijken en buurten 2013-2015

**hulpbestanden**: GIS-bestanden tbv gebiedsindelingen en klimaatbestanden

**ImportedData**: lookup-tabel vo_pc6_table.dbf

**tiff**: Achtergrond GIS-referentiebestanden

**vraag**: (GIS-)bestanden ten behoeve van de bebouwingscomponenten glastuinbouw en wonen (energielabels)

**WLO2Energy**: bestanden met de toekomstige ruimtelijke ontwikkeling voor 4 zichtjaren (2020, 2030, 2040 en 2050) voor twee scenario's WLO-Hoog en WLO-Laag. Het gaat om de wijzigingen ten opzichte van het vorige zichtjaar:
   - Wonen: Voor 15 woningtypes wordt de nieuwbouw (zogenaamde uitleg) in absolute aantallen en gebieden waar gesloopt wordt (in combinatie met BAG komt men           tot absolute aantallen) gegeven. Het gaat om gridcellen van 100 * 100 meter (1 hectare).

   - Utiliteit : Voor 6 utiliteitstypes wordt de nieuwbouw gegeven in BVO (Bedrijfsvloeroppervlak) in vierkante meters. De sloop wordt uitgedrukt in fracties (inbreiding en resterend).

- Glastuinbouw: per hectare wordt aangegeven waar glastuinbouw bij komt of verdwijnt. 

In de code wordt default het WLO-Hoog-scenario aangeroepen (folder "hoog_concentratie_231115").
