* **Beschrijving:** De 'SharedInvoer' container bevat invoerdata die 'gedeeld kunnen worden door meerdere runsfiles' die als input door het model worden gebruikt om de modelberekeningen te maken. Het gaat voornamelijk om data die de beschikbaarheid van groengas en waterstofgas in Nederland beschrijven.

* **Locatie:** /Invoer

* **Hoe werkt het?:** In de container 'SharedInvoer' worden de volgende gedeelde invoerdata parameters ingesteld: 

1. Studiegebied: Zo kan je met Vesta MAIS slechts voor een bepaald gebied (bijvoorbeeld een gemeente) door rekenen, in plaats van heel Nederland. Om een selectie te maken gebruik hierbij de CBS buurt en gemeentecodes (GM0000, BU0000000000).
2. Keuzes om gevoeligheidsanalyses door te rekenen: Er zijn verschillende standaard gevoeligheidsanalyses opgenomen in Vesta MAIS die de gebruiker aan kan zetten.
3. Beschikbaarheid van groengas en waterstofgas: De gebruiker kan zelf instellen hoeveel groengas en waterstofgas beschikbaar is voor de gebouwde omgeving ten behoeve van de warmtevoorziening.

Deze invoerdata wordt gedeeld door meerdere runfiles. Dit heeft als voordeel dat je bijvoorbeeld verschillende scenario's (dus verschillende runfiles) door kan rekenen van een bepaald studiegebied. Gezien het studiegebied onderdeel van de de SharedInvoer is, blijft het studiegebied constant over de scenario's. Hierdoor kan je gemakkelijk verschillende scenario's vergelijken over een constant studiegebied.