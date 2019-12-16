In de geavanceerde analyse II gaan we zelf een run definiëren met een afwijkende start- en toekomstjaar. Vervolgens gaan we deze zelfgemaakte run en de standaard 'referentie' run doorrekenen met de batch procedure. Ten slotte gaan we de resultaten van de zelf gemaakte run vergelijken met de resultaten van de Referentie run. Meer informatie over deze onderwerpen:
* Defineren van run files: [[D.1 Doorrekening van een run]]
* Veranderen van de toekomst jaren: [[C.5.5 DefaultInstellingen]]
* Uitvoeren van een batch-run: [[D.3 Resultaten genereren met batch procedure]]
* Resultaten verwerken in sjabloonboeken: [[E) Presentatie van resultaten]]

Probeer aan de hand van de opdracht eerst zelf opzoek te gaan naar de oplossing, met hulp van de Wiki. Indien hulp nodig is kan je kijken naar het onderdeel: Stappenplan. Hier wordt per stap uitgelegd welke handelingen verricht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

**Disclaimer: De Sjabloonboeken werken op dit moment niet correct. De visualisatie van de resultaten is daarom op dit moment niet mogelijk. Dit wordt binnenkort geüpdate.**

## Opdracht

Bereken twee runs door. Eén daarvan is de standaard 'referentie run'. De tweede run moet zelf aangemaakt worden. De tweede run heeft een afwijkende start- en toekomstjaar:

- Het startjaar heeft een hogere aansluitbijdrage
- Vanaf 2020 is de optie Restwarmte niet meer mogelijk
- Vanaf 2040 is de optie BioWKK niet meer mogelijk 

Bereken de runs door en vergelijk de resultaten tussen de twee runs.

## Stappenplan

### Opstellen nieuwe run
1. Ga naar `%ProDir%\Runs`. Kopieer Referentie.dms en sla het .dms bestand op onder een nieuwe naam, bijv. NewRun.dms. 

2. Ga vervolgens naar `%ProDir%\Runs\DefaultSettings`. In deze map staan twee bestanden: Basis.dms en Toekomst.dms. Kopieer deze bestanden en sla ze op in dezelfde map met een nieuwe naam, bijv. BasisNR.dms en ToekomstNR.dms.

3. Pas vervolgens in de runfile NewRun.dms met de Crimson editor de volgende regels code aan:
   - Regel 14: verander 'Referentie' naar 'NewRun'. Hiermee passen we de naam van onze run aan.
   - Regel 54: verander 'Basis.dms' naar 'BasisNR.dms'. NewRun haalt hiermee de nieuwe BasisNR.dms op als basisjaar (met container Basis).
   - Regel 55: verander 'Toekomst.dms' naar 'ToekomstNR.dms'. NewRun haalt hiermee de nieuwe ToekomstNR.dms op als toekomstjaar (met container Toekomst).
 
Nu hebben we ingesteld dat de aangemaakte  NewRun gebruikt maakt van de BasisNR.dms en ToekomstNR.dms files.

### Aanpassen aansluitbijdrage basisjaar

1. Open de nieuwe aangemaakt BasisNR.dms met de Crimson Editor. Dit kan door te navigeren naar `%ProjDir%\Runs\DefaultSettings\BasisNR.dms`. Ook kan je met de GUI navigeren. Open met de GUI eerst de NewRun.dms als configuratie (locatie: `%ProDir%\Runs`). Navigeer met de GUI vervolgens naar het pad: `NewRun/Invoer/DefaultSettings/Basis`. Open de variabele met de Crimson Editor (ctrl+E).

2. Ga opzoek naar de container waar de aansluitbijdrage wordt gedefinieerd. Tip: met Ctrl+F kan je gemakkelijk door de code zoeken. Op regel 376 wordt de container Aansluitbijdrage gedefinieerd. Op regel 378 wordt een waarde toegekend. Pas deze waarde aan en sla de wijzigingen op.

### Aanpassen Restwarmte optie vanaf 2020
1. Open de nieuwe aangemaakt ToekomstNR.dms met de Crimson Editor. Dit kan door te navigeren naar `%ProDir%\Runs\DefaultSettings\ToekomstNR.dms`. Ook kan je met de GUI navigeren. Open met de GUI eerst de NewRun.dms als configuratie (locatie: `%ProjDir%\Runs`). Navigeer met de GUI vervolgens naar het pad: `NewRun/Invoer/DefaultSettings/Toekomst`. Open de variabele met de Crimson Editor (ctrl+E).

