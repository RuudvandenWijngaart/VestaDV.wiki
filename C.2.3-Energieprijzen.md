Binnen Vesta spelen de prijzen van de volgende energiedragers een rol:
-	Aardgas
-	Elektriciteit
-	Biomassa
-	Kolen

Voor gas en elektriciteit wordt onderscheid gemaakt naar de verschillende energieschijven (kleinverbruik, grootverbruik etc.) en naar de verschillende prijscomponenten (commodityprijs, energiebelasting etc.). De prijzen voor de andere energiedragers en CO2 hebben dit onderscheid niet en hiervoor wordt één totaalprijs gehanteerd. Daarnaast kan ook een CO2-prijs worden meegenomen binnen Vesta. Deze wordt binnen het model meegenomen als (extra) component van de energieprijs van elektriciteit. De gebruiker kan aangeven of de CO2-prijs ook van toepassing moet zijn op aardgas.

**Opzet bestand(en)**

De energieprijs bestanden zijn te vinden op de volgende locatie: PD/VestaDV-master/data

Op dit moment staan hier verschillende CSV-bestanden, waarbij de energieprijzen worden beschreven in de volgende bestanden:
-	20160528_Vesta_energieprijzen_WLO_hoog_Gas
-	20160528_Vesta_energieprijzen_WLO_hoog_Elek
-	20160528_Vesta_OverigeKosten

[[images/Energieprijzen_opzet bestanden.jpg]]

Figuur 1: Locatie van de energieprijsbestanden binnen Vesta, indicatief voorbeeld

In deze bestanden wordt de ontwikkeling van de energieprijzen beschreven van 2010 tot 2050. Waarbij de ontwikkeling van gas –en elektriciteitsprijzen aparte CSV bestanden zijn vanwege de opsplitsing naar gebruikstypes en prijscomponenten.  De ontwikkeling van energieprijzen van de andere energiedragers wordt beschreven in het OverigeKosten bestand. De CO2-prijs is opgenomen in de elektriciteitsprijs (gecombineerd met een CO2-intensiteit per kWh), waarbij deze wordt opgenomen in de tweede kolom van dit CSV-bestand. Deze CO2-prijs wordt ook gebruikt binnen de doorrekening van Vesta zelf, niet alleen voor de elektriciteitsprijs.

Voor het inlezen van de energieprijzen in het Vesta bestand is het nodig om de CSV bestand aan te maken zoals hierboven beschreven. De csv-bestanden zijn afkomstig uit de tabbladen van een XLSM bestand, in het geval van het voorbeeld hierboven zijn deze verzameld in: 20160528_Vesta_energieprijzen_WLO_hoog. In het excel bestand zijn een aantal celverwijzingen tussen de verschillende tabbladen te vinden. Voor nu wordt er meestal gewerkt in dit Excel-verzamelbestand en als de prijzen definitief zijn worden er CSV-files aangemaakt voor de verschillende tabbladen. 

**Onderbouwing Vesta data**

De energieprijzen binnen Vesta zijn gebaseerd op de ontwikkelingen van de energieprijzen zoals deze gehanteerd worden binnen de WLO (**referentie WLO, 2016**). In deze studie wordt de ontwikkeling van de prijzen voor energiedragers op de wereldmarkt beschreven. Voor Vesta kunnen deze direct gebruikt worden voor de prijs van kolen, biomassa en CO2. De prijzen van gas en elektriciteit zijn verder opgesplitst naar gebruikerstypes en prijscomponenten, welke niet als zodanig worden meegenomen binnen de WLO want hier worden alleen projecties gedaan voor de commodityprijs. De bronnen voor de overige componenten zijn de volgende:
-	Prijscomponent van distributiekosten: Gebaseerd op het Functioneel Ontwerp 3.0 (pagina 90), **referentie**
-	Prijscomponent van transport -en capaciteitskosten: Gebaseerd op het Functioneel Ontwerp 3.0 (pagina 90), **referentie**
-	ODE-opslag: Zowel de realisaties als de projecties voor de ODE-opslag zijn overgenomen uit de NEV 2015 (**referentie NEV**), deze projecties gaan t/m 2030 en daarna wordt aangenomen dat deze gelijk blijven
-	Energiebelasting: Voor de realisaties wordt gebruik gemaakt van de milieubelasting tarieven op de site van de belastingdienst (Belastingdienst, 2017). Voor de projecties wordt aangenomen dat deze gelijk is aan het laatst bekende jaar. 
-	BTW: Hiervoor t/m 2011 gerekend met een percentage van 19%, vanaf 2012 met een percentage van 21%

