Zoals al beschreven in [[A.3 Toepassingsgebied en beperkingen van Vesta]] wordt het energiegebruik van een modelobject op dit moment ingeschat op basis van het gemiddelde van Nederland voor het desbetreffende modelobject. Een modelobject is hierbij bijvoorbeeld een woning, een utiliteitsgebouw of een kas. In ieder geval een gebouw dat een vraag heeft naar energie. Binnen Vesta wordt onderscheid in het energiegebruik gemaakt op basis van verschillende kenmerken van het modelobject, de databestanden waarin dit energiegebruik staat worden de energiekentallen-bestanden genoemd. Hierin wordt een overzicht gegeven van het energieverbruik van een modelobject op basis van verschillende kenmerken. 

**Opzet bestand(en)**

De energiekentallen-bestanden zijn te vinden op de volgende locatie: PD/VestaDV-master/data

Op dit moment staan hier verschillende CSV-bestanden, waarbij de energiekentallen worden beschreven in de volgende bestanden:
-	20160706_Glastuinbouw_BAG
-	20160706_Utiliteit_BAG
-	20160706_Woningen_BAG
-	20160525_Glastuinbouw_Nieuwbouw_BAG
-	20160525_Utiliteit_ Nieuwbouw_BAG
-	20160525_Woningen_ Nieuwbouw_BAG

[[images/Energiekentallen_opzet bestanden.jpg]]

In deze bestanden staat het energieverbruik voor de modelobjecten afhankelijk van verschillende componenten. Hierbij wordt op dit moment het onderscheid in energiegebruik gemaakt op basis van de volgende componenten (tussen haakjes het voorbeeld voor woningen uitgelicht):
-	Type bebouwing (vrijstaand, rijtjeswoning, flat, etc.)
-	Bouwjaar (<1900, 1960-1969, etc.)
-	Schillabel (variërend tussen Label A+ en G)

Het energiegebruik wordt gegeven op basis van een combinatie van bovenstaande componenten. Bijvoorbeeld een vrijstaande woning, uit de periode 1960-1969 met Label B vraagt een bepaalde hoeveelheid energie per jaar (GJ/jaar). Hierbij scheelt de vraag naar ruimteverwarming wel per schillabel, maar de vraag naar warmwater wordt constant gehouden. Deze laatste is voornamelijk van invloed op het energieverbruik van woningen en deze verschilt binnen woningen wel weer per woningtype. Hetzelfde geldt voor het elektriciteitsverbruik voor apparaten, welke ook is opgenomen in deze databestanden.

Naast het energieverbruik zijn ook de kosten voor schillabelsprongen opgenomen in deze bestanden. Deze worden gegeven per verbeteringsmogelijkheid, waarbij een verbeteringsmogelijkheid een vooruitgang in schillabels beschrijft. Hierbij is het bijvoorbeeld mogelijk om van label B te gaan naar A+, maar hier zijn wel bepaalde kosten mee gemoeid. De kosten hiervoor zijn opgenomen in deze databestanden, waarbij de minimale en maximale kosten worden weergegeven met de daarbij horende vooruitgang in energievraag (GJ/jaar). De keuze of met de minimale of maximale kosten gerekend wordt binnen Vesta, wordt in het onderdeel [[B.3.2 UserInput1]] uitgelegd. In het algemeen wordt uitgegaan van de gemiddelde kosten.

**Onderbouwing Vesta data**

Voor de vaststelling van het energieverbruik op basis van de drie bovenstaande componenten wordt gebruik gemaakt van WoON data (WoON, 2017). Deze database is gebaseerd op een enquête, waarbij respondenten onder andere wordt gevraagd om hun gas –en elektriciteitsverbruik in te vullen. Hierbij wordt ook gevraagd hoeveel maatregelen de respondenten hebben genomen en op basis hiervan is een inschatting te maken van de energievraag bij verschillende schillabels. De kosten zijn gebaseerd op RVO (2011), hier worden dertig voorbeeldwoningen beschreven met de meest voorkomende isolatievoorwaarden en installaties en de daaraan gerelateerde energieprestaties en energiekosten. GeoDMS containers

**GeoDMS containers**

De GeoDMS GUI geeft de opbouw van het Vesta model weer. De structuur, met daarin de volgorde van inlezen en rekenregels, worden beschreven in het onderdeel [[B.4 Run samenstelling]]. De GeoDMS is een manier om deze volgorde en rekenregels makkelijk weer te geven, en deze GUI wordt verder uitgelegd in het onderdeel [[C.2 Rekenen met de GUI procedure]]. 
Wanneer de gebruiker vertrouwder is met het model, is het makkelijk om te weten waar bovenstaande data wordt aangevraagd binnen Vesta. Om deze reden wordt hierbij het pad gegeven waar bovenstaand data wordt ingelezen binnen de GeoDMS GUI, zodat duidelijk is wanneer het model deze data opvraagt binnen Vesta. Het pad voor bovenstaande data is de volgende:
/Vesta/BronData/energie/vraag

[[images/Energiekentallen_GeoDMS locatie.jpg]]

**Bronnen**

RVO, 2011
http://www.rvo.nl/onderwerpen/duurzaam-ondernemen/gebouwen/woningbouw/particuliere-woningen/voorbeeldwoningen
Pagina bezocht op: 02-02-2017

WoON, 2017
https://www.rijksoverheid.nl/onderwerpen/onderzoeken-over-bouwen-wonen-en-leefomgeving/inhoud/lopende-onderzoeken/woononderzoek-nederland-woon
Pagina bezocht op: 02-02-2017


