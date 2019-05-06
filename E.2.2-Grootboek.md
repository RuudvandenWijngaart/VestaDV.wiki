Waar de [[Flowtabel|E.2.1 Flowtabel]] een overzicht geeft van de kosten stromen op een geaggregeerd niveau, wordt binnen het 'Grootboek' ingegaan op de kostenstromen voor verschillende actoren. Binnen het energiesysteem is een groot aantal actoren actief, om inzicht te krijgen in de effecten van beleid op het kostenplaatje van deze actoren is het 'Grootboek' ontworpen. Het 'Grootboek' is qua bestand significant groter dan de [[Flowtabel|E.2.1 Flowtabel]] vanwege de grote hoeveelheid transacties die worden berekend binnen het model. Deze transacties worden verzameld per actor, waarbij de kostenstromen uit eindelijk worden gepresenteerd in één grote tabel en diverse grafieken.

Net als voor de [[Flowtabel|E.2.1 Flowtabel]]  is er een sjabloon beschikbaar voor het ‘Grootboek’. Deze Grootboek-sjabloon is te vinden binnen de doc map op het Code tabblad van GitHub of via [Grootboek](https://github.com/RuudvandenWijngaart/VestaDV/blob/master/doc/170517_Grootboek_Utrecht_OpleggenLabels_Warmteprijs2euro.xlsm). Voor de verdere verwerking is het ook mogelijk deze ergens anders op de computer op te slaan.

# ReadMe
Deze heeft dezelfde opzet als het Readme tabblad van de [[Flowtabel|E.2.1 Flowtabel]]. Een verschil is wel dat er andere grafieken worden gegeneerd, met daarbij ook andere namen voor deze grafieken. Vandaar dat de namen in de kolommen L en K wel verschillen.

# Modeloutput
Hier wordt de ruwe data ingeplakt welke wordt gegenereerd binnen de merge files. Het gaat hier om 2 bestanden, namelijk 'mut_allflow.csv' en 'mut_bebouwing_allflow.csv'. Deze worden afzonderlijk weggeschreven binnen de originele Vesta output en de merge files zetten dit daarom ook weer om in 2 aparte csv-files. Om deze reden wordt deze data ook apart ingeplakt in het 'Grootboek'. De gegevens voor de gebouwde omgeving worden ingeplakt in kolom D, de overige gegevens worden ingeplakt in kolom A.
De instructies voor het inplakken van de data staan ook beschreven in het 'Readme' tabblad.

# Run sheets
Nu de ruwe data in de Excel file staat worden de Run sheets gebruikt. Deze sheets verzamelen de data uit het tabblad 'Modeloutput' en zetten de zichtjaren naast elkaar voor de verschillende actor-specifieke transacties. Op deze manier wordt per run een overzicht gegeven van de ontwikkeling in de tijd. Voor de verdere verwerking in het tabblad 'Vergelijking per zichtjaar' worden sommige transacties gesommeerd, omdat dit hetzelfde type transacties betreft.

# Vergelijking per zichtjaar
In deze sheet worden de geaggregeerde transacties weergegeven voor de verschillende runs. Hier wordt dus de data per run, per zichtjaar naast elkaar gezet waarna het mogelijk is om hier grafieken mee te maken. Hierbij is het belangrijk om te vermelden dat de teruggave van de heffingskorting in deze sheet wordt meegenomen, net als dat deze apart wordt meegenomen binnen de [[Flowtabellen|E.2.1 Flowtabel]]. Deze heffingskorting is nog niet in het model opgenomen en daarom wordt deze nog apart opgenomen in het 'Grootboek'.

# Figuren
Binnen het grootboek worden verschillende figuren automatisch gemaakt op basis van de modeloutput. Hieronder worden deze figuren genoemd en daarna ook kort beschreven.

1)	IActoren: Dit geeft een overzicht van de uitgaven door de eindgebruikers aan de verschillende actoren in de keten. Hier worden 3 runs weergegeven, het is mogelijk de runs aan te passen die weergegeven worden in het 'Readme' tabblad.

2)	UWoningGebr.excl: Dit geeft de energie uitgaven voor gebruikers van bestaande woningen, exclusief de vergoeding voor renovatie en huurverlaging.

3)	UWoningGebr.incl: Dit geeft de energie uitgaven voor gebruikers van bestaande woningen, inclusief de vergoeding voor renovatie en huurverlaging.

4)	UIWoningeigenaar: UItgaven en Inkomsten eigenaren van bestaande woningen.

5)	UWoning: UItgaven bestaande woningen 2050 (totaal van woningeigenaren -en gebruikers).

6)	UIWarmteleverancier: Uitgaven en inkomsten warmteleveranciers in 2050.

7)	UWijkdistributie: Uitgaven voor wijkdistributie in 2050.

8)	UGebiedsopties, Var: Uitgaven gerelateerd aan de verschillende gebiedsopties in 2050 gegeven een bepaalde run. De run weergegeven in deze grafiek kan worden aangepast in het 'Readme' tabblad.

9)	IAardgas: Inkomsten aardgassector, uitgesplitst naar levering gasverbruik, verbruiksafhankelijke inkomsten, vastrecht, aansluitbijdrage en bijstook.

10)	UIGasNetwerk: Uitgaven en Inkomsten voor het gasnet.

11)	IElektriciteit: Inkomsten elektriciteitssector, uitgesplitst naar levering elektriciteitsverbruik, vastrecht, verbruiksafhankelijk netwerkinkomsten, aansluitbijdrage en de levering WKO.

12)	UIElektriciteitsNetwerk, Var: Uitgaven en Inkomsten voor het elektriciteitsnet gegeven een bepaalde run. Het is mogelijk de weergegeven run aan te passen in het 'Readme' tabblad.

13)	IOverheid: Totale inkomsten van de overheid gerelateerd aan energie in de gebouwde omgeving.

14)	IEnergieheffing: Inkomsten vanuit de energieheffing, uitgesplitst naar de actor-specifieke transacties waar deze geheven wordt.

15)	IBTW: Inkomsten vanuit de BTW, uitgesplitst .
