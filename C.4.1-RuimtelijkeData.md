* **Beschrijving:** Op deze pagina wordt de invoer van RuimtelijkeData in het Vesta model besproken. Een selectie van de subcontainers wordt uitvoerig uiteengezet om de modelleur op weg te helpen.

* **Locatie:** `/Invoer/RuimtelijkeData`

* **Hoe werkt het?:** RuimtelijkeData bestaat uit informatie van de BAG, Ruimtelijke ontwikkeling bebouwing en Klimaat containers.

## BAG
'BAG' staat voor de Basisregistratie Adressen en Gebouwen en zoals de naam al zegt is dit een database met daarin alle Adressen en Gebouwen in Nederland. Deze database wordt gevuld doordat gemeentes de gegevens over adressen en gebouwen centraal beschikbaar stellen in de BAG database. Deze centrale BAG database wordt beheerd en landelijk ontsloten door het Kadaster. De BAG wordt gebruikt door verschillende organisaties voor verschillende doeleinden. Binnen Vesta wordt met name de ruimtelijke component van de BAG gebruikt voor de datamodel-objecten Pand (o.a. oppervlakte) en Verblijfsobject (o.a. functie).

De BAG is een omvangrijke database en niet al deze data wordt gebruikt bij het draaien van Vesta. Dit is één van de redenen dat het PBL voor Vesta gebruik maakt van de BAG-tool, een instrument ontwikkeld door ObjectVision en de VU om de relevante gegevens voor Vesta en andere ruimtelijke modellen uit de centrale BAG database te halen en te coverteren naar een bruikbaar formaat (fss) voor Vesta. In de BAG-tool wordt tevens informatie toegevoegd aangaande het woningtype op basis van de pandgeometrie en het aantal verdiepingen van het pand.
Voor meer informatie over de BAG zelf kunt u de volgende websites raadplegen:

https://www.basisregistratiesienm.nl/basisregistraties/adressen-en-gebouwen

https://www.kadaster.nl/bag

### Opzet bestand(en)

De BAG wordt elke werkdag ge-update door de gemeenten en om deze reden kan de inhoud van de BAG elke dag iets wijzigen. In Vesta wordt gebruik gemaakt van de BAG gegevens van één bepaalde datum. Op dit moment is dit bijvoorbeeld 1 januari 2019. Op deze datum is er met behulp van de BAG-tool een zogenaamd ‘snapshot’ aangemaakt van de BAG voor dat moment. Deze snapshot is een vastlegging van de BAG op een bepaald moment, waarbij deze snapshot voor een langere tijd gebruikt kan worden voor de berekeningen. Deze snapshot neemt niet de dagelijkse veranderingen mee, maar deze dagelijkse veranderingen hebben, over het algemeen, niet direct grote invloed op de resultaten. De snapshots worden opgeslagen op de volgende locatie: `SourceData33/Vesta/BAG`. Waarbij ze worden aangeduid met de datum waarop deze gemaakt zijn (zie figuur hieronder) volgens het datumformat: yyyymmdd.

[[images/BAG_opzet bestanden.jpg]]

In de datum-folder staan vervolgens de volgende folders/bestanden:

- **nummeraanduiding.fss: met adresgegevens van objecten ten behoeve van koppelingen e.d.**

- **pand.fss: Met informatie over polygoon-pandgeometrieën met o.a. het bouwjaar**

- **vbo.fss: Met informatie over de verblijfsobjecten (puntbestand) met o.a. de functie en het oppervlak.**

Voor panden is extra informatie gekoppeld die niet standaard in de BAG zit. Het gaat om het woningtype en om het aantal verdiepingen van een pand. Deze zijn in het snapshot proces in de BAG-tool gekoppeld. Voor informatie over de gebruikte datamodel-objecten zie onder andere:

https://www.kadaster.nl/documents/20838/87954/BAG+Verstrekkingen+producten-+en+dienstencatalogus

### GeoDMS containers

Padnaam BAG: `/Invoer/RuimtelijkeData/BAG`

### Bronnen

Op dit moment wordt de BAG van 1 januari 2019 meegeleverd met het Vesta model. U kunt in de SourceData uw versie van de BAG nagaan alsook de nadere bronbeschrijving. Zie hiervoor het volgende bestand: `\Vesta\SourceData33\Vesta\BAG\20190114_actualisatie_BAG_FvdM.txt`

## Ruimtelijke ontwikkeling bebouwing

Zoals al beschreven in [[A.2 Toepassingsgebied en beperkingen van Vesta]] wordt de ruimtelijke ontwikkeling voor de gebouwde omgeving binnen Vesta gebaseerd op de WLO (referentie WLO). Hierbij wordt op basis van economische en demografische uitgangspunten de regionale ontwikkeling van sloop en nieuwbouw van woningen en utiliteit opgesteld. Deze ruimtelijke ontwikkeling kan afwijken van de verwachte ontwikkeling op lokaal of regionaal niveau en deze is daarom ook niet bedoeld voor een analyse op dit niveau. Het toevoegen van een geheel nieuwe ruimtelijke ontwikkeling (op lokale schaal) is op dit moment nog een arbeidsintensief proces, omdat er goed moet worden gekeken wat de plannen precies inhouden en daarna moeten deze nog worden vertaald naar geografische bestanden die gebruikt kunnen worden binnen Vesta.

### Opzet bestand(en)

