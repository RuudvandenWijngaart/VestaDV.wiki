In de Leidraad basis analyse gaan we middels de GUI specifieke aannames binnen de Startanalyse aanpassen. In onderdeel [[D.2 Resultaten genereren met GUI]] wordt in stappen uitgelegd hoe het model bestuurd kan worden met de GUI. Gebruik dit stappenplan als hulpmiddel om te zoeken waar de Startanalyse aannames in het 'Leidraad versie' model zitten.

Probeer aan de hand van de opdracht zelf opzoek te gaan naar hoe de aannames veranderd kunnen worden. Indien hulp nodig is kan je kijken naar het onderdeel: Stappenplan. Hier wordt per stap uitgelegd welke handelingen verricht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

## Opdracht
De beschikbaarheid van duurzame gassen is niet oneindig in Nederland. Het model rekent met een maximale beschikbare volume groengas en waterstof wat gebruikt kan worden om buurten te verwarmen. In deze opdracht veranderen we de aannames in het model die beperken hoeveel duurzame gassen we kunnen gebruiken in Nederland:

- Verhoog het beschikbare volume groengas met 10%
- Verlaag het beschikbare volume waterstof met 20%


## Stappenplan

### Groengas
1. Open een willekeurig runfile met de GUI, bijvoorbeeld S1a_B_LuchtWP.dms. _Noot: de Startanalyse aannames worden aangeroepen door alle runfiles (lees sub-strategieën, daarom maakt het niet uit welke runfile je opent._

2. Navigeer met de GUI naar de container 'SharedInvoer'. Open vervolgens de variabele 'MaxVolume_GG' met de Crimson editor (Ctrl+Alt+E) (zie figuur hieronder hoe je naar dit pad navigeert).

3. In de Crimson editor kan je vervolgens op regel 49 van SharedInvoer.dms het maximale beschikbare volume groengas aanpassen; `1650000000[units/m3]`

_GUI pad groengas beschikbaarheid_

[[images/Usecase_Leidraad_GG.jpg]]

### Waterstof
1. Open een willekeurig runfile met de GUI, bijvoorbeeld S1a_B_LuchtWP.dms. _Noot: de Startanalyse aannames worden aangeroepen door alle runfiles (lees sub-strategieën, daarom maakt het niet uit welke runfile je opent._

2. Navigeer met de GUI naar de container 'SharedInvoer'. Open vervolgens de variabele 'MaxVolume_HH' met de Crimson editor (Ctrl+Alt+E).

3. In de Crimson editor kan je vervolgens op regel 48 van SharedInvoer.dms het maximale beschikbare volume waterstof aanpassen; `1200000000[units/m3]`

_Tip: als je rekent met een studiegebied, houdt dan rekening mee dat de groengas en waterstof beschikbaarheid geschaald dienen te worden naar de omvang van je studiegebied._

Als je deze stappen hebt gevolgd moet je SharedInvoer.dms bestand er als volgt uitzien, zie figuur hieronder:

[[images/Usecase_Leidraad_sharedinvoer.jpg]]

Tot slot, doorloop de batchrun procedure zoals beschreven in onderdeel [[F.4 Uitvoeren van een run met de Leidraad versie]] om te onderzoeken hoe de toewijzing van de 'gas strategieën' S4 en S5 veranderen voor buurten in Nederland.


