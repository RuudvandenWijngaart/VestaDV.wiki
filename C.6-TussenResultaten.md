* **Beschrijving:** In de container TussenResultaten start het model met het rekenen aan verduurzaming van de gebouwde omgeving. Per zichtjaar, worden de verschillende outputindicatoren zoals deze zijn opgesteld in de rekenschema's hier weergegeven. Het betreft tussenresultaten, omdat de resultaten hier nog niet zijn geaggregeerd tot de niveau's van de [[standaardrapportages|E) Presentatie van resultaten]] die men met een [[batch-run|D.2 Rekenen met de batch procedure]] uit het model kan verkrijgen.

* **Locatie:** `/TussenResultaten/`

* **Hoe werkt het?:**

Per zichtjaar worden hier de resultaten van alle tussenberekeningen weergegeven. Alle TussenResultaten zijn opvraagbaar om weer te geven in de GUI, of weg te schrijven in een door u gewenst format. Voor het exporteren van data klikt u met de rechtermuisknop op het gewenst item en beweegt u richting Export Primary Data om vervolgens een bestandsformaat te kiezen. Hieronder volgt een opsomming van enkele relevante TussenResultaten, inclusief GeoDMS paden, om u op weg te helpen in het wegwijs worden binnen de TussenResultaten.

## Relevante TussenResultaten

Energielabel in het betreffende zichtjaar: `/TussenResultaten/J2020/BebouwingsComponenten/BestaandeWoning/energielabel/CurrValue`

Totale Metervraag:
`/TussenResultaten/J2020/Allocatie/BestaandeWoning/Metervraag/totaal`

Toegekende gebiedsoptie per buurt: `/TussenResultaten/J2020/StateNaAllocatie/GebiedsOptie`

Toegekende gebiedsoptie per object (BAG): `/TussenResultaten/J2020/Allocatie/BestaandeWoning/PlanRegioWarmteAllocatie`

Het model maakt  veel gebruik van afgekorte variabelen om de resultaten te presenteren. Daardoor kan het lastig zijn om te intrepeteren waar een afkoring voor staat. Een aantal afkortingen van variabelen worden gepresenteerd in [[A.3 Vesta glossary]]. Indien de afkorting niet te vinden is wordt aangeraden om zo'n variabele op te zoeken in de code. Dit kan door  de resultaten in de GUI te selecteren en Ctrl+E te klikken om de Crimson Editor te openen. De code wordt geopend op de plaats waar de variabele wordt berekend. Aan de hand van de berekening is af te leiden wat de afgekorte variabele betekent en in welke eenheid het wordt gepresenteerd.