In de Leidraad geavanceerde analyse II gaan we de runs en rekenstappen aanpassen. De runs en rekenstappen van de Leidraad-versie werken anders dan die van de default-versie. De runs en rekenstappen in de Leidraad-versie zijn gekoppeld aan de strategieën in de Leidraad. Zie [[F.2 Het gebruik van Vesta MAIS in de Startanalyse]] voor meer informatie hoe de Leidraad-versie rekent. Deze usecase helpt de gebruiker om beter te begrijpen hoe de strategieën zijn verwerkt als separaten runs in het Vesta MAIS-model.

Probeer aan de hand van de opdracht zelf opzoek te gaan waar de invoerdata wordt ingelezen in het model, en waar deze aangepast kan worden. Indien hulp nodig is kan je kijken naar het onderdeel: Stappenplan. Hier wordt per stap uitgelegd welke handelingen verricht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

## Opdracht
-	Welke isolatiedoel rekent de Startanalyse standaard door voor de strategieën met MT-restwarmte? Verklaar (met modelcode) aan de hand van de gebouwopties die worden aangeroepen in de runs.
-	Verander het isolatiedoel voor woningen van strategie S2a naar schillabel C.
-	Als we zicht willen hebben op specifieke tussenresultaten van de referentiesituatie waarbij het warmtenet nog niet wordt uitgelegd en waarbij nog niet wordt geïsoleerd, waar moet ik dan heen in het model?

## Stappenplan
### Verklaren isolatieniveau ’s
1. Er zijn twee runfiles die de strategieën representeren voor MT-restwarmte: S2a en S2d. Elke strategie heeft zijn eigen runfile. Open bijv. de runfile S2a met de Crimson editor via de folder: `%ProDir%\Runs\S2a_B_Restwarmte.dms`. Het isolatiedoel staat al in de naam van de runfile, echter we gaan het verklaren met de modelcode.
2. In de runfile zien we onder de container SpecifiekeInstellingen welke instellingen er per rekenstap worden doorgerekend. In de 3e rekenstap (R3_2030) worden in de Leidraad-versie altijd de isolatiemaatregelen en warmtetechnieken opgelegd. Op Regel 62 zien we dat in R3_2030 de ‘Defaultsettings/Rekenstap_allesB_restwarmte/Stap1’ aan instellingen worden opgelegd.

[[images/runfileleidraad.jpg]]

3. Defaultsettings voor de rekenstappen van de verschillende runfiles zijn opgeslagen in de DefaultSettings folder. Open het volgende bestand met de Crimson editor om de defaultsettings van runfile S2a voor rekenstap 3 te openen: `%ProDir%\Runs\DefaultSettings\Rekenstap_allesB_restwarmte.dms`. In dit bestand zien we dat de gebouwopties voor NaarB (isoleren naar schillabel B) wordt toegepast op bestaande woningen (regel 37) en bestaande utiliteit (regel 45). Daarnaast zien we onder de container gebiedsopties dat restwarmtenetten worden meegenomen in de instellingen (regel 59). Met dit bestand kunnen we verklaren dat in strategie S2a isolatiedoel B wordt gehanteerd met restwarmtenetten.

[[images/defaultsettingsrestwarmte.jpg]]

### Veranderen isolatiedoel
1. Zie opdracht ‘Verklaren isolatieniveau‘s’ om te navigeren naar het bestand waar de instellingen voor het isolatiedoel worden gedefinieerd (open het volgende bestand met de Crimson editor: `%ProDir%\Runs\DefaultSettings\Rekenstap_allesB_restwarmte.dms`).
2. Verander de gebouwoptie onder de container BestaandeWoning naar het beoogde isolatiedoel: 'NaarC_w' op regel 37.
3. Zorg ervoor dat er ook daadwerkelijk een gebouwoptie is die het isolatiedoel naar schillabel C beschrijft voor woningen, met de naam ‘NaarC_w’. Zie [[G.4 Default   Geavanceerde analyse III   Aanpassen en aanmaken warmtetechnieken]] voor meer informatie over het wijzigen en aanmaken van gebouwopties.
_Let op, het wijzigen van het isolatiedoel zorgt er niet voor dat de naamgeving van bepaalde bestanden (zoals de runfile S2a_B_Restwarmte) mee verandert (bijv. S2a_C_restwarmte). Dit kan verwarrend zijn. De gebruiker kan de naamgeving van de bestanden aanpassen. Maar deze handeling is niet aan te raden, omdat bestanden steeds (met hun naam) worden doorgelinkt naar velen andere bestanden._ 

### Referentie tussenresultaten
1. Zie opdracht ‘Verklaren isolatieniveau‘s’ om er achter te komen welke instellingen per rekenstap worden doorgerekend (open bijvoorbeeld het volgende bestand met de Crimson editor: `%ProDir%\Runs\S2a_B_Restwarmte.dms`). We zien op regel 60 (van runfile S2a) dat in rekenstap R1_2030 de ‘Defaultsettings/Rekenstap_allesB_doeniks/Stap1’ aan instellingen worden opgelegd. R1_2030 betreft dus de referentiesituatie; het jaar 2030 waarbij er geen stappen wordt ondernomen om de warmtevoorziening te verduurzamen.
2. Dit betekent dat, als we de tussenresultaten willen inzien van de referentiesituatie, we kunnen navigeren met de GUI naar: `/TussenResultaten/R1_2030`
