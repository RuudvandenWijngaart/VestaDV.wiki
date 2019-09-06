In de geavanceerde analyse II gaan we zelf een run defineren met een afwijkende start- en toekomstjaar. Vervolgens gaan we deze zelfgemaakte run en de standaard 'referentie' run doorrekenen met de batch procedure. Tenslotte gaan we de resultaten van de zelf gemaakte run vergelijken met de resultaten van de Referentie run. Meer informatie over deze onderwerpen:
* Defineren van runfiles: [[D.1 Doorrekening van een toekomstscenario]]
* Veranderen van de toekomst jaren: [[C.4.4 DefaultInstellingen]]
* Uitvoeren van een batch-run: [[D.3 Resultaten genereren met batch procedure]]
* Resultaten verwerken in sjabloonboeken: [[E) Presentatie van resultaten]]

Probeer aan de hand van de opdracht eerst zelf opzoek te gaan naar de oplossing, met hulp van de Wiki. Indien hulp nodig is kan je kijken naar het onderdeel: Stappenplan. Hier wordt per stap uitgelegd welke handelingen vericht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

**Disclaimer: De Sjabloonboeken werken op dit moment niet correct. De visualisatie van de resultaten is daarom op dit moment niet mogelijk. Dit wordt binnenkort geüpdate. Een deel van de opdracht omvat het aanpassen van een toekomstjaar. Dit onderdeel wordt wederom binnenkort geüpdate.**

## Opdracht

Bereken twee runs door. Eén daarvan is de standaard 'referentie run'. De tweede run moet zelf aangemaakt worden. De tweede run heeft een afwijkende start- en toekomstjaar:

- Het startjaar heeft een hogere aansluitbijdrage
- Vanaf 2020 %label opdracht % (**To be updated**). 

Bereken de runs door en vergelijk de resultaten tussen de twee runs.

## Stappenplan

### Opstellen nieuwe run
1. Ga naar `C:\Vesta\PD\VestaDV-master\Runs`. Kopieer Referentie.dms en sla het .dms bestand op onder een nieuwe naam, bijv. NewRun.dms. 

2. Ga vervolgens naar `C:\Vesta\PD\VestaDV-master\Runs\DefaultSettings`. In deze map staan twee bestanden: basis.dms en toekomst.dms. Kopieer deze bestanden en sla ze op in dezelfde map met een nieuwe naam, bijv. basis2.dms en Toekomst2.dms.

3. Pas vervolgens in de runfile NewRun.dms met de crimson editor de volgende regels code aan:
   - Regel 14: verander 'Referentie' naar 'NewRun'. Hiermee passen we de naam van onze run aan.
   - Regel 29: verander 'Basis.dms' naar 'Basis2.dms'. NewRun haalt hiermee de nieuwe Basis2.dms op als startjaar.
   - Regel 30: verander 'Toekomst.dms' naar 'Toekomst2.dms'. NewRun haalt hiermee de nieuwe Toekomst2.dms op als toekomstjaar.
 
Nu hebben we ingesteld dat de aangemaakte  NewRun gebruikt maakt van de basis2.dms en toekomst2.dms files.

### Aanpassen aansluitbijdrage startjaar

1. Open de nieuwe aangemaakt basis2.dms met de Crimson Editor. Dit kan door te navigeren naar `C:\Vesta\PD\VestaDV-master\Runs\DefaultSettings\Basis2.dms`. Ook kan je met de GUI navigeren. Open met de GUI eerst de NewRun.dms als configuratie (locatie: `C:\Vesta\PD\VestaDV-master\Runs`). Navigeer met de GUI vervolgens naar het pad: `NewRun/Invoer/DefaultSettings/Basis`. Open de variabele met de Crimson Editor (ctrl+E).

2. Ga opzoek naar de container waar de aansluitbijdrage wordt gedefineerd. Tip: met ctrl+F kan je gemakkelijk door de code zoeken. Op regel 543 wordt de container aansluitbijdrage gedefineerd. Op regel 545 wordt een waarde toegekend. Pas deze waarde aan en sla de wijzigingen op.

### Aanpassen %labelopdracht% toekomstjaar
(**To be Updated**)

### Resultaten generen met een batchrun
1. Open RunList.bat (locatie: `C:\Vesta\PD\VestaDV-master\batch`) met een tekstverwerker, bijvoorbeeld notepad. Standaard staat de Referentie run al gedefineerd in het script. Echter, we moeten onze nieuwe NewRun nog toevoegen. Voeg de volgende regels code toe:

- `Call Imp\RunOneInstance.bat NewRun          /Resultaten/Exports/GenerateAllIndicatoren`
- `Call Imp\RunOneInstance.bat NewRun          /Resultaten/Exports/GenerateAllAlloc`

Sla de wijzingen op.

2. Open RunAll.bat (locatie: `C:\Vesta\PD\VestaDV-master\batch`) met een tekstverwerker, bijvoorbeeld notepad. Defineer op de 2e regel waar de resultaten moeten worden weggeschreven; bijvoorkeur is dat C:\Vesta\LD.

### Resulten presenteren in Sjabloonboeken
(**To be Updated**)
