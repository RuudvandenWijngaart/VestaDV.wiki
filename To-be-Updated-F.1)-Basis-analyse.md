In de basis analyse gaan we middels de GUI resultaten genereren. In onderdeel [[D.2 Resultaten genereren met GUI]] wordt uitgebreid in stappen uitgelegd hoe het model bestuurd kan worden met de GUI. Gebuik dit stappenplan als hulpmiddel om tot de gewenste resultaten te komen in deze UseCase. In de basis analyse brengen we de kennis uit onderdeel D.2 in de praktijk doormiddel van een opdracht.

## Opdracht
Presenteer de volgende resultaten:
- Welke gebieden in Nederland krijgen de Geothermie-optie toegewezen in het jaar 2050.

- Op welke plekken in Nederland is de ondergrond van WKO geschikt.

## Resultaten
Hieronder worden de resultaten (antwoorden van de opdrachten) gepreseteerd. De screenshots presenteren de eindbeelden (met Vesta MAIS v3.4). Deze eindbeelden kan je gebruiken om te controleren of je de juiste resultaten presenteerd. Onder de afbeeldingen staan een aantal hulpstappen beschreven, mocht de gebruiker er niet direct uit komen. Onder de hulpstappen staat de betreffende locatie van de resultaten, het antwoord van de opdracht. Echter, de uitdaging van deze opdracht is om zelf te kunnen navigeren naar het pad. Gebruik de hulpstappen en de locatie dan ook als naslagwerk als het niet lukt om zelf te navigeren naar de resultaten.


### Geothermie
**Eindbeeld**:

[[images/usecasebasis_geothermie.jpg]]

**Hulpstappen**:
* We zijn geïnteresseerd in de _gebieden_ die geothermie krijgen. We willen dus resultaten op planregio-niveau. Dit type resultaat staat in de TussenResultaten Container.
* Binnen de geothermie TussenResultaten staan drie variabelen die opelkaar lijken qua naam. Deze drie variabelen kunnen mogelijk onze gewenste resultaten presenteren. Echter, welke van deze drie moeten wij hebben? Kijk in de code (schakelen van GUI naar Crimson Editor) om te zien hoe de drie variabelen berekend worden, om vervolgens de juiste variabele te selecteren.

**Locatie**: 
* `Referentie/Tussenresultaten/R4_2050/GebiedsAllocatie/GeoThermie/GebruikOptie`

### WKO
**Eindbeeld**:

[[images/usecasebasis_wko.jpg]]

**Hulpstappen**:
* We zijn geïnteresseerd in de plekken in Nederland waar ondergrond geschikt is voor WKO. Vesta MAIS is een ruimtelijk rekenmodel. Het model is economische rendabiliteit van WKO doorrekend, met de randvoorwaarde dat WKO technische mogelijk is. Dat 