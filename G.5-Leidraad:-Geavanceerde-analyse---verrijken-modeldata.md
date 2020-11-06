In de Leidraad geavanceerde analyse gaan we de modeldata verrijken voor lokale analyse. Daarvoor gebruiken wederom de GUI. In onderdeel [[D.2 Resultaten genereren met GUI]] wordt in stappen uitgelegd hoe het model bestuurd kan worden met de GUI. Gebruik dit stappenplan als hulpmiddel om te zoeken waar de invoerdata in het 'Leidraad' model zit, zodat we deze kunnen verrijken met lokale data.

Probeer aan de hand van de opdracht zelf opzoek te gaan waar de invoerdata wordt ingelezen in het model, en waar deze aangepast kan worden. Indien hulp nodig is kan je kijken naar het onderdeel: Stappenplan. Hier wordt per stap uitgelegd welke handelingen verricht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

## Opdracht
De Startanalyse is een analyse uitgevoerd op het niveau van Nederland, gebruik makend van nationale (gemiddelde) data. Om specifieke uitspraken te doen op gemeente niveau is verrijking met lokale data noodzakelijk. In deze opdracht doen we onderzoek naar de gemeente Utrecht, en verrijken we het model met (dummy) lokale data.

- Pas het studiegebied aan naar de gemeente Utrecht
- Verlaag de onderhoudskosten voor warmte-overdrachtsstations (WOS)
- Verhoog de kosten voor het verzwaren van de elektriciteitsaansluitingen
- Voeg een nieuwe biomassa centrale toe aan de rand van de stad met een vermogen van 50MWth



## Stappenplan

### Groengas
1. Open een willekeurig runfile met de GUI, bijvoorbeeld S1a_B_LuchtWP.dms. _Noot: de Startanalyse aannames worden aangeroepen door alle runfiles (lees sub-strategieën, daarom maakt het niet uit welke runfile je opent._

2. Navigeer met de GUI naar de container 'SharedInvoer'. Open vervolgens de variabele 'MaxVolume_GG' met de Crimson editor (Ctrl+Alt+E).

3. In de Crimson editor kan je vervolgens op regel 49 het maximale beschikbare volume groengas aanpassen; `1650000000[units/m3]`

### Waterstof
1. Open een willekeurig runfile met de GUI, bijvoorbeeld S1a_B_LuchtWP.dms. _Noot: de Startanalyse aannames worden aangeroepen door alle runfiles (lees sub-strategieën, daarom maakt het niet uit welke runfile je opent._

2. Navigeer met de GUI naar de container 'SharedInvoer'. Open vervolgens de variabele 'MaxVolume_HH' met de Crimson editor (Ctrl+Alt+E).

3. In de Crimson editor kan je vervolgens op regel 48 het maximale beschikbare volume waterstof aanpassen; `1200000000[units/m3]`

_Tip: als je rekent met een studiegebied, houdt dan rekening mee dat de groengas en waterstof beschikbaarheid geschaald dienen te worden naar de omvang van je studiegebied._

4. Tot slot, doorloop de batchrun procedure zoals beschreven in onderdeel [[F.4 Uitvoeren van een run met de Leidraad versie]] om te onderzoeken hoe de toewijzing van de 'gas strategieën' S4 en S5 veranderen voor buurten in Nederland.
