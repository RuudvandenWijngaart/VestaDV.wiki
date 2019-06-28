Vesta kan een kostenpost precario opnemen voor warmteinfrastructuur. Precario is de gemeentelijke belasting voor het grondgebruik van infrastructuren. Deze belasting wordt niet meer geheven. Echter, deze functionaliteit zit nog in het model en kan gebruikt worden om de effecten van belastingen op de warmtevoorziening te verkennen.

## Welke bestanden heb ik nodig?
Kengetallen.dms, te vinden in: C:\Vesta\PD\VestaDV-master\model\Kengetallen.dms

## Stappenplan:

1. Open een Vesta model configuratie in de GeoDmsGui.exe en ga naar /Tussenresultaten/Y20x0/Kengetallen/Onderhoud/Rj_Precario_pm

2. Zorg dat de detail-Page (te toggelen met Ctrl-1) zichtbaar is op het tabblad Metadata, hier is een brondocument te zien.

3. Druk op Ctrl-E: Uw tekst editor opent Kengetallen.dms met de cursor bij de definitie van Rj_Precario_mp. Hier is te zien:

* `parameter<Eur_Yr_m> Rj_Precario_m := 0[Eur_Yr_m]`

Hier is de precario per meter pijpleiding in eur per jaar in te stellen. Let op dat bij wijziging deze definitie effect heeft op alle zichtjaren en in alle hierna uit te voeren runs in dezelfde %projDir% aangezien deze modelconfiguratie file  vanuit alle runs (indirect) wordt aangeroepen.

3. Wijzig, sla op (Ctrl-S) en ga terug naar de GeoDmsGui en druk op Ctrl-R om het model opnieuw te laden, verbeter eventuele sytax fouten. Let op dat wijziging van deze definitie effect heeft op alle zichtjaren en in alle hierna uit te voeren runs in dezelfde %projDir% aangezien deze modelconfiguratie file  vanuit alle runs (indirect) wordt aangeroepen.

4. controleer het rekenresultaat door op Ctrl-D te drukken.

5. Regenereer alle resultaten mbv RunAll.bat.

