* **Beschrijving:** 

* **Locatie:** `/model/CalculationSchemes`

* **Hoe werkt het?**

# Voormalig KostenBatenSchema
Een groot deel van de rekenregels binnen het Vesta model zijn opgenomen in CalculationSchemes.dms. Dit bestand is op de volgende directory te vinden: \PD\VestaDV-master\model\stam. Binnen dit dms-bestand worden weer andere dms-bestanden aangeroepen, daarom is er binnen de modelstructuur ook een map ‘CalculationSchemes’. Deze is te vinden op de volgende directory: \ PD\VestaDV-master\model\stam\CalculationSchemes. In deze map zijn verschillende dms-bestanden te vinden, maar enkele van deze dms-bestanden bevatten parameters ter ondersteuning van deze berekeningen. KostenBatenSchema.dms is één van deze bestanden, een ander bestand is [[VestaRun|B.3.8 VestaRun]].

Naast de rekenregels voor het berekenen van de rentabiliteit van warmtenetten worden binnen KostenBatenSchema.dms ook parameters beschreven gerelateerd aan deze warmtenetten. Hierbij gaat het om diverse aspecten van een warmtenet, zoals de lengte van het aan te leggen primaire net en secundaire net. Daarnaast worden hier diverse investeringskosten meegenomen, zoals de investeringskosten gerelateerd aan de Warmte-Overdracht Stations (WOS) of de capaciteitskosten voor het aansluiten van utiliteit of huishoudens. Enkele voorbeelden van parameters opgenomen in KostenBatenSchema.dms zijn:
-	Verliespercentage van warmte in het secundaire leidingnet
-	Investeringskosten van een Warmte Overdracht Station (WOS)
-	Aantal meter leiding per aansluiting in het secundaire net

# Voormalig VestaRun
Net als [[KostenBatenSchema|B.3.7 KostenBatenSchema]] is VestaRun.dms te vinden op de volgende directory: \PD\VestaDV-master\model\stam\CalculationSchemes.

Het bestand VestaRun.dms beschrijft verschillende parameters, waaronder enkele invoerparameters voor de WKO berekeningen. De berekening van WKO volgt een andere methode dan voor de andere gebiedsopties, waarbij WKO bottom-up wordt gemodelleerd. De rekenmethode voor WKO wordt verder toegelicht in het onderdeel [[Rekenregels|B.5 Rekenregels]]. Naast de inputparameters voor WKO worden ook enkele algemene kostenposten hier ingesteld, zoals het percentage Onderhoud & Beheer (O&B) kosten van de investeringskosten en de administratiekosten. Enkele voorbeelden van parameters opgenomen in VestaRun.dms zijn:
-	Leerfactoren voor een WKO systeem
-	Percentage O&B kosten ten opzichte van de investeringskosten voor het primaire net
-	Precario kosten per strekkende meter leiding
-	Percentage van vastrecht voor administratiekosten voor de leverancier
-	Aandeel van administratiekosten binnen de O&B kosten

# Voormalig Rekenregels
In voorgaande onderdelen wordt uitgelegd waar invoerbestande, instellingen of parameters  aangepast kunnen worden, waarbij ook een toelichting wordt gegeven op de achtergrond van deze gegevens. Deze gegevens vormen gezamenlijk een doorrekening (run), waarbij deze van invloed zijn op de uitkomsten van deze doorrekening. Een andere belangrijke invloed op de uitkomsten zijn natuurlijk de rekenregels zoals deze in Vesta zitten. Deze rekenregels gaan we niet regel voor regel beschrijven, maar het is wel goed om een aantal bepalende rekenonderdelen binnen Vesta toe te lichten. In dit onderdeel wordt ingegaan op deze rekenonderdelen, waarbij dit een pagina is die in ontwikkeling is en daarom zullen er nog meer beschrijvingen van rekenonderdelen volgen. 

# Energiebesparing en gebiedsopties

De mate van energiebesparing heeft effect op de businesscase van een warmtenet. Wanneer de gebouwen een lagere energievraag hebben dan kan het warmtebedrijf minder warmte verkopen, terwijl deze nog wel dezelfde hoeveelheid leidingen moet aanleggen. De investeringskosten van het net zijn dus gelijk, maar de opbrengsten dalen. Aan de andere kant heeft het leveren van warmte geen direct effect op de businesscase van energiebesparing doordat de warmte geleverd moet worden volgens het Niet-Meer-Dan-Anders (NMDA)-principe. Dit houdt in dat de kosten van een gebouw op een warmtenet niet hoger mogen zijn dan wanneer dit gebouw aangesloten was op het gasnet. Wanneer de kosten van gas omhoog gaan dan is het mogelijk dat gebouweigenaren energie gaan besparen of dat een buurt overgaat op een warmtenet omdat de opbrengsten omhoog zijn gegaan. Alleen de vraag is nog wel in welke volgorde beide opties worden meegenomen.

Binnen Vesta is ervoor gekozen om per zichtjaar eerst de energiebesparing mee te nemen en vervolgens de rentabiliteit van de verschillende gebiedsopties uit te rekenen. Hierbij kan energiebesparing worden opgelegd of worden toegepast op basis van rentabiliteit, zoals uitgelegd in [[UserInput4|B.3.3 UserInput4]]. Wanneer van het laatste wordt uitgegaan dan wordt per gebouw gekeken of de verschillende schilsprongen wel/niet uit kunnen. Als alle gebouwen deze afweging gemaakt hebben en verschillende gebouwen per buurt een schilsprong hebben toegepast dan wordt deze nieuwe opbouw van de energievraag per buurt gebruikt voor de rentabiliteitsafweging van gebiedsopties. Waarbij de volgorde waarin de rentabiliteitsafweging per gebiedsoptie wordt gemaakt opgegeven wordt in [[UserInput4|B.3.3 UserInput4]].

Aan het einde van het zichtjaar zijn er dus enkele schilsprongen gedaan en mogelijk enkele buurten overgegaan op een gebiedsoptie. Stel dat het zichtjaar erna de gasprijs stijgt en er nog steeds van wordt uitgegaan dat de beslissing voor schilsprongen wordt gemaakt op basis van rentabiliteit. Dan is het mogelijk dat gebouwen waarvoor bepaalde schilsprongen eerder niet rendabel waren, nu wel rendabel zijn. Hierbij kunnen deze gebouwen zowel in een buurt liggen met een gasnet als een buurt met een warmtenet (omdat de businesscase hetzelfde is in principe vanwege het NMDA-principe). Het is dus mogelijk dat gebouwen die in een gebied zitten met een warmtenet wel energie gaan besparen, waardoor de businesscase van een bestaand warmtenet minder gunstig wordt. Binnen Vesta blijven deze warmtenetten wel liggen, maar het is mogelijk dat er in de toekomst verlies gemaakt wordt op deze warmtenetten. 

# Primair net

Binnen Vesta wordt onderscheid gemaakt tussen twee verschillende soorten netten, namelijk het primaire net en het distributienet. Met het primaire net (pt in de code) worden hier de grote pijpleidingen bedoeld die de warmte kilometers vervoeren vanaf een warmtebron naar de buurt met een warmtevraag. Op dit moment is het zo dat deze primaire netten binnen Vesta alleen worden aangelegd voor Restwarmte, voor de overige gebiedsopties wordt aangenomen dat de installatie in de wijk zelf gebeurd en daarom geen primair net hoeft te worden aangelegd. Hierbij moet voor deze opties dus nog wel een wijkdistributienet (wd in de code) worden aangelegd. Dit wijkdistributienet verzorgt het transport van het centrale Warmte-Overdrachtstation (WOS) naar alle gebouwen in de wijk. Het wijkdistributienet is hierbij over het algemeen veel groter qua kilometers dan het primaire net. 

Mochten de rekenonderdelen van Vesta nog niet beschreven staan. De opzet van Vesta staat ook beschreven in het Functioneel Ontwerp, te vinden op de PBL-website van Vesta (http://www.pbl.nl/publicaties/2012/vesta-ruimtelijk-energiemodel-voor-de-gebouwde-omgeving)