* **Beschrijving:** Binnen Vesta MAIS worden er verschillende energieprijzen ingelezen ten behoeve van de kosten-baten afweging tussen aardgas en duurzame warmte alternatieven. Het gaat om de volgende energiedragers:  
  * Aardgas
  * Elektriciteit
  * Biomassa
  * Kolen

* **Locatie:** `/Invoer/energieprijzen`

* **Hoe werkt het?:**
De energieprijzen bestanden zijn te vinden op de volgende locatie: `%ProjDir%\data`. Op dit moment staan hier verschillende .csv-bestanden, waarbij de energieprijzen worden beschreven in de volgende bestanden:

  * 20190909_Energieprijzen_KEV2019_Gas
  * 20190909_Energieprijzen_KEV2019_Elek
  * OverigeKosten

In deze bestanden wordt de ontwikkeling van de energieprijzen beschreven van 2010 tot 2050. Waarbij de ontwikkeling van gas– en elektriciteitsprijzen aparte CSV bestanden zijn. De ontwikkeling van energieprijzen van de andere energiedragers (biomassa en kolen) wordt beschreven in het OverigeKosten bestand. De CO2-prijs is opgenomen in de elektriciteitsprijs (gecombineerd met een CO2-intensiteit per kWh), waarbij deze wordt opgenomen in de tweede kolom van dit CSV-bestand. Deze CO2-prijs wordt ook gebruikt binnen de doorrekening van Vesta MAIS zelf, niet alleen voor de elektriciteitsprijs.

**Onderbouwing Vesta MAIS data**

De energieprijzen binnen Vesta MAIS zijn gebaseerd op de ontwikkelingen van de energieprijzen zoals deze gehanteerd worden binnen de KEV (Klimaat- en Energieverkenning 2019). In deze studie wordt de ontwikkeling van de prijzen voor energiedragers op de markt beschreven. Voor Vesta MAIS kunnen deze direct gebruikt worden voor de prijs van kolen, biomassa en CO2. De prijzen van gas en elektriciteit zijn verder opgesplitst naar gebruikerstypes en prijscomponenten.

De optelling van de verschillende componenten geeft de totaalprijs van gas en elektriciteit binnen Vesta MAIS. Binnen Vesta MAIS zelf worden de prijscomponenten apart meegenomen, omdat dan duidelijk blijft welke actoren bepaalde prijscomponenten binnen krijgen voor de geleverde diensten. 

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
In Vesta MAIS is het mogelijk om zelf energieprijzen te defineren. In dit geval moet de gebruiker zelf een CSV-bestand aanmaken met een template gelijk aan de originele prijsbestanden. Voor een uitgebreide toelichting verwijzen we u naar de volgende pagina [[G.2 Geavanceerde analyse I]].

**Bronnen**

* Belastingdienst, 2017, url: http://www.belastingdienst.nl/wps/wcm/connect/bldcontentnl/belastingdienst/zakelijk/overige_belastingen/belastingen_op_milieugrondslag/tarieven_milieubelastingen/tabellen_tarieven_milieubelastingen?projectid=6750bae7-383b-4c97-bc7a-802790bd1110

* KEV, 2019, url: Klimaat- en Energieverkenning 2019, Planbureau voor de Leefomgeving
https://www.pbl.nl/publicaties/klimaat-en-energieverkenning-2019


