Op deze pagina wordt de invoer van RuimtelijkeData in het Vesta model besproken. Een aantal van de subcontainers wordt uitvoerig uiteengezet om de modelleur op weg te helpen, de rest krijgt hieronder een bondige samenvatting.

## BAG
Deze afkorting staat voor de Basisregistratie Adressen en Gebouwen en zoals de naam al zegt is dit een database met daarin alle Adressen en Gebouwen in Nederland. Deze database wordt gevuld doordat gemeentes de gegevens over adressen en gebouwen centraal beschikbaar stellen in de BAG database. Deze centrale BAG database wordt beheerd en landelijk ontsloten door het Kadaster. De BAG wordt gebruikt door verschillende organisaties voor verschillende doeleinden. Binnen Vesta wordt met name de ruimtelijke component van de BAG gebruikt voor de datamodel-objecten Pand (o.a. oppervlakte) en Verblijfsobject (o.a. functie).

De BAG is een omvangrijke database en niet al deze data wordt gebruikt bij het draaien van Vesta. Dit is één van de redenen dat het PBL voor Vesta gebruik maakt van de BAG-tool, een instrument ontwikkeld door ObjectVision en de VU om de relevante gegevens voor Vesta en andere ruimtelijke modellen uit de centrale BAG database te halen en te coverteren naar een bruikbaar formaat (fss) voor Vesta. In de BAG-tool wordt tevens informatie toegevoegd aangaande het woningtype op basis van de pandgeometrie en het aantal verdiepingen van het pand.
Voor meer informatie over de BAG zelf kunt u de volgende websites raadplegen:

https://www.basisregistratiesienm.nl/basisregistraties/adressen-en-gebouwen

https://www.kadaster.nl/bag

### Opzet bestand(en)

De BAG wordt elke werkdag ge-update door de gemeenten en om deze reden kan de inhoud van de BAG elke dag iets wijzigen. In Vesta wordt gebruik gemaakt van de BAG gegevens van één bepaalde datum. Op dit moment is dit bijvoorbeeld 1 januari 2018. Op deze datum is er met behulp van de BAG-tool een zogenaamd ‘snapshot’ aangemaakt van de BAG voor dat moment. Deze snapshot is een vastlegging van de BAG op een bepaald moment, waarbij deze snapshot voor een langere tijd gebruikt kan worden voor de berekeningen. Deze snapshot neemt niet de dagelijkse veranderingen mee, maar deze dagelijkse veranderingen hebben, over het algemeen, niet direct grote invloed op de resultaten. De snapshots worden opgeslagen op de volgende locatie: SourceData/Vesta/BAG. Waarbij ze worden aangeduid met de datum waarop deze gemaakt zijn (zie figuur hieronder) volgens het datumformat: yyyymmdd.

[[images/BAG_opzet bestanden.jpg]]

Figuur 1: Locatie van de energiekentallenbestanden binnen Vesta
In de datum-folder staan de volgende folders/bestanden:

- **nummeraanduiding.fss: met adresgegevens van objecten ten behoeve van koppelingen e.d.**

- **pand.fss: Met informatie over polygoon-pandgeometrieën met o.a. het bouwjaar**

- **vbo.fss: Met informatie over de verblijfsobjecten (puntbestand) met o.a. de functie en het oppervlak.**

Voor panden is extra informatie gekoppeld die niet standaard in de BAG zit. Het gaat om het woningtype en om het aantal verdiepingen van een pand. Deze zijn in het snapshot proces in de BAG-tool gekoppeld. Voor informatie over de gebruikte datamodel-objecten zie onder andere:

https://www.kadaster.nl/documents/20838/87954/BAG+Verstrekkingen+producten-+en+dienstencatalogus  (figuur 4)

### GeoDMS containers

De GeoDMS GUI geeft de opbouw van het Vesta model weer. De structuur, met daarin de volgorde van inlezen en rekenregels, worden beschreven in het onderdeel [[B.4 Run samenstelling]]. De GeoDMS is een manier om deze volgorde en rekenregels makkelijk weer te geven, en deze GUI wordt verder uitgelegd in het onderdeel [[C.2 Rekenen met de GUI procedure]]. 
Wanneer de gebruiker vertrouwder is met het model, is het makkelijk om te weten waar bovenstaande data wordt aangevraagd binnen Vesta. Om deze reden wordt hierbij het pad gegeven waar bovenstaand data wordt ingelezen binnen de GeoDMS GUI, zodat duidelijk is wanneer het model deze data opvraagt binnen Vesta. Het pad voor bovenstaande data is de volgende:

/Vesta/BronData/BAG

[[images/BAG_GeoDMS locatie.jpg]]

### Bronnen

Op dit moment wordt de BAG van 1 januari 2019 meegeleverd met het Vesta model. U kunt in de SourceData uw versie van de BAG nagaan alsook de nadere bronbeschrijving. Zie hiervoor het volgende pad: `\Vesta\SourceData33\Vesta\BAG`

