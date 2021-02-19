* **Beschrijving:** Binnen Vesta MAIS worden er verschillende energieprijzen ingelezen ten behoeve van de kosten-baten afweging tussen aardgas en duurzame warmte alternatieven. Het gaat om de volgende energiedragers:  
  * Aardgas
  * Groengas
  * Elektriciteit (grijs en groen)
  * Biomassa
  * Kolen

De prijzen voor groen elektriciteit omvat de kosten voor de productie van elektriciteit uit klimaatneutrale bronnen.

* **Locatie:** `/Invoer/energieprijzen`

* **Hoe werkt het?:**
De energieprijzen bestanden zijn te vinden op de volgende locatie: `%ProjDir%\data`. Op dit moment staan hier verschillende .csv-bestanden, waarbij de energieprijzen worden beschreven in de volgende bestanden:

  * 20200812_Energieprijzen_KEV2019_Aardgas
  * 20200812_Energieprijzen_KEV2019_Groengas
  * 20200812_Energieprijzen_KEV2019_Elek
  * 20200812_Energieprijzen_KEV2019_GroenElek
  * OverigeKosten

In deze bestanden wordt de ontwikkeling van de energieprijzen beschreven van 2010 tot 2050. Waarbij de ontwikkeling van gas– groengas- en elektriciteitsprijzen (onderverdeeld in grijze en groene elektriciteit) in aparte CSV-bestanden staan. De ontwikkeling van energieprijzen van de andere energiedragers (biomassa en kolen) wordt beschreven in het OverigeKosten bestand. De CO2-prijs is opgenomen in de aardgas- en elektriciteitsprijs (gecombineerd met een CO2-intensiteit per kWh, te vinden in de tweede kolom van de bijbehorende CSV-bestanden).

De energieprijzen binnen Vesta MAIS zijn gebaseerd op de ontwikkelingen van de energieprijzen zoals deze gehanteerd worden binnen de KEV (Klimaat- en Energieverkenning 2019). In deze studie wordt de ontwikkeling van de prijzen voor energiedragers op de markt beschreven. De prijzen van aardgas, groengas en elektriciteit zijn in Vesta MAIS verder  aller eerst opgesplitst naar prijscomponenten. De optelling van de verschillende componenten geeft de totaalprijs van aardgas, groengas en elektriciteit binnen Vesta MAIS. Binnen Vesta MAIS zelf worden de prijscomponenten apart meegenomen, omdat dan duidelijk blijft welke actoren bepaalde prijscomponenten binnen krijgen voor de geleverde diensten. 

Naast het onderscheid naar prijscomponenten, wordt de energieprijzen voor aardgas, groengas en elektriciteit opgesplitst naar gebruikstypes. Prijzen verschillen namelijk fors tussen kleinverbruikers en grootverbruikers. Binnen Vesta MAIS worden er de volgende categorieën onderscheiden voor elektriciteit:
-	KleinGebruik (< 10.000 kWh/jaar)
-	Klein-Middelgroot Gebruik (10.001 t/m 50.000 kWh)
-	Midden-Middelgroot Gebruik (50.001 t/m 10 miljoen kWh)
-	GrootGebruik (> 10 miljoen kWh)

Voor aardgas en groengas worden de volgende categorieën onderscheiden:
-	KleinGebruik (< 5.000 m3/jaar)
-	Klein-Middelgroot Gebruik (5.001 t/m 170.000 m3)
-	Midden-Middelgroot Gebruik (170.001 t/m 1 miljoen m3)
-	Groot-Middelgroot Gebruik & GrootGebruik (> 1 miljoen m3)
-	Glastuinbouw

Voor aardgas en groengas wordt Glastuinbouw apart onderscheiden, omdat de gasprijs voor deze sector afwijkt ten opzichte van de andere gebruikers. 

**Hoe aan te passen?**
In Vesta MAIS is het mogelijk om zelf energieprijzen te definiëren. In dit geval moet de gebruiker zelf een CSV-bestand aanmaken met een template gelijk aan de originele prijsbestanden. Voor een uitgebreide toelichting verwijzen we u naar de volgende pagina [[onderdeel G.2|G.2 Default   Geavanceerde analyse I   aanpassen van energieprijzen]].

**Bronnen**
* Klimaat- en Energieverkenning (KEV) 2019, Planbureau voor de Leefomgeving, url:
https://www.pbl.nl/publicaties/klimaat-en-energieverkenning-2019


