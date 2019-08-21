* **Beschrijving:** In de container 'Kengetallen' worden kengetallen ingeladen voor verschillende thema's ten behoeve van de modelberekeningen. 

* **Locatie:** `/Invoer/Kengetallen`

* **Hoe werkt het?:** Zo wordt in de subcontainer 'Bebouwing' de warmtevraag van verschillende typen modelobjecten ingeladen. Andere subcontainers betreffen de container 'WarmteBronnen' waarbij niet-ruimtelijke gegevens over verschillende type warmtebronnen worden ingelezen. In de subcontainer 'Leercurves' vindt men de kostencurves welke een inschatting geven van de kostenontwikkeling van verschillende technologieën en de containers 'Infra' en 'Onderhoud' geven informatie over de fysieke infrastructuren die zijn meegenomen in het Vesta MAIS-model. Op deze pagina gaan we ter illustratie dieper in op de eerste subcontainer, waarin kengetallen voor de warmtevraag zijn verzameld.

## Bebouwing kengetallen

In bijvoorbeeld de container `/Invoer/Kengetallen/Bebouwing` worden energiekentallen-bestanden ingelezen ten behoeve van het inschatten van de warmtevraag van de verschillende bebouwingscomponenten. De databestanden zijn op uw computer terug te vinden op de volgende locatie: `%ProjDataDir%\data`

Op dit moment staan hier verschillende CSV-bestanden, waarbij de energiekentallen worden beschreven in de volgende bestanden:
-	20160706_Glastuinbouw_BAG
-	20160706_Utiliteiten_BAG
-	20160707_Woningen_BAG
-	20160525_Glastuinbouw_Nieuwbouw_BAG
-	20160525_Utiliteiten_ Nieuwbouw_BAG
-	20160525_Woningen_ Nieuwbouw_BAG

[[images/Energiekentallen_opzet bestanden.jpg]]

In deze bestanden staat het energieverbruik voor de modelobjecten afhankelijk van verschillende componenten. Hierbij wordt op dit moment het onderscheid in energiegebruik gemaakt op basis van de volgende componenten (tussen haakjes het voorbeeld voor woningen uitgelicht):
-	Type bebouwing (vrijstaand, rijtjeswoning, flat, etc.)
-	Bouwjaar (<1900, 1960-1969, etc.)
-	Schillabel (variërend tussen Label A+ en G)

Het energiegebruik wordt gegeven op basis van een combinatie van bovenstaande componenten. Bijvoorbeeld een vrijstaande woning, uit de periode 1960-1969 met Label B vraagt een bepaalde hoeveelheid energie per jaar (GJ/jaar). Hierbij scheelt de vraag naar ruimteverwarming wel per schillabel, maar de vraag naar warmwater wordt constant gehouden. Deze laatste is voornamelijk van invloed op het energieverbruik van woningen en deze verschilt binnen woningen wel weer per woningtype. Hetzelfde geldt voor het elektriciteitsverbruik voor apparaten, welke ook is opgenomen in deze databestanden.

Naast het energieverbruik zijn ook de kosten voor schillabelsprongen opgenomen in deze bestanden. Deze worden gegeven per verbeteringsmogelijkheid, waarbij een verbeteringsmogelijkheid een vooruitgang in schillabels beschrijft. Hierbij is het bijvoorbeeld mogelijk om van label B te gaan naar A+, maar hier zijn wel bepaalde kosten mee gemoeid. De kosten hiervoor zijn opgenomen in deze databestanden, waarbij de minimale en maximale kosten worden weergegeven met de daarbij horende vooruitgang in energievraag (GJ/jaar). De keuze of met de minimale of maximale kosten gerekend wordt binnen Vesta MAIS kan men zelf aangeven door of uit te gaan van of af te wijken van de standaarinstellingen. Zie hiervoor het onderdeel [[DefaultInstellingen | C.4.4 DefaultInstellingen]]Standaard wordt er van de gemiddelde kosten uitgegaan.

**Onderbouwing Vesta MAIS kengetallen**

Voor de vaststelling van het energieverbruik op basis van de drie bovenstaande componenten wordt gebruik gemaakt van WoON data (WoON, 2017). Deze database is gebaseerd op een enquête, waarbij respondenten onder andere wordt gevraagd om hun gas –en elektriciteitsverbruik in te vullen. Hierbij wordt ook gevraagd hoeveel maatregelen de respondenten hebben genomen en op basis hiervan is een inschatting te maken van de energievraag bij verschillende schillabels. De kosten zijn gebaseerd op RVO (2011), hier worden dertig voorbeeldwoningen beschreven met de meest voorkomende isolatievoorwaarden en installaties en de daaraan gerelateerde energieprestaties en energiekosten. GeoDMS containers

**Bronnen**

RVO, 2011
http://www.rvo.nl/onderwerpen/duurzaam-ondernemen/gebouwen/woningbouw/particuliere-woningen/voorbeeldwoningen
Pagina bezocht op: 02-02-2017

WoON, 2017
https://www.rijksoverheid.nl/onderwerpen/onderzoeken-over-bouwen-wonen-en-leefomgeving/inhoud/lopende-onderzoeken/woononderzoek-nederland-woon
Pagina bezocht op: 02-02-2017


