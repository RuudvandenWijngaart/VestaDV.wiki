Net als [[BronData|B.3.4 BronData]] en [[InfraParams|B.3.5 InfraParams]] is ScenarioSpecs.dms te vinden op de volgende directory: \PD\VestaDV-master\cfg\stam

ScenarioSpecs.dms is een bestand wat wordt ingelezen, waarbij dit bestand naast verschillende rekenregels ook input data bevat. Hierbij gaat het voornamelijk om inputdata gerelateerd aan verschillende installaties binnen Vesta. Hierbij kan worden gedacht aan elektrische warmtepompen, hybride warmtepompen, zonneboilers enz. De inputs die worden beschreven zijn algemene karakteristieken zoals de investeringskosten, energetische opbrengsten en installatie-specifieke parameters. Bij deze laatste karakteristieken kan worden gedacht aan de Coefficient of Performance (COP) van warmtepompen. Een overzicht van deze parameters is te vinden in het document [Parameteroverzicht](https://github.com/RuudvandenWijngaart/VestaDV/blob/master/Runs/20180629_Documentatie_Parameters_Invoerbestanden_RunInstellingen_GitHub.xlsx). Naast de installatie-gerelateerde parameters worden ook een aantal gebouw-gerelateerde parameters in dit bestand vastgesteld, zoals de aansluitbijdrage voor woningen. Enkele voorbeelden van parameters opgenomen in ScenarioSpecs.dms zijn:
-	Minimale & Maximale investeringskosten van een zonneboiler
-	Coefficient of Performance van elektrische warmtepomp
-	Aandeel van warmtevraag gedekt door gas bij een hybride warmtepomp
-	Aansluittarief voor utiliteit
-	Beschikbaar dakoppervlak utiliteit voor zonnepanelen en zonneboilers
