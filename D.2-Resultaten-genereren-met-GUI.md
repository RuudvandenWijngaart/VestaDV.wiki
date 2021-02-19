Nadat de startinstellingen en de toekomstinstellingen gedefinieerd zijn middels [[runfiles| D.1 Doorrekening van een run]], kunnen  resultaten gegenereerd worden. Een van de methodes om resultaten te generen is via de GUI met GeoDMS. Door te navigeren naar de [[TussenResultaten | C.9 TussenResultaten]] en [[Resultaten | C.10 Resultaten]] containers met de GUI kunnen snel specifieke resultaten opgevraagd worden. Met deze methode kan slechts een selectie van de resultaten worden weergegeven per modelrun. Voor een volledige uitleg over de containerstructuur van Vesta MAIS en hoe deze wordt weergegeven binnen GeoDMS, zie [[onderdeel C.0.3|C.0.3 Configuratiestructuur en de GUI]].

Op deze pagina wordt een stappenplan gepresenteerd voor het ophalen van de volgende resultaten: _welke regio's zijn op het restwarmtenet aangesloten in 2030?_ Dit is uiteraard een voorbeeld. Er kunnen vele andere resultaten gepresenteerd worden via de GUI.

## Stappenplan
De volgende stappen dienen doorlopen te worden:

1. Open de GeoDMS GUI en open de gewenste runfile (met de bijbehorende startinstellingen en toekomstinstellingen). In dit voorbeeld open we de standaard meegeleverde Referentie.dms.
2. Navigeer met de GUI naar de tussenresultaten voor 2030 volgens het pad: `Referentie\Tussenresultaten\R2_2030`.
3. In deze container worden alle tussenresultaten verwerkt. Omdat we geïnteresseerd zijn in de gebieden die restwarmte gebruiken navigeren we vervolgens naar: `GebiedsAllocatie\RestWarmte\GebruikRestwarmte`.
4. Na het openen van de variabele GebruikRestwarmte gaat met model rekenen. Na verloop van tijd presenteerd de GUI een kaart van Nederland met gearceerde gebieden zoals in het figuur hieronder. De gearceerde gebieden presenteren de gebieden die aangesloten zijn op een restwarmtebron.

De resultaten gegenereerd met de GUI (zowel kaarten als tabellen) kunnnen eventueel geexporteerd worden. Zie onderdeel [[onderdeel B.4|B.4 Tips voor de gebruiker]] voor meer informatie.

[[images/guiresultaten.jpg]]