## Ruimtelijke ontwikkeling bebouwing

Zoals al beschreven in [[A.3 Toepassingsgebied en beperkingen van Vesta]] wordt de ruimtelijke ontwikkeling voor de gebouwde omgeving binnen Vesta gebaseerd op de WLO (referentie WLO). Hierbij wordt op basis van economische en demografische uitgangspunten de regionale ontwikkeling van sloop en nieuwbouw van woningen en utiliteit opgesteld. Deze ruimtelijke ontwikkeling kan afwijken van de verwachte ontwikkeling op lokaal of regionaal niveau en deze is daarom ook niet bedoeld voor een analyse op dit niveau. Het toevoegen van een geheel nieuwe ruimtelijke ontwikkeling (op lokale schaal) is op dit moment nog een arbeidsintensief proces, omdat er goed moet worden gekeken wat de plannen precies inhouden en daarna moeten deze nog worden vertaald naar geografische bestanden die gebruikt kunnen worden binnen Vesta.

### Opzet bestand(en)

De bestanden die de ruimtelijke ontwikkeling beschrijven zijn te vinden op de volgende locatie:
SourceData/Vesta/WLO2Energy/Run1/_NotBBGa_loc_
Het formaat van de bestanden die hierbij worden ingelezen zijn zogenaamde tif-bestanden. Het gaat om gridbestanden met een resolutie van 100 * 100 meter met 2700 kolommen en 3250 rijen. Het extent (RD-stelsel) bedraagt xmin: 10000, xmax: 280000, ymin: 300000, ymax: 625000.

Op de bovengenoemde bestandslocatie staan twee mappen, welke elk een ander WLO scenario beschrijven. In de map ‘hoog_concentratie_231115’ staat de ruimtelijke ontwikkeling voor het scenario WLO_Hoog, in de map ‘laag_spreiding_231115’ staat de ruimtelijke ontwikkeling voor het scenario WLO_Laag. 

Er liggen verschillende veronderstellingen ten grondslag die bij deze ruimtelijke ontwikkeling een rol spelen, maar deze worden verder beschreven in de WLO zelf (referentie WLO). Binnen elk van deze mappen staan vervolgens mappen die de veranderingen beschrijven per zichtjaar ten opzichte het vorige gemodelleerde zichtjaar, zoals de verschillen tussen het jaar 2020 en 2030. Binnen elk van deze mappen staan vervolgens mappen die de veranderingen beschrijven per zichtjaar ten opzichte van het vorige gemodelleerde zichtjaar, zoals de verschillen tussen het jaar 2020 en 2030. Voor nieuwbouw wonen worden de woningaantallen aangegeven per woningtype (naar Vesta-woningtype mvb een lookup) voor een 100*100 meter grid. De sloop voor wonen wordt alleen ruimtelijk aangeven door middel van een boolean (0 of 1). Iets soortgelijks wordt met utiliteit gedaan hoewel de sloop hier gesplitst is in twee componenten (ook inbreiding). De bestanden die hierbij worden ingelezen zijn .tiff-bestanden.

[[images/RuimtelijkeOntwikkelingBebouwing_opzet bestanden.jpg]]

**Wonen**:

Het gaat hierbij om de woningtypes (naamgeving zoals in bestandsnaam aanwezig): bejaardenwoning, boerderij_tuinderij, divers, etageflats_grachtenpand, etagewoning_maisonnette, flats_tot_vijf, flats_vijf_of_meer, herenhuis_grachtenpand, onbekend, rijtjeshuizen_eengezins, studentenwoning_flat, twee_onder_een_kap, vrijstaand_bungalows, woonboten, woonwagens. Woonboten en woonwagens zijn niet gevuld (allemaal waarden 0) voor de WLO-dataset.

Er zijn twee type bestanden te onderscheiden:
* Nieuwbouw: aantal nieuwe woningen in de betreffende periode op nieuwe woonlocaties (zowel uitleglocaties als in bestaand bebouwd gebied). Let op het aantal nieuwe woningen hoeven niet gehele getallen zijn maar kunnen ook fracties zijn.  Zie folder: %SourceData%\WLO2Energy\Run1\_NotBBGa_loc_\%WLOscenario%\Y%Year%_Y%Year%\Wonen\Nieuwbouw. Let op het gaat dus niet om cumulatieve woningaantallen maar om het aantal woningen in de betreffende periode. 

Om het aantal woningen op te vragen in Vesta zelf bekijk dan het item:
/RunContext/J%Year%/VestaRunData/UitlegWoning/bebouwing/nrAansluitingen
Let op: het item nrAansluitingen betreft wel cumulatieve aantallen voor de zichtjaren vanaf het basisjaar.

