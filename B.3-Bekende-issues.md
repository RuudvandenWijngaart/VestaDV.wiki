Bekende issue bij het installeren van en het werken werken met Vesta en de GeoDMS software:

* Foutmelding bij eerste keer starten van de GeoDmsGui.exe (na installatie):
_The program can't start because api-ms-win-crt-runtime-l1-1-0.dll is missing from your computer_

   Zie: http://www.objectvision.nl/geodms/known-issues/installation-error 

* Brondata kan niet worden gelezen:
Na het openen van de GeoDMSGUI met het Vesta project en het opvragen van brondata worden items rood en verschijnen foutmeldingen over het niet kunnen lezen van data.

   Zie: http://www.objectvision.nl/geodms/known-issues/missing-sourcedata

* Vesta draait al:
Er kan 1 versie van Vesta (GUI or Batch) tegelijk draaien, als meerdere versies worden opgestart verschijnt een foutmelding over een gelockte CalcCache.

   Zie: http://www.objectvision.nl/geodms/known-issues/another-running-instance 

* Sommige virusscanners kunnen de werking van Vesta verstoren (bijvoorbeeld Avast Antivirus).

* Andere known issues voor de GeoDMS, zie: http://www.objectvision.nl/geodms/known-issues

* Het inlezen van csv-bestanden in Excel gaat fout

Het decimale scheidingsteken in de csv bestanden is altijd een punt. Dit geeft problemen indien het scheidingstekens van het systeem op niet op een punt (bijvoorbeeld een komma) staat. Dit is het geval bij sommige landinstellingen van het operating systeem zoals "Dutch (Netherlands)". Er zijn twee mogelijke oplossingen:

    **1.** Zorg ervoor dat het operating systeem de punt als decimaal scheidingsteken hanteert. Bij Windows 10 gaat dit als volgt. Ga naar Windows System, Control Panel, Region, tabblad Formats en zet Format op "English (United States)". Excel hanteert dan automatisch de punt als decimaal scheidingsteken. Zie de eerste onderstaande screendump.

    **2.** Zorg ervoor dat Excel de punt als decimaal scheidingsteken hanteert (het operating systeem hoeft dan niet te worden aangepast). Als voorbeeld hoe je dat kan doen gaan we hier uit van versie Excel 2016. De instellingen in versie Excel 2016 kun je wijzigen onder Options, Advanced. Vink "Use system seperators" uit en kies als "Decimal separator" de punt en voor de "Thousands seperator" de komma. Zie de tweede onderstaande screendump.

[[images/decimale_scheidingsteken_landinstellingen_windows10.jpg]]
  
  
[[images/decimale_scheidingsteken_in_excel.jpg]]

Voor info over het decimale scheidingsteken in Windows 2007, zie het volgende microsoft office issue:  
<a href="https://support.office.com/nl-nl/article/Het-scheidingsteken-voor-duizendtallen-of-decimalen-wijzigen-c093b545-71cb-4903-b205-aebb9837bd1e" target="_blank">Het-scheidingsteken-voor-duizendtallen-of-decimalen-wijzigen</a>



 