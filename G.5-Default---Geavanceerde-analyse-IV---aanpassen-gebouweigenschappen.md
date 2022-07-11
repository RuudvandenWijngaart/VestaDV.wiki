In de geavanceerde analyse IV gaan we op basis van gebouweigenschappen analyseren wat de kosten zijn voor het verwarmen en isoleren van de gebouwde omgeving in een studiegebied. De eigenschappen van een gebouw, zoals het bouwjaar en het gebouwtype, bepalen de warmtevraag. De gebouweigenschappen dicteren daarnaast ook welke warmtetechniek geschikt is om aan de warmtevraag van een bepaald gebouw te voldoen.
Probeer aan de hand van de opdracht eerst zelf opzoek te gaan naar de oplossing, met hulp van de Wiki. Indien hulp nodig is kan je kijken naar het onderdeel: Stappenplan. Hier wordt per stap uitgelegd welke handelingen verricht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

## Opdracht

Ga op zoek naar de aannames die het model hanteert voor de warmtevraag van gebouwen en analyseer:
-	Bereken handmatig de totale warmtevraag van een ‘2 onder 1 kap’ woning, met bouwjaar 1970, met isolatielabel D, en met een oppervlakte van 100m2.
-	Stel we willen een buurt doorrekenen bestaande uit vrijstaande woningen met een bouwjaar van 1980. Deze woningen hebben standaard label C. Voor deze buurt geldt dat het isoleren van label C naar B, en van label C naar A 10% duurder is dan het nationale gemiddelde. Daarnaast is de warmtevraag voor ruimteverwarming voor de woningen in deze buurt met label C, B en A 5% hoger dan gemiddeld in Nederland. Pas de gebouweigenschappen aan op de situatie in de buurt.

## Stappenplan

### Handmatige berekening warmtevraag

1. Navigeer in de GUI naar de map of container` /Invoer/Kengetallen/Bebouwing/BestaandeWoning/Table`. Open de container met de Crimson editor (je de shortcut Ctrl + E). In de Crimson editor zien we dat de data voor de tabel uit een databestand (csv) wordt ingelezen. Navigeer naar de folder: `%ProDir%\VestaDV-VestaStartanalyse2020\data\20200827_Woningen_BAG.csv`.
2. Zoek in het databestand naar de variabelen die tezamen de totale warmtevraag bepalen voor het type gebouw met de kenmerken: ‘2 onder 1 kap’, bouwjaar 1970, schillabel D en oppervlakte 100m2. Tip: gebruik [[C.0.4-Naamgeving-variabelen]] om te zoeken naar de variabelen die de warmtevraag voor de totale verwarmingsvraag specificeren. Houd er rekening mee dat de totale warmtevraag uit een vast en een variabel deel bestaat:
- Vrv_D_asl = warmtevraag voor ruimteverwarming onder schillabel D (vaste warmtevraagcomponent per aansluiting)
- Vrv_D_opp = warmtevraag voor ruimteverwarming onder schillabel D (variabele warmtevraagcomponent per vloeroppervlak)
- Vww_asl =warmtevraag voor warm tapwater (vaste warmtevraagcomponent per aansluiting)
- Vww_opp = warmtevraag voor warm tapwater (variabele warmtevraagcomponent per vloeroppervlak)

Type | Bouwperiode | Schillabel | Vrv_D_asl | Vrv_D_opp | Vww_asl | Vww_opp
-- | -- | -- | -- | -- | -- | --
2 onder 1 kap | 1965 - 1974 | D | 25,09 | 0,14 | 7,50 | 0

Totale warmtevraag (GJ) = Vrv_D_asl  + (Vrv_D_opp * 100) + Vww_asl + (Vww_opp * 100) = 46,87 GJ

### Aanpassen data gebouweigenschappen

1.	Zie opdracht ‘Handmatige berekening warmtevraag’ hoe te navigeren naar het databestand dat de gebouweigenschappen definieert (navigeer naar de folder: `%ProDir%\VestaDV-VestaStartanalyse2020\data\20200827_Woningen_BAG.csv`).
2.	De kosten voor de schillabelsprongen C naar B, en C naar A moeten met 10% verhoogd worden. Ga op zoek naar de variabelen Ki_SCB en Ki_SCA voor het gebouwtype ‘vrijstaande woningen met bouwjaar 1980’. Deze [Ki] componenten bestaan uit een vast (_asl) en variabel deel (_opp). Daarnaast heeft elke component een minimale (_min_) en maximale (_max_) waarde welke eventueel met de kostenschuif in basis.dms aangepast kunnen worden. Standaard neemt het model het gemiddelde van de ‘min’ en ‘max’ waarden.
3.	De warmtevraag voor ruimteverwarming (Vrv_) voor labels C, B en A moet met 5% verhoogd worden. Let op dat de [Vrv] componenten uit een vast (_asl) en variabel (_opp) deel bestaan.
Tip: gebruik [[[C.0.4-Naamgeving-variabelen]]](https://github.com/RuudvandenWijngaart/VestaDV/wiki/C.0.4-Naamgeving-variabelen) om te zoeken naar de variabelen die de kosten voor de schillabelsprongen en de warmtevraag voor ruimteverwarming specificeren.
De volgende tabel laat de gemiddelde waarden (aangegeven met de letter ‘M’) zien van de relevante variabelen voor gebouwtype ‘vrijstaande woning’ met bouwperiode ‘1975 – 1991’. Deze waarden komen uit het databestand ‘20200827_Woningen_BAG.csv’. De waarden worden in dit voorbeeld vermenigvuldigd met factor ‘F’ om tot de gewenste waarden te komen.

