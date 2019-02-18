Deze afkorting staat voor de Basisregistratie Adressen en Gebouwen en zoals de naam al zegt is dit een database met daarin alle Adressen en Gebouwen in Nederland. Deze database wordt gevuld doordat gemeentes de gegevens over adressen en gebouwen centraal beschikbaar stellen in de BAG database. Deze centrale BAG database wordt beheerd en landelijk ontsloten door het Kadaster. De BAG wordt gebruikt door verschillende organisaties voor verschillende doeleinden. Binnen Vesta wordt met name de ruimtelijke component van de BAG gebruikt voor de datamodel-objecten Pand (o.a. oppervlakte) en Verblijfsobject (o.a. functie).

De BAG is een omvangrijke database en niet al deze data wordt gebruikt bij het draaien van Vesta. Dit is één van de redenen dat het PBL voor Vesta gebruik maakt van de BAG-tool, een instrument ontwikkeld door ObjectVision en de VU om de relevante gegevens voor Vesta en andere ruimtelijke modellen uit de centrale BAG database te halen en te coverteren naar een bruikbaar formaat (fss) voor Vesta. In de BAG-tool wordt tevens informatie toegevoegd aangaande het woningtype op basis van de pandgeometrie en het aantal verdiepingen van het pand.
Voor meer informatie over de BAG zelf kunt u de volgende websites raadplegen:

https://www.basisregistratiesienm.nl/basisregistraties/adressen-en-gebouwen

https://www.kadaster.nl/bag

**Opzet bestand(en)**

De BAG wordt elke werkdag ge-update door de gemeenten en om deze reden kan de inhoud van de BAG elke dag iets wijzigen. In Vesta wordt gebruik gemaakt van de BAG gegevens van één bepaalde datum. Op dit moment is dit bijvoorbeeld 1 januari 2018. Op deze datum is er met behulp van de BAG-tool een zogenaamd ‘snapshot’ aangemaakt van de BAG voor dat moment. Deze snapshot is een vastlegging van de BAG op een bepaald moment, waarbij deze snapshot voor een langere tijd gebruikt kan worden voor de berekeningen. Deze snapshot neemt niet de dagelijkse veranderingen mee, maar deze dagelijkse veranderingen hebben, over het algemeen, niet direct grote invloed op de resultaten. De snapshots worden opgeslagen op de volgende locatie: SourceData/Vesta/BAG. Waarbij ze worden aangeduid met de datum waarop deze gemaakt zijn (zie figuur hieronder) volgens het datumformat: yyyymmdd.

[[images/BAG_opzet bestanden.jpg]]

Figuur 1: Locatie van de energiekentallenbestanden binnen Vesta
In de datum-folder staan de volgende folders/bestanden:

- **nummeraanduiding.fss: met adresgegevens van objecten ten behoeve van koppelingen e.d.**

- **pand.fss: Met informatie over polygoon-pandgeometrieën met o.a. het bouwjaar**

- **vbo.fss: Met informatie over de verblijfsobjecten (puntbestand) met o.a. de functie en het oppervlak.**

Voor panden is extra informatie gekoppeld die niet standaard in de BAG zit. Het gaat om het woningtype en om het aantal verdiepingen van een pand. Deze zijn in het snapshot proces in de BAG-tool gekoppeld. Voor informatie over de gebruikte datamodel-objecten zie onder andere:

https://www.kadaster.nl/documents/20838/87954/BAG+Verstrekkingen+producten-+en+dienstencatalogus  (figuur 4)

**GeoDMS containers**

De GeoDMS GUI geeft de opbouw van het Vesta model weer. De structuur, met daarin de volgorde van inlezen en rekenregels, worden beschreven in het onderdeel [[B.4 Run samenstelling]]. De GeoDMS is een manier om deze volgorde en rekenregels makkelijk weer te geven, en deze GUI wordt verder uitgelegd in het onderdeel [[C.2 Rekenen met de GUI procedure]]. 
Wanneer de gebruiker vertrouwder is met het model, is het makkelijk om te weten waar bovenstaande data wordt aangevraagd binnen Vesta. Om deze reden wordt hierbij het pad gegeven waar bovenstaand data wordt ingelezen binnen de GeoDMS GUI, zodat duidelijk is wanneer het model deze data opvraagt binnen Vesta. Het pad voor bovenstaande data is de volgende:

/Vesta/BronData/BAG

[[images/BAG_GeoDMS locatie.jpg]]