De optelling van deze verschillende componenten geeft de totaalprijs van gas en elektriciteit binnen Vesta. Binnen Vesta zelf worden de prijscomponenten apart meegenomen, omdat dan duidelijk blijft welke actoren bepaalde prijscomponenten binnen krijgen voor de geleverde diensten. 
Naast het onderscheid naar prijscomponenten, wordt ook het onderscheid gemaakt naar gebruikstypes. Prijzen verschillen namelijk fors tussen kleinverbruikers en grootverbruikers en dit wordt meegenomen binnen Vesta. Het onderscheid voor de klassen is te vinden op Belastingdienst (2017), waarbij binnen Vesta de volgende categorieën worden onderscheiden voor elektriciteit:
-	KleinGebruik (< 10.000 kWh/jaar)
-	Klein-Middelgroot Gebruik (10.001 t/m 50.000 kWh)
-	Midden-Middelgroot Gebruik (50.001 t/m 10 miljoen kWh)
-	GrootGebruik (> 10 miljoen kWh)

Voor gas worden de volgende categorieën onderscheiden:
-	KleinGebruik (< 5.000 m3/jaar)
-	Klein-Middelgroot Gebruik (5.001 t/m 170.000 m3)
-	Midden-Middelgroot Gebruik (170.001 t/m 1 miljoen m3)
-	Groot-Middelgroot Gebruik & GrootGebruik (> 1 miljoen m3)
-	Glastuinbouw
Voor gas wordt Glastuinbouw apart onderscheiden, omdat de gasprijs voor deze sector afwijkt van de gasprijs o.b.v. verbruik. 

**GeoDMS containers**

De GeoDMS GUI (http://objectvision.nl/geodms/users-guide/geodms-gui ) geeft de opbouw van het Vesta model weer. De structuur, met daarin de volgorde van inlezen en rekenregels, worden beschreven in het onderdeel [[B.4 Run samenstelling]]. De GeoDMS is een manier om deze volgorde en rekenregels makkelijk weer te geven, en deze GUI wordt verder uitgelegd in het onderdeel [[C.2 Rekenen met de GUI procedure]]. 
Wanneer de gebruiker vertrouwder is met het model, is het makkelijk om te weten waar bovenstaande data wordt aangevraagd binnen Vesta. Om deze reden wordt hierbij het pad gegeven waar bovenstaand data wordt ingelezen binnen de GeoDMS GUI, zodat duidelijk is wanneer het model deze data opvraagt binnen Vesta. Het pad voor bovenstaande data is de volgende:
/Vesta/BronData/energie/prijzen

[[images/Energieprijzen_GeoDMS locatie.jpg]]

**Hoe aan te passen?**

Op de energieprijzen die worden ingelezen kan een belasting opgelegd worden om het effect daarvan op de resultaten te berekenen. Er kan voor elk zichtjaar een andere belasting worden opgelegd, bijvoorbeeld oplopend. Om dat te doen kan bovenin het bestand met energieprijzen de belasting worden ingevuld. 

**Bronnen**

Belastingdienst, 2017 http://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/overige_belastingen/belastingen_op_milieugrondslag/tarieven_milieubelastingen/tabellen_tarieven_milieubelastingen?projectid=6750bae7-383b-4c97-bc7a-802790bd1110
Pagina bezocht op: 02-02-2017

Schoots &  Hammingh, 2015
Nationale Energieverkenning 2015. ECN-O—15-033. Petten: Energieonderzoek Centrum Nederland
http://www.pbl.nl/publicaties/nationale-energieverkenning-2015
Pagina bezocht op: 10-03-2017

WLO, 2016
Toekomstverkenning Welvaart en Leefomgeving. Achtergronddocument – Klimaat en energie
http://www.wlo2015.nl/rapporten-wlo/klimaat-en-energie
pagina bezocht op: 10-03-2017


