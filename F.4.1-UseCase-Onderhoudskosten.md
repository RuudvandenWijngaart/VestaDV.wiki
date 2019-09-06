In Vesta kunnen verschillende onderhoudsposten verandert worden. De verschillende onderhoudsposten staan in Kengetallen.dms en zijn gedefineerd als een jaarlijkse rate op de uitgevoerde initiele investeringen. De parameter R_Onderhoud definieert het aandeel netto onderhoudskosten als aandeel van de totale O&M kosten. Het overige aandeel is ter dekking van de Administratiekosten die standaard de helft van de totale O&M kosten zijn. De onderhoudspost `Rj_WOS := 0.03 [_yr] / R_Onderhoud;` geeft dus aan dat de totale jaarlijkse O&M kosten gerelateerd aan Warmte Overdracht Stations 0.03 / 0.5 = 0.06 = 6% van de initiele investeringen daarin bedragen.

## Welke bestanden heb ik nodig?
* Kengetallen.dms, te vinden in: `C:\Vesta\PD\VestaDV-master\model\Kengetallen.dms`

## Stappenplan:

1. Open een Vesta model configuratie in de GeoDmsGui.exe en ga naar `/Invoer/Kengetallen/Onderhoud/`

2. Druk op Ctrl-E: Uw tekst editor opent Kengetallen.dms. Hierin staan verschillende onderhoudsposten. Verander de gewenste onderhoudspost.

3. Wijzig, sla op (Ctrl-S) en ga terug naar de GeoDmsGui en druk op Ctrl-R om het model opnieuw te laden, verbeter eventuele sytax fouten.  Let op dat wijziging van deze definitie effect heeft op alle zichtjaren en in alle hierna uit te voeren runs in dezelfde %projDir% aangezien deze modelconfiguratie file  vanuit alle runs (indirect) wordt aangeroepen.

4. Controleer het rekenresultaat door op Ctrl-D te drukken.

5. Regenereer alle resultaten mbv RunAll.bat.

