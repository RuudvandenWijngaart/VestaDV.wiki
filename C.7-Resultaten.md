* **Beschrijving:** In de container Resultaten rekent het model de outputindicatoren door voor de standaardrapportages zoals deze zijn gedefinieerd. Net zoals bij de [[TussenResultaten|C.6 TussenResultaten]] zijn alle Resultaten beschikbaar per zichtjaar.

* **Locatie:** `/Resultaten`

* **Hoe werkt het?**

Genoemde resultaten kunnen in [[rapportage vorm|E) Presentatie van resultaten]] worden verkregen door middel van het uitvoeren van een [[batch-run|D.2 Rekenen met de batch procedure]]. Ook kan de data handmatig worden weggeschreven vanuit de GUI door middel van de exportfunctie, zie [[TussenResultaten|C.6 TussenResultaten]].

## Relevante Resultaten

De Nationale flowtabellen:  
`/Resultaten/StartJaar/InputOutput/NL/All/Flow/matrix/Table`
`/Resultaten/StartJaar/InputOutput/NL/All/Energy/matrix/Table` 
`/Resultaten/StartJaar/InputOutput/NL/All/CO2/matrix/Table`

Het model maakt  veel gebruik van afgekorte variabelen om de resultaten te presenteren. Daardoor kan het lastig zijn om te intrepeteren waar een afkoring voor staat. Een aantal afkortingen van variabelen worden gepresenteerd in [[A.3 Vesta glossary]]. Indien de afkorting niet te vinden is wordt aangeraden om zo'n variabele op te zoeken in de code. Dit kan door  de resultaten in de GUI te selecteren en Ctrl+E te klikken om de Crimson Editor te openen. De code wordt geopend op de plaats waar de variabele wordt berekend. Aan de hand van de berekening is af te leiden wat de afgekorte variabele betekent en in welke eenheid het wordt gepresenteerd.