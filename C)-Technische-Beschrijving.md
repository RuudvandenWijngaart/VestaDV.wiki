Vesta is een uitgebreid model met een rijke variëteit aan ‘knoppen’ waar je aan kan draaien. In dit onderdeel wordt beschreven aan welke inputs, instellingen en parameters ‘gedraaid’ kan worden binnen Vesta en waar deze te vinden zijn binnen de code. Hierbij wordt begonnen met de structuur van het model, deze wordt beschreven in [[Vesta directories| B.1 Vesta directories]]. Hier wordt ingegaan op de opbouw van de verschillende typen data die worden onderscheiden binnen Vesta. Hierna wordt ingegaan op de achtergrond van verschillende [[invoerbestanden|B.2 Invoer]]  en [[instellingen|B.3 Instellingen]] die van belang zijn bij de samenstelling van een doorrekening. Vervolgens wordt een overzicht gegeven van hoe je de verschillende invoerbestanden en instellingen  samen stelt tot een doorrekening binnen Vesta in het onderdeel [[Run samenstellin|B.4 Run samenstelling]]. Hierbij wordt ook ingegaan op de basisinstellingen die nodig zijn om een doorrekening te starten met Vesta. Daarnaast zijn er enkele basisprincipes binnen Vesta die goed zijn om te weten wanneer een gebruiker begint met het maken van een doorrekening, deze worden toegelicht binnen [[rekenregels|B.5 Rekenregels]]. Als laatste wordt kort ingegaan op de [[uitvoer|B.6 Uitvoer]]. De verdere verwerking van de resultaten wordt verder beschreven in [[Presentatie van resultaten| D) Presentatie van resultaten]].
 
Het doel van [[onderdeel B|B) Technische beschrijving]] is dat de gebruiker een gevoel heeft van welke componenten invloed hebben op een doorrekening. Daarnaast is het doel om ook een handvat te geven voor de locatie en opbouw van deze componenten binnen Vesta. Gebruikers moeten een beeld hebben van de verschillende invoerbestanden, parameters en instellingen die een rol spelen binnen Vesta. Dit onderdeel geeft de handvatten voor het model zelf, maar in [[onderdeel C|C) Rekenen met het model]] wordt verder ingegaan op het daadwerkelijk maken van een doorrekening met Vesta. Om wat meer houvast te krijgen voor aanpassingen in het model worden in [[onderdeel E|E) Voorbeelden van scenarioberekeningen]] enkele voorbeelden gegeven van aanpassingen binnen de verschillende componenten.

Hieronder wordt een eerste overzicht gegeven van de samenstelling van een doorrekening binnen Vesta:

**LocalData Directory**: Map waarin de berekeningen van Vesta zelf plaatsvinden
* Data: Ruwe output van Vesta wordt hier uiteindelijk weggeschreven

**Sourcedata Directory**: Map waarin voornamelijk de ruimtelijke inputfiles van Vesta opgeslagen staan, data (beschreven in [[B.2 Invoer]]):
* Puntbronnen
* Geothermiecontour
* WKO-contour
* BAG-bestand
* Energielabels

**Project Directory**: Map met voornamelijk de code van Vesta zelf en nog enkele databestanden met de volgende namen:
* Data ([[B.2 Invoer]])
  * Energieprijzen ([[B.2.1 Energieprijzen]])
  * Energiekentallen ([[B.2.2 Energiekentallen]])
* Cfg, de kern van de Vesta-code ([[B.3 Instellingen]])
  * Parameters 
  * Instellingen
o	Runs, de samenstelling van een doorrekening ([[B.3 Instellingen]] en [[B.4 Run samenstelling]])
