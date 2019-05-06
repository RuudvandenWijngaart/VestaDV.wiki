Stappen:

1. Open een Vesta model configuratie in de GeoDmsGui.exe en ga naar /RunContext/Y20x0/VestaRunData/Onderhoud/Rj_Precario_m

2. Zorg dat de detail-Page (te toggelen met Ctrl-1) zichtbaar is op het tabblad Metadata, hier is een brondocument te zien.

3. Druk op Ctrl-E: Uw tekst editor opent `%projDir%\model\stam\CalculationSchemes\VestaRun.dms` met de cursor bij de definitie van Rj_Precario_m. Hier is te zien:

> 	`parameter<Eur_Yr_m> Rj_Precario_m := 4.3[Eur_Yr_m]`

> 	`, Source = "email Gijs de Man dd 22-02-2016"`

> 	`, Descr = "Precario als prijs per meter pijp per jaar"`

> 	`, url = "http://decentrale.regelgeving.overheid.nl/cvdr/xhtmloutput/Historie/Leiden/386935/386935_1.html";`

Hier is de precario per meter pijpleiding in eur per jaar in te stellen. Let op dat bij wijziging deze definitie effect heeft op alle zichtjaren en in alle hierna uit te voeren runs in dezelfde %projDir% aangezien deze modelconfiguratie file  vanuit alle runs (indirect) wordt aangeroepen.

3. Wijzig, sla op (Ctrl-S) en ga terug naar de GeoDmsGui en druk op Ctrl-R om het model opnieuw te laden, verbeter eventuele sytax fouten. Let op dat wijziging van deze definitie effect heeft op alle zichtjaren en in alle hierna uit te voeren runs in dezelfde %projDir% aangezien deze modelconfiguratie file  vanuit alle runs (indirect) wordt aangeroepen.


4. controleer het rekenresultaat door op Ctrl-D te drukken.

5. Regenereer alle resultaten mbv RunAll.bat zoals beschreven bij eerdere use cases.