De bestanden die de ruimtelijke ontwikkeling beschrijven zijn te vinden op de volgende locatie:
`C:\Vesta\SourceData33\Vesta\RO`, waar RO staat voor Ruimtelijke Ontwikkeling.
Wanneer men door klikt en in de mappen van één van de drie scenario's kijkt ziet men dat het formaat van de bestanden die hierbij worden ingelezen zogenaamde tif-bestanden zijn. Het gaat om gridbestanden met een resolutie van 100 * 100 meter met 2700 kolommen en 3250 rijen. Het extent (RD-stelsel) bedraagt xmin: 10000, xmax: 280000, ymin: 300000, ymax: 625000.

Er worden 3 scenario's met het model meegeleverd:
* **20151123_RO_WLO_hoog_concentratie**. Hier staat de ruimtelijke ontwikkeling voor het scenario WLO_Hoog
* **20151123_RO_WLO_laag_spreiding**. Hier staat de ruimtelijke ontwikkeling voor het scenario WLO_Laag. 
* **20180504_RO_leeg**. Wanneer men het derde scenario in leest zet men de ruimtelijke ontwikkeling in het model uit. Met andere woorden, er is geen sloop of nieuwbouw dus de gebouwde omgeving blijft hetzelfde zoals deze is ingelezen.

Er liggen verschillende veronderstellingen ten grondslag die bij deze ruimtelijke ontwikkeling een rol spelen, maar deze worden verder beschreven in de WLO zelf (referentie WLO). Binnen elk van deze mappen staan vervolgens mappen die de veranderingen beschrijven per zichtjaar ten opzichte het vorige gemodelleerde zichtjaar, zoals de verschillen tussen het jaar 2020 en 2030. Binnen elk van deze mappen staan vervolgens mappen die de veranderingen beschrijven per zichtjaar ten opzichte van het vorige gemodelleerde zichtjaar, zoals de verschillen tussen het jaar 2020 en 2030. Voor nieuwbouw wonen worden de woningaantallen aangegeven per woningtype (naar Vesta-woningtype mvb een lookup) voor een 100*100 meter grid. De sloop voor wonen wordt alleen ruimtelijk aangeven door middel van een boolean (0 of 1). Iets soortgelijks wordt met utiliteit gedaan hoewel de sloop hier gesplitst is in twee componenten (ook inbreiding). De bestanden die hierbij worden ingelezen zijn .tiff-bestanden.

[[images/RuimtelijkeOntwikkelingBebouwing_opzet bestanden.jpg]]

Binnen een scenario en binnen een zichtjaar vind men bijvoorbeeld de map **Wonen**. In deze map wordt de ruimtelijke ontwikkeling per woningtypes gedefinieerd. Onderscheiden woningtypen zijn: bejaardenwoning, boerderij_tuinderij, divers, etageflats_grachtenpand, etagewoning_maisonnette, flats_tot_vijf, flats_vijf_of_meer, herenhuis_grachtenpand, onbekend, rijtjeshuizen_eengezins, studentenwoning_flat, twee_onder_een_kap, vrijstaand_bungalows, woonboten, woonwagens. Woonboten en woonwagens zijn niet gevuld (allemaal waarden 0) voor de WLO-dataset.

Er zijn twee type bestanden te onderscheiden:
* Nieuwbouw: aantal nieuwe woningen in de betreffende periode op nieuwe woonlocaties (zowel uitleglocaties als in bestaand bebouwd gebied). Let op het aantal nieuwe woningen hoeven niet gehele getallen zijn maar kunnen ook fracties zijn.  Zie folder: `C:\Vesta\SourceData33\Vesta\RO\20151123_RO_WLO_hoog_concentratie\Y2010_Y2020\Wonen\Nieuwbouw`. Let op het gaat niet om cumulatieve woningaantallen maar om het aantal woningen in de betreffende periode. 

Om het aantal woningen op te vragen in Vesta zelf bekijk dan voor zichtjaar 2020 het item:
`/TussenResultaten/J2020/BebouwingsComponenten/NieuwbouwWoning/RuimtelijkeVraagComponent/nrAansluitingen`. Let op: het item nrAansluitingen betreft wel cumulatieve aantallen voor de zichtjaren vanaf het basisjaar.

* Resterend: factor (0 – 1) waarmee de bestaande woningen op bestaande woonlocaties in het basisjaar moet worden vermenigvuldigd om voor deze periode de afname hiervan te bepalen. Zie folder: `C:\Vesta\SourceData33\Vesta\RO\20151123_RO_WLO_hoog_concentratie\Y2010_Y2020\Wonen\Resterend`
Let op: In tegenstelling tot nieuwbouw betreft het geen absolute aantallen maar wordt aangegeven waar gesloopt gaat worden. Het aan te roepen bestand voor huidg wonen (BAG) in Vesta bepaald uiteindelijk hoeveel woningen er daadwerkelijk gesloopt gaan worden op deze locaties.
Voor het aantal gesloopte woningen (Verblijfsobjecten) zie het aantal 0-waarden in het Vesta containeritem:
`/TussenResultaten/J2020/BebouwingsComponenten/BestaandeWoning/RuimtelijkeVraagComponent/ResterendFactorBase`

### Nota bene
Voor de **Utiliteit** en **Glastuinbouw** is een en ander op gelijksoortige wijze geïmplementeerd.

## Klimaat
Het klimaat verschilt binnen Nederland, zo zitten er temperatuurverschillen tussen het Zuidwesten van Nederland en het Noordoosten. Vanwege de ruimtelijke opzet van Vesta is het mogelijk om deze verschillen in temperatuur mee te nemen in de afwegingen van de verschillende energie gerelateerde opties. Hieronder wordt de kaart gegeven van Nederland zoals deze er op dit moment in zit, waarbij deze effecten in de toekomst veranderen.

[[images/overzicht_geodms_GUI.jpg]]

### GeoDMS containers

Padnaam Klimaatscenario: `/Invoer/RuimtelijkeData/Klimaat`


