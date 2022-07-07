* **Beschrijving:** In de container 'Kengetallen' worden kengetallen ingeladen voor verschillende thema's ten behoeve van de modelberekeningen. 

* **Locatie:** `/Invoer/Kengetallen`

* **Hoe werkt het?:** Zo wordt in de subcontainer 'Bebouwing' de warmtevraag van verschillende typen modelobjecten ingeladen. Andere subcontainers betreffen de container 'WarmteBronnen' waarbij niet-ruimtelijke gegevens over verschillende type warmtebronnen worden ingelezen. In de subcontainer 'Leercurves' vindt men de kostencurves welke een inschatting geven van de kostenontwikkeling van verschillende technologieën. De containers 'Infra' en 'Onderhoud' geven informatie over de fysieke infrastructuren die zijn meegenomen in het Vesta MAIS-model. Op deze pagina gaan we ter illustratie dieper in op de eerste subcontainer, waarin kengetallen voor de warmtevraag zijn verzameld. Voor de naamgeving van variabelen wordt vaak gebruik gemaakt van afkortingen. Zie onderdeel [[C.0.4 Naamgeving variabelen]] voor een beschrijving voor een groot deel van deze afkortingen.


## Bebouwing kengetallen
**Locatie**: `/Invoer/Kengetallen/Bebouwing`

In de container worden energiekentallen-bestanden ingelezen ten behoeve van het inschatten van de warmtevraag van de verschillende bebouwingscomponenten. De databestanden zijn op uw computer terug te vinden op de volgende locatie: `%ProjDataDir%\data`

Op dit moment staan hier verschillende .csv-bestanden, waarbij de energiekentallen worden beschreven in de volgende bestanden:
-	20200615_Glastuinbouw_BAG
-	20201202_Utiliteiten_BAG
-	20201202_Woningen_BAG
-	20200615_Glastuinbouw_Nieuwbouw_BAG
-	20200615_Utiliteiten_ Nieuwbouw_BAG
-	20200615_Woningen_ Nieuwbouw_BAG

In deze bestanden staat het energieverbruik voor de modelobjecten afhankelijk van verschillende componenten. Hierbij wordt op dit moment het onderscheid in energiegebruik gemaakt op basis van de volgende componenten (tussen haakjes het voorbeeld voor woningen uitgelicht):
-	Type bebouwing (vrijstaand, rijtjeswoning, flat, etc.)
-	Bouwjaar (<1900, 1960-1969, etc.)
-	Schillabel (variërend tussen Label A+ en G)

Het energiegebruik wordt gegeven op basis van een combinatie van bovenstaande componenten. Bijvoorbeeld een vrijstaande woning, uit de periode 1960-1969 met Label B vraagt een bepaalde hoeveelheid energie per jaar (GJ/jaar). De vraag naar ruimteverwarming is afhankelijk van de drie boven beschreven componenten. De vraag naar warm water is dat niet. De vraag naar warm water is enkel afhankelijk van het type bebouwing en het bouwjaar. Hetzelfde geldt voor het elektriciteitsverbruik voor apparaten, welke ook is opgenomen in deze databestanden.

Naast het energieverbruik zijn ook de kosten voor schillabelsprongen opgenomen in deze bestanden. Deze worden gegeven per verbeteringsmogelijkheid, waarbij een verbeteringsmogelijkheid een vooruitgang in schillabels beschrijft. Hierbij is het bijvoorbeeld mogelijk om van label B te gaan naar A+, maar hier zijn wel bepaalde kosten mee gemoeid. De kosten hiervoor zijn opgenomen in deze databestanden, waarbij de minimale en maximale kosten worden weergegeven met de daarbij horende afname in energievraag (GJ/jaar). De keuze of met de minimale of maximale kosten gerekend wordt binnen Vesta MAIS kan men zelf aangeven door of uit te gaan van of af te wijken van de standaardinstellingen. Zie hiervoor het onderdeel [[DefaultInstellingen | C.6.4 DefaultInstellingen]]. Standaard wordt er van de gemiddelde kosten uitgegaan.
