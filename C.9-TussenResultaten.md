* **Beschrijving:** In de container TussenResultaten start het model met het rekenen aan verduurzaming van de gebouwde omgeving. Per rekenstap (ookwel zichtjaar genoemd), worden de verschillende outputindicatoren zoals deze zijn opgesteld in de rekenschema's hier weergegeven. Het betreffen tussenresultaten. Dit zijn dus niet de hoofd outputindicatoren van het model. De tussenresultaten zijn resultaten van deelberekeningen die nodig zijn om de hoofd outputindicatoren te kunnen berekenen (zie daarvoor de [[resultaten container | C.10 Resultaten]]).

* **Locatie:** `/TussenResultaten/`

* **Hoe werkt het?:** Per zichtjaar worden hier de resultaten van alle tussenberekeningen weergegeven. Alle TussenResultaten zijn opvraagbaar om weer te geven in de GUI. Ook kan je tussenresultaten exporteren met de GUI, zie hiervoor [[onderdeel B.4|B.4 Tips voor de gebruiker]]. De tussenresultaten worden verschillend gepresenteerd, maar voornamelijk als 'Planregio' (standaard is dat een buurt), BO (individuele bebouwingsobject) of dimensieloos (voor presentatie van o.a. factoren waar het model mee rekent). Hieronder volgt een opsomming van enkele relevante TussenResultaten, inclusief GeoDMS paden, om je op weg te helpen in het wegwijs worden binnen de TussenResultaten.

## Relevante TussenResultaten
Voorbeeld zichtjaar 2030:

* Energielabel in het betreffende zichtjaar: `/TussenResultaten/R2_2030/BebouwingsComponenten/BestaandeWoning/BO/SchilLabel_rel`

* Totale Metervraag:
`/TussenResultaten/R2_2030/AllocatieResultaten/BestaandeWoning/Metervraag/totaal`

* Toegekende warmteoptie: `/TussenResultaten/R2_2030/AllocatieResultaten/BestaandeWoning/WarmteAllocatie`

Het model maakt veel gebruik van afgekorte variabelen om de resultaten te presenteren. Daardoor kan het soms lastig zijn om te interpreteren waar een afkoring voor staat. Een aantal afkortingen van variabelen worden gepresenteerd in [[onderdeel C.0.4|C.0.4 Naamgeving variabelen]]. Indien de afkorting niet te vinden kijk in [[onderdeel B.4|B.4 Tips voor de gebruiker]] voor handigheden met het achterhalen van de betekenis van variabelen.