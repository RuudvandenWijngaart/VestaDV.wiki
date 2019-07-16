De flowtabel geeft een overzicht van de geaggregeerde stromen voor energie, kosten, CO2-emissies en luchtemissies binnen de gebouwde omgeving. Het sjabloon voor de flowtabel is een .xlsm bestand welke te vinden is in `%ProjDataDir%\doc\Eerdere bestanden mergePY`. Voor de verdere verwerking is het ook mogelijk om dit bestand ergens anders op de computer op te slaan. In deze beschrijving wordt eerst ingegaan op de flowtabellen voor energie, kosten en CO2 en later op de toevoeging van luchtemissies. 

Met de verdere ontwikkeling van Vesta zijn de Flowtabellen aangepast ten opzichte van de Flowtabellen in Vesta 3.1. Mocht de gebruiker Vesta 3.1 nog hanteren, de toelichting voor deze tabellen is terug te vinden in documentatie van de OpenSource Vesta-documentatie in onderdeel [[G) Documentatie Vesta wiki-versies]]. De flow-tabellen voor energie, kosten en CO2 zijn een stuk uitgebreider in de versies na Vesta 3.1 en bevatten daarom ook veel meer (gedetailleerde) informatie. Om deze gedetailleerde informatie weer te geven was het niet meer mogelijk om hetzelfde format aan te houden voor de flowtabellen van energie, kosten en CO2 (zoals in Vesta 3.1). Elke flowtabel heeft nu zijn eigen format, waarbij in elke tabel de stromen worden aangeven van actor A naar actor B. Per flowtabel heeft dit een andere interpretatie:
-	Energie: Bij een positief getal levert de actor aan de linkerkant van de tabel (rij-actor) energie aan de actor aan de bovenkant van de tabel (kolom-actor). Bij een negatief getal vraagt de rij-actor energie van de kolom-actor.
-	Kosten: Bij een positief getal ontvangt de rij-actor dit bedrag van de kolom-actor, bij een negatief getal betaalt de rij-actor dit bedrag aan de kolom-actor
-	CO2: Bij een positief getal is het de uitstoot gerelateerd aan de uitstoot van de kolom-actor gerelateerd aan het transformatieproces genoemd in de rij-actor. Bij een negatief getal is dit de voorkomen uitstoot van de kolom-actor gerelateerd aan het transformatieproces genoemd in de rij-actor. 

Bovenstaande tabellen zijn te vinden in het tabblad ‘MO, Costs, CO2 & Energy’ binnen het bestand Flowtabel sjabloon. Dit tabblad bevat de ruwe output afkomstig van [[merge-batch files|E.1 Samenvoegen Resultaten]]. Hoe de data ingeplakt moet worden staat beschreven in de flowtabel zelf in het tabblad ‘ReadMe’. Vervolgens wordt de data verwerkt in de verschillende tabbladen (hieronder beschreven), waarbij het doel is om een snel overzicht te krijgen van de bovenstaande onderwerpen. Om deze reden worden deze tabellen veel gebruikt voor de eerste ‘sanity’ check van Vesta.

Om een indruk te geven van de opzet van de template geven we hierbij een korte beschrijving van de verschillende tabbladen.

## Readme
In het Readme-tabblad worden de algemene uitgangspunten van de runs weergegeven. Bovenaan staat het kopje ‘Metadata’, welke achtergrondinformatie geeft over de gebruikte informatie binnen de run, zoals de GeoDMS versie of de Sourcedata. Hierna volgen enkele korte beschrijvingen van de runs en de naam van de run zoals deze wordt gebruikt in de verschillende grafieken, beschreven in het kopje ‘Beschrijving runs’. Vervolgens wordt een korte toelichting gegeven op hoe de data moet worden ingeplakt in de tabbladen “MO, Costs, CO2 & Energy” en “MO, Air Emissions” in het kopje ‘Beschrijving van inplakken modelresultaten’. Als laatste wordt een overzicht gegeven van de instellingen zoals ze worden meegenomen per run, deze instellingen staan onder ‘Uitgangspunten en bevindingen van de WLO scenario's’. 

Binnen de Excel file worden een aantal definities gehanteerd, welke hier kort worden toegelicht: 

* Setnaam: Dit is de naam die gebruikt wordt om de verzameling van runs te beschrijven. Bijvoorbeeld wanneer er runs worden vergeleken met verschillende discontovoeten, dan is een logische setnaam 'Discontovoeten'. 
  * De setnaam wordt ingesteld in Cel B2 op het 'Readme' tabblad
* Complete Runnaam: Dit is de naam voor de run zelf, zoals deze wordt weggeschreven in de `%ProjDataDir%/Runs` map. Deze naam wordt ook opgenomen in de merge-batch files en is daarom ook te vinden in de 'flow.csv' (binnen de file is dit onderaan de tabel voor elk zichtjaar te vinden). Deze run naam wordt binnen de sjabloon 'Flowtabel' niet gebruikt, maar voor de documentatie en de transparantie is het goed om deze runnaam wel actueel te houden.
  * De complete runnamen kunnen worden ingevoerd in de cellen C10:G10
* Runnaam, zoals gebruikt in grafieken: Dit is de runnaam zoals deze wordt gebruikt binnen de grafieken, deze namen kunnen dus anders zijn dan de complete runnaam. 
  * De runnamen voor de grafieken kunnen worden ingesteld in de cellen C16:G16

## Opzet Doc
Binnen het tabblad ‘Opzet Doc’ wordt ingegaan op de algemene opzet van het Excel-bestand, waarbij een overzicht wordt gegeven van de verschillende tabbladen. Per tabblad wordt een korte toelichting gegeven. Daarnaast worden er in de gehele Excel file verschillende kleuren gebruikt om bepaalde typen data aan te geven. In het Opzet Doc wordt een toelichting gegeven op de betekenis van deze kleuren. Als laatste wordt een toelichting gegeven op de algemene opzet van de OT-tabbladen en de Graph-tabbladen, die zijn aangemaakt voor de verschillende categorieën (kosten, energie, CO2 en luchtemissies).

## MO, Costs, CO2 & Energy
In dit tabblad wordt de modeloutput voor kosten, energie en CO2 gekopieerd. De data hiervoor is afkomstig vanuit 'flow.csv'  welke wordt aangemaakt met de merge file. De stappen die moeten worden gezet om de data in te plakken in deze sheet worden beschreven in het tabblad 'Readme'.

## MO, Air Emissions
Nieuw in de versies na Vesta 3.1 is dat de luchtemissies binnen de gebouwde omgeving ook meegenomen worden in de modellering. Hierbij is het wel belangrijk om te vermelden dat de luchtemissies gerelateerd aan houtkachels niet binnen het model zelf meegenomen worden. 

## OT-tabbladen
Zoals eerder gezegd zijn er 3 verschillende flowtabellen, namelijk kosten (costs), energie (energy) en CO2. De flowtabellen geven een overzicht van de situatie op deze 3 onderwerpen op een geaggregeerde schaal (in het geval van de voorbeeldberekeningen). De data hiervan is direct afkomstig vanuit de modeloutput, alleen wordt het hier per onderwerp wat overzichtelijker neergezet. 

De data wordt op twee verschillende manieren weergegeven, namelijk binnen de OT-tabbladen en de Graph-tabbladen. Zoals de naam van het tabblad al zegt wordt de data binnen de Graph-tabbladen weergegeven door middel van een grafiek, waarbij binnen de OT-tabbladen de data in tabelvorm worden weergegeven. Hierbij geven de tabellen in de OT-tabbladen wel een gedetailleerder beeld van de ontwikkelingen binnen de verschillende flow-categorieën dan de grafieken. De Graph-tabbladen worden later in meer detail besproken. 

Omdat er voor elke flow-categorie ook een OT-tabblad is zijn er vier verschillende OT-tabbladen, namelijk:
-	OT, Energy
-	OT, CO2
-	OT, Costs
-	OT, Aemissions

In elk van deze tabbladen wordt de ruwe modeloutput verzameld in compactere en meer overzichtelijke tabellen. Hierbij volgen de verschillende OT-tabellen ongeveer dezelfde opzet (beschreven in Opzet Doc). 
Binnen de versies na Vesta 3.1 is het mogelijk om de volgorde van actoren aan te passen waarin deze worden weggeschreven binnen de output resultaten. Dit is mogelijk binnen de Transformations.dms file, waarbij het mogelijk is om de tabel uitvoer van Vesta zo aan te passen dat deze het beste uitkomt met de wensen van de gebruiker. Om ervoor te zorgen dat de flow-tabellen goed blijven werken ondanks dat de volgorde van actoren anders is ingesteld is er een extra stap opgenomen in de dataverwerking binnen de OT-tabbladen. Dit betreft de stap ‘Verwerking van de verschillende volgorde-instellingen voor de flow-tabellen’, waarbij de volgorde van de actoren wordt vastgelegd en flexibel gemaakt voor de Index-functionaliteit die veel wordt gebruikt binnen de OT-tabbladen.

Mocht de gebruiker beslissen om de actoren in een andere volgorde terug te laten komen dan moet de gebruiker de volgorde ook aanpassen in de lichtblauwe cellen binnen de verschillende OT-tabbladen. Dit is mogelijk door de actoren welke worden genoemd in een tabel voor het zichtjaar 2020 te kopiëren vanuit het tabblad ‘MO, Costs, CO2 & Energy’ naar de lichtblauwe cellen voor de kolommen en de rijen. Wanneer de gebruiker dit zo gedaan heeft dat de volgorde overeenkomt met de volgorde die hijzelf heeft ingesteld dan zullen de flowtabellen weer op de goede manier gevuld worden.

## Graph-tabbladen
Waar de OT-tabbladen een vrij gedetailleerd overzicht geven van de verschillende flow-categorieën, geven de Graph-tabbladen snel inzicht in de grote lijnen van de verschillende runs. Hierbij worden de resultaten weergeven op een hoog aggregatieniveau, waarbij snel een vergelijking gemaakt kan worden tussen verschillende varianten. Hierbij worden de grafieken die beschikbaar waren binnen de verwerkingssjabloon van Vesta 3.1 wederom aangemaakt en daarnaast zijn nog enkele grafieken toegevoegd. Verder is het nu veel makkelijker om als gebruiker zelf grafieken toe te voegen op basis van de OT-tabbladen. Net als voor de OT-tabbladen zijn de Graph-tabbladen ook aangemaakt voor elke flow-categorie. Dit resulteert in de volgende Graph-grafieken:
-	Graph, Energy
-	Graph, CO2
-	Graph, Costs
-	Graph, Aemissions