2. Vesta MAIS werkt met een overerving structuur. Dat betekent dat de instellingen in het basisjaar worden overgenomen in het toekomstjaar (overerven), behalve voor de instellingen die specifiek gedefinieerd zijn in het toekomstjaar. De instellingen in het toekomstjaar overschrijven daarmee de basisjaar instellingen. Ga in ToekomstNR.dms op zoek naar de container GebiedsOpties. Standaard worden de gebiedsopties aangeroepen in `Stap_1`.  Verwijder de Restwarmte optie (regel 72). Pas vervolgens de parameter Aantal (regel 70) om het aantal opties te definiëren (aantal 7). Ten slotte dient de optelling van alle opties aangepast worden (van optie 1 tot optie 7).

3. Controleer in de runfile (NewRun.dms) of Stap_1 (waarin de aanpassing is gemaakt om geen Restwarmte meer te gebruiken) wordt aangeroepen in 2020 (regel 66: 'container R1_2020:= DefaultInstellingen/Toekomst/Stap_1;`).

### Aanpassen BioWKK optie vanaf 2040
1. Om nogmaals een verandering in de toekomst door te voeren moeten we nogmaals een toekomstjaar defineren. Kopieer het bestand ToekomstNR.dms en geeft het de naam ToekomstNR2.dms. ToekomstNR2.dms dient wederom in de volgende map geplaatst te worden: `C:\Vesta\PD\VestaDV-master\Runs\DefaultSettings`.

2. Open de runfile (NewRun.dms) met de Crimson Editor. Vervolgens moeten we de nieuwe toekomstfile inladen. Dit doe je door onder de container DefaultInstellingen de volgende code toe te voegen: '#include <%projDir%/Runs/DefaultSettings/ToekomstNR2.dms`. Ga vervolgens naar de container R3_2040 en roep een nieuwe toekomstjaar op als volgt: 'container R3_2040 := DefaultInstellingen/Toekomst2'.

3. Open de nieuw aangemaakte ToekomstNR2.dms met de Crimson Editor. Hernoem de container Toekomst op regel 14 naar: `container Toekomst2` (afhankelijk van de gebruikte naam in de runfile). Toekomst2 gaat verder met de instellingen van Toekomst. Dit betekend dat regel 14 als volgt moet worden ingesteld: `container Toekomst2 := Toekomst. 

4. We gaan vervolgens de instellingen in ToekomstNR2.dms verander met de Crimson Editor. De veranderingen die we in de container Toekomst2 defineren overschijven de instellingen in de container Toekomst. Omdat we in 2040 geen veranderingen gaan doorvoeren in de schillabels mag de container RuimtelijkeVraag verwijderd worden (regel 16 t/m 54). In de container Gebiedsopties verwijder je de BioWKK optie. De Restwarmte optie is (indien de handelingen juist zijn uitgevoerd) al verwijderd. Pas de parameter Aantal aan naar het betreffende aantal (9). Zorg ervoor dat de nummering van de gebiedsopties oploopt.

### Resultaten generen met een batchrun
1. Open RunList.bat (locatie: `C:\Vesta\PD\VestaDV-master\batch`) met een tekstverwerker, bijvoorbeeld notepad. Standaard staat de Referentie run al gedefineerd in het script. Echter, we moeten onze nieuwe NewRun nog toevoegen. Voeg de volgende regels code toe:

- `Call Imp\RunOneInstance.bat NewRun          /Resultaten/Exports/GenerateAllIndicatoren`
- `Call Imp\RunOneInstance.bat NewRun          /Resultaten/Exports/GenerateAllAlloc`

Sla de wijzingen op.

2. Open RunAll.bat (locatie: `C:\Vesta\PD\VestaDV-master\batch`) met een tekstverwerker, bijvoorbeeld notepad. Defineer op de 2e regel waar de resultaten moeten worden weggeschreven; bijvoorkeur is dat C:\Vesta\LD.

### Resulten presenteren in Sjabloonboeken
(**To be Updated**)
