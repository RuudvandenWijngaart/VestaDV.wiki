* **Beschrijving:** Binnen Vesta MAIS worden er verschillende energieprijzen ingelezen ten behoeve van de kosten-baten afweging tussen aardgas en duurzame warmte alternatieven. Het gaat om de volgende energiedragers:  
  * Aardgas
  * Elektriciteit
  * Biomassa
  * Kolen

* **Locatie:** `/Invoer/energieprijzen`

* **Hoe werkt het?:**
De energieprijzen bestanden zijn te vinden op de volgende locatie: `%ProjDataDir%\data`. Op dit moment staan hier verschillende CSV-bestanden, waarbij de energieprijzen worden beschreven in de volgende bestanden:

  * 20160528_Vesta_energieprijzen_WLO_hoog_Gas
  * 20160528_Vesta_energieprijzen_WLO_hoog_Elek
  * 20160528_Vesta_OverigeKosten

[[images/Energiekentallen_opzet bestanden.jpg]]

In deze bestanden wordt de ontwikkeling van de energieprijzen beschreven van 2010 tot 2050. Waarbij de ontwikkeling van gas– en elektriciteitsprijzen aparte CSV bestanden zijn. De ontwikkeling van energieprijzen van de andere energiedragers (biomassa en kolen) wordt beschreven in het OverigeKosten bestand. De CO2-prijs is opgenomen in de elektriciteitsprijs (gecombineerd met een CO2-intensiteit per kWh), waarbij deze wordt opgenomen in de tweede kolom van dit CSV-bestand. Deze CO2-prijs wordt ook gebruikt binnen de doorrekening van Vesta MAIS zelf, niet alleen voor de elektriciteitsprijs.

Voor het inlezen van de energieprijzen in het Vesta MAIS bestand is het nodig om de CSV bestand aan te maken zoals hierboven beschreven. De csv-bestanden zijn afkomstig uit de tabbladen van een XLSM bestand, in het geval van het voorbeeld hierboven zijn deze verzameld in: 20160528_Vesta_energieprijzen_WLO_hoog. In het excel bestand zijn een aantal celverwijzingen tussen de verschillende tabbladen te vinden. Voor nu wordt er meestal gewerkt in dit Excel-verzamelbestand en als de prijzen definitief zijn worden er CSV-files aangemaakt voor de verschillende tabbladen. 

**Onderbouwing Vesta MAIS data**

De energieprijzen binnen Vesta MAIS zijn gebaseerd op de ontwikkelingen van de energieprijzen zoals deze gehanteerd worden binnen de WLO (**referentie WLO, 2016**). In deze studie wordt de ontwikkeling van de prijzen voor energiedragers op de wereldmarkt beschreven. Voor Vesta MAIS kunnen deze direct gebruikt worden voor de prijs van kolen, biomassa en CO2. De prijzen van gas en elektriciteit zijn verder opgesplitst naar gebruikerstypes en prijscomponenten, welke niet als zodanig worden meegenomen binnen de WLO want hier worden alleen projecties gedaan voor de commodityprijs. De bronnen voor de overige componenten zijn de volgende:
-	Prijscomponent van distributiekosten: Gebaseerd op het Functioneel Ontwerp 3.0 (pagina 90)
-	Prijscomponent van transport -en capaciteitskosten: Gebaseerd op het Functioneel Ontwerp 3.0 (pagina 90)
-	ODE-opslag: Zowel de realisaties als de projecties voor de ODE-opslag zijn overgenomen uit de NEV 2015 (**referentie NEV**), deze projecties gaan t/m 2030 en daarna wordt aangenomen dat deze gelijk blijven
-	Energiebelasting: Voor de realisaties wordt gebruik gemaakt van de milieubelasting tarieven op de site van de belastingdienst (Belastingdienst, 2017). Voor de projecties wordt aangenomen dat deze gelijk is aan het laatst bekende jaar. 
-	BTW: Hiervoor t/m 2011 gerekend met een percentage van 19%, vanaf 2012 met een percentage van 21%

De optelling van deze verschillende componenten geeft de totaalprijs van gas en elektriciteit binnen Vesta MAIS. Binnen Vesta MAIS zelf worden de prijscomponenten apart meegenomen, omdat dan duidelijk blijft welke actoren bepaalde prijscomponenten binnen krijgen voor de geleverde diensten. 

Naast het onderscheid naar prijscomponenten, wordt ook het onderscheid gemaakt naar gebruikstypes. Prijzen verschillen namelijk fors tussen kleinverbruikers en grootverbruikers en dit wordt meegenomen binnen Vesta MAIS. Het onderscheid voor de klassen is te vinden op Belastingdienst (2017), waarbij binnen Vesta MAIS de volgende categorieën worden onderscheiden voor elektriciteit:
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

Padnaam voor elektriciteitsprijs: `/Invoer/energieprijzen/Elektriciteit`
Padnaam voor aardgasprijs: `/Invoer/energieprijzen/Aardgas`
Padnaam voor prijzen overige energiedragers: `/Invoer/energieprijzen/Overig`

**Hoe aan te passen?**

Op de energieprijzen die worden ingelezen kan een belasting opgelegd worden om het effect daarvan op de resultaten te berekenen. Er kan voor elk zichtjaar een andere belasting worden opgelegd, bijvoorbeeld oplopend. Om dat te doen kan bovenin het bestand met energieprijzen de belasting worden ingevuld. Voor een uitgebreide toelichting verwijzen we u naar de volgende pagina [[F.2.4 UseCase aanpassen van prijzen. Energie, commodities en uitkoppeling warmte]].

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


