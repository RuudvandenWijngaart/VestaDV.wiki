De distributiekosten per vierkante meter gebied van WKO zijn gebaseerd op de case: gemiddeld 6000 euro/woning; 187 woningen en gebiedsoppervlakte 15741 m2. Verander de distributiekosten zodanig dat dit overeenkomt met een andere praktijkwaarde (naar eigen inzicht).

## Welke bestanden heb ik nodig?
* WKO.dms, te vinden in:  `C:\Vesta\PD\VestaDV-master\model\stam\CalculationSchemes\AanbodOpties\WKO.dms`

## Stappenplan:

1. Open een Vesta model configuratie in de GeoDmsGui.exe en ga naar `/Tussenresultaten/Y20x0/GebiedsAllocatie/WKO/impl/Ki_distr`

2. Druk op Ctrl-E: Uw tekst editor opent `WKO.dms` met de cursor bij de definitie van Ki_distr.

3. Wijzig, sla op (Ctrl-S) en ga terug naar de GeoDmsGui en druk op Ctrl-R om het model opnieuw te laden, verbeter eventuele sytax fouten. Let op dat wijziging van deze definitie effect heeft op alle zichtjaren en in alle hierna uit te voeren runs in dezelfde %projDir% aangezien deze modelconfiguratie file  vanuit alle runs (indirect) wordt aangeroepen.

4. Controleer het rekenresultaat door op Ctrl-D te drukken.

5. Regenereer alle resultaten mbv RunAll.bat zoals beschreven bij eerdere use cases.