* Resterend: factor (0 – 1) waarmee de bestaande woningen op bestaande woonlocaties in het basisjaar moet worden vermenigvuldigd om voor deze periode de afname hiervan te bepalen. Zie folder: %SourceData%\WLO2Energy\Run1\_NotBBGa_loc_\%WLOscenario%\Y%Year%_Y%Year%\Wonen\Resterend
Let op: In tegenstelling tot nieuwbouw betreft het geen absolute aantallen maar wordt aangegeven waar gesloopt gaat worden. Het aan te roepen bestand voor huidg wonen (BAG) in Vesta bepaald uiteindelijk hoeveel woningen er daadwerkelijk gesloopt gaan worden op deze locaties.
Voor het aantal gesloopte woningen (Verblijfsobjecten) zie het aantal 0-waarden in het Vesta containeritem:
/RunContext/J%Year%/VestaRunData/Woning/RuimtelijkeVraagComponent/ResterendFactorBase


**Utiliteit**:

Het gaat hierbij om de functies: Horeca, Kantoor, Onderwijs, Overig_dienstverlening, Verpleging_verzorging en Winkel.

Er zijn drie type bestanden te onderscheiden:
* nieuwbouw_uitleg: groei van het aantal m<sup>2</sup> BVO in betreffende periode op nieuwe werklocaties in betreffende periode. Zie folder: %SourceData%\WLO2Energy\Run1\_NotBBGa_loc_\%WLOscenario%\Y%Year%_Y%Year%\Util\Nieuwbouw_uitleg

* resterend: factor (0 – 1) waarmee de bestaande m<sup>2</sup> BVO op bestaande werklocaties in het basisjaar moet worden vermenigvuldigd om voor deze periode de afname hiervan te bepalen. Zie folder: %SourceData%\WLO2Energy\Run1\_NotBBGa_loc_\%WLOscenario%\Y%Year%_Y%Year%\Util\Resterend
Let erop dat de resterende factor in een zichtjaar nooit kleiner mag/kan zijn dan het vorige zichtjaar voor een cel. In de code wordt hier niet op gecontroleerd.

* nieuwbouw_inbreiding: factor (>1) waarmee de bestaande m<sup>2</sup> BVO op bestaande werklocaties in het basisjaar moet worden vermenigvuldigd om voor deze periode de groei hiervan te bepalen; Zie folder: %SourceData%\WLO2Energy\Run1\_NotBBGa_loc_\%WLOscenario%\Y%Year%_Y%Year%\Util\Nieuwbouw_inbreiding

**Glastuinbouw**:


### GeoDMS containers

De GeoDMS GUI geeft de opbouw van het Vesta model weer. De structuur, met daarin de volgorde van inlezen en rekenregels, worden beschreven in het onderdeel [[B.4 Run samenstelling]]. De GeoDMS is een manier om deze volgorde en rekenregels makkelijk weer te geven, en deze GUI wordt verder uitgelegd in het onderdeel [[C.2 Rekenen met de GUI procedure]]. 
Wanneer de gebruiker vertrouwder is met het model, is het makkelijk om te weten waar bovenstaande data wordt aangevraagd binnen Vesta. Om deze reden wordt hierbij het pad gegeven waar bovenstaand data wordt ingelezen binnen de GeoDMS GUI, zodat duidelijk is wanneer het model deze data opvraagt binnen Vesta. Het pad voor bovenstaande data is de volgende:
Vesta/BronData/Uitleg

[[images/RuimtelijkeOntwikkelingBebouwing_GeoDMS locatie.jpg]]

## Klimaat
Het klimaat verschilt binnen Nederland, zo zitten er temperatuurverschillen tussen het Zuidwesten van Nederland en het Noordoosten. Vanwege de ruimtelijke opzet van Vesta is het mogelijk om deze verschillen in temperatuur mee te nemen in de afwegingen van de verschillende energie gerelateerde opties. Hieronder wordt de kaart gegeven van Nederland zoals deze er op dit moment in zit, waarbij deze effecten in de toekomst veranderen.

[[images/Klimaateffect_GeoDMS locatie.jpg]]

### GeoDMS containers

De GeoDMS GUI geeft de opbouw van het Vesta model weer. De structuur, met daarin de volgorde van inlezen en rekenregels, worden beschreven in het onderdeel [[B.4 Run samenstelling]]. De GeoDMS is een manier om deze volgorde en rekenregels makkelijk weer te geven, en deze GUI wordt verder uitgelegd in het onderdeel [[C.2 Rekenen met de GUI procedure]]. 
Wanneer de gebruiker vertrouwder is met het model, is het makkelijk om te weten waar bovenstaande data wordt aangevraagd binnen Vesta. Om deze reden wordt hierbij het pad gegeven waar bovenstaand data wordt ingelezen binnen de GeoDMS GUI, zodat duidelijk is wanneer het model deze data opvraagt binnen Vesta. Het pad voor bovenstaande data is de volgende:
Vesta/BronData/klimaat


