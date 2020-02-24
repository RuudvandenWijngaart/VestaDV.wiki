* **Beschrijving:** In deze containers zijn het gros van de rekenregels van het model verzameld. 

* **Locatie:** `/model/CalculationSchemes`

* **Hoe werkt het?:** Ter illustratie wordt hieronder het 'KostenBatenSchema' nader toegelicht. Dit onderdeel is in ontwikkeling en in de toekomst volgen hier tevens beschrijvingen van aanvullende rekenonderdelen.

## De CalculationSchemes en het KostenBatenSchema
Een groot deel van de rekenregels binnen het Vesta MAIS-model zijn opgenomen in CalculationSchemes.dms. Dit bestand is op de volgende directory te vinden: `%ProjDataDir%\model\stam`. Binnen dit dms-bestand worden weer andere dms-bestanden aangeroepen. In de GUI modelstructuur wordt dan ook een map ‘CalculationSchemes’ met daaronder weer verschillende rekenschema's weergegeven. Deze is te vinden op de volgende directory: `%ProjDataDir%\model\stam\CalculationSchemes`. In deze map zijn verschillende dms-bestanden te vinden, KostenBatenSchema.dms is één van deze bestanden.

Binnen het KostenBatenSchema.dms worden de rekenregels voor het berekenen van de rentabiliteit van warmtenetten uiteengezet. In dit bestand worden ook de parameters beschreven gerelateerd aan deze rentabiliteitsberekeningen van de warmtenetten. Hierbij gaat het om diverse aspecten van een warmtenet, zoals de lengte van het aan te leggen primaire net en secundaire net. Daarnaast worden hier diverse investeringskosten meegenomen, zoals de investeringskosten gerelateerd aan de Warmte-Overdracht Stations (WOS) of de capaciteitskosten voor het aansluiten van utiliteit of huishoudens. Enkele voorbeelden van parameters opgenomen in KostenBatenSchema.dms zijn:
-	Verliespercentage van warmte in het secundaire leidingnet
-	Investeringskosten van een Warmte Overdracht Station (WOS)
-	Aantal meter leiding per aansluiting in het secundaire net