* **Beschrijving:** 

* **Locatie:** `/model`

* **Hoe werkt het?**


# Voormalig BronData
Net als [[Runfile|B.3.1 Runfile]], [[UserInput1|B.3.2 UserInput1]] en [[UserInput4|B.3.3 UserInput4]] is BronData een .dms-bestand. Alleen waar de bovenstaande bestanden zijn te vinden binnen de map ‘Runs’, is dit bestand te vinden op de volgende directory: \PD\VestaDV-master\model\stam. In deze map staat een groot aantal dms-bestanden, welke samen de modelcode vormen voor het Vesta model. In deze bestanden worden de inputbestanden aangeroepen, zijn parameters opgenomen en staan de rekenregels die Vesta gebruikt om een doorrekening te maken.

Een belangrijk bestand waar veel inputbestanden worden aangeroepen is het bestand BronData.dms, dit zijn bijvoorbeeld energiekentallen (eerder beschreven in het onderdeel [[Energiekentallen|B.2.2 Energiekentallen]]. Daarnaast zijn in het bestand nog enkele invoerparameters opgenomen, zoals de basis voor de berekening van de warmteprijzen van verschillende technologieën. Daarnaast zijn in dit bestand ook de factoren openomen die bepalen hoeveel de investeringskosten van bepaalde technologieën dalen in de toekomst. Voorbeelden van parameters die zijn opgenomen in het bestand BronData.dms:
-	Berekening van de variabele kosten voor warmtelevering door een kolencentrale
-	Optimistische inschatting van de kostenontwikkeling van een elektrische warmtepomp.

Een overzicht van de parameters in de modelcode is te vinden in het bestand [Parameteroverzicht](https://github.com/RuudvandenWijngaart/VestaDV/blob/master/Runs/20180629_Documentatie_Parameters_Invoerbestanden_RunInstellingen_GitHub.xlsx), Binnen dit bestand wordt aangegeven waar de parameter te vinden is binnen de code, dus welke regel en welk bestand. Daarnaast is een korte toelichting gegeven op de parameters en waar mogelijk is een referentie opgenomen.

#Voormalig InfraParams
Net als [[BronData|B.3.4 BronData]] InfraParams.dms te vinden op de volgende directory: \PD\VestaDV-master\model\stam

De naam van dit bestand geeft al aan wat voor type parameters in dit bestand zijn opgenomen, dit zijn namelijk parameters gerelateerd aan de infrastructuur. Hierbij zijn in dit bestand niet alleen parameters opgenomen, maar dit bestand bevat ook de rekenregels gerelateerd aan het verwijderen van gasnetten en het verzwaren van elektriciteitsnetten. Benodigde paramaters voor deze berekening zijn bijvoorbeeld het vastrecht voor gas en elektriciteit en de jaarlijkse kosten voor gastransport. Deze laatste beschrijft de totale kosten in de afgelopen jaren, welke wordt gebruik om de opbrengsten voor de gasinfrastructuur in te schatten. Voorbeelden van parameters die zijn opgenomen in het bestand InfraParams.dms:
- Periodieke aansluitvergoeding voor gas
- Jaarlijkse kosten voor gastransport

# Voormalig ScenarioSpecs
Net als [[BronData|B.3.4 BronData]] en [[InfraParams|B.3.5 InfraParams]] is ScenarioSpecs.dms te vinden op de volgende directory: \PD\VestaDV-master\model\stam

ScenarioSpecs.dms is een bestand wat wordt ingelezen, waarbij dit bestand naast verschillende rekenregels ook input data bevat. Hierbij gaat het voornamelijk om inputdata gerelateerd aan verschillende installaties binnen Vesta. Hierbij kan worden gedacht aan elektrische warmtepompen, hybride warmtepompen, zonneboilers enz. De inputs die worden beschreven zijn algemene karakteristieken zoals de investeringskosten, energetische opbrengsten en installatie-specifieke parameters. Bij deze laatste karakteristieken kan worden gedacht aan de Coefficient of Performance (COP) van warmtepompen. Een overzicht van deze parameters is te vinden in het document [Parameteroverzicht](https://github.com/RuudvandenWijngaart/VestaDV/blob/master/Runs/20180629_Documentatie_Parameters_Invoerbestanden_RunInstellingen_GitHub.xlsx). Naast de installatie-gerelateerde parameters worden ook een aantal gebouw-gerelateerde parameters in dit bestand vastgesteld, zoals de aansluitbijdrage voor woningen. Enkele voorbeelden van parameters opgenomen in ScenarioSpecs.dms zijn:
-	Minimale & Maximale investeringskosten van een zonneboiler
-	Coefficient of Performance van elektrische warmtepomp
-	Aandeel van warmtevraag gedekt door gas bij een hybride warmtepomp
-	Aansluittarief voor utiliteit
-	Beschikbaar dakoppervlak utiliteit voor zonnepanelen en zonneboilers
