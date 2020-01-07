**_Disclaimer: momenteel werkt de batch procedure niet correct. Dit wordt binnenkort geüpdatet._**

Op deze pagina wordt beschreven welke stappen moeten worden gezet om tot resultaten te komen met de batch procedure. Hierbij wordt ervan uitgegaan dat een gebruiker toekomstscenario’s heeft gedefinieerd middels [[runfiles | D.1 Doorrekening van een run]] en deze data nu wil omzetten in analyseerbare resultaten. Standaard wordt met de batch procedure alle resultaten in het model berekend. De gebruiker kan ook ervoor kiezen om slechts een selectie van resultaten door te rekenen.

Belangrijk om hierbij te vermelden is dat de stappen die op deze pagina worden beschreven uitgaan van een analyseniveau op nationale schaal. Vesta MAIS is in de voorbeeldberekeningen alleen gedraaid op nationale schaal en de bewerkingsstappen zijn daarom ook gebaseerd op uitvoer van dit niveau.

## Stappenplan batch procedure
In de map 'Runs' (locatie: `%ProjDir%\Runs\`) worden verschillende soorten runs weergegeven, waarbij elke run weer een toekomstscenario verkent met verschillende beleidsmaatregelen of omgevingsomstandigheden (zoals opgezet in onderdeel [[D.1 Doorrekening van een run]]. Maar voordat we de resultaten kunnen analyseren moeten we het model nog wel aanzetten. Om Vesta MAIS te draaien in batch-mode is er niet een grote knop met ' Start'  erop of iets dergelijks, maar hiervoor moet een bestand worden geactiveerd. Met de batch procedure worden alle resultaten in het model berekend. Indien de gebruiker slechts een selectie wil van de resultaten, bekijk dan ook het paragraaf _Selectie van resultaten met batch procedure_.

Hiervoor moeten een aantal stappen worden doorlopen:

**1.** De gebruiker klikt met de rechtermuisknop in de windows verkenner op het bestand **RunList.bat** (locatie: `%ProjDataDir%\batch\RunList.bat`), waarbij in het oppopmenu de knop 'Edit file' aangeklikt moet worden. Hiermee wordt een editor geopend (bijvoorbeeld notepad, afhankelijk van de bestandsassociatie met de bat-extensie) met daarin enkele regels tekst. De regels vertegenwoordigen de namen van de runs welke worden gedraaid. In de afbeelding hieronder wordt de Referentie run aangeroepen.

[[images/bat_bestand_runs.jpg]]
_Voorbeeld van RunList.bat geopend in notepad._

**2.** Wanneer de gebruiker zijn/haar eigen runs wil draaien moeten de namen van deze runs worden ingevuld worden conform het voorbeeld in de afbeelding. Zorg ervoor dat de namen exact hetzelfde zijn zoals de namen van de runs zelf (de naam van de run van het dms-bestand).

**3.** Als alle namen goed overgenomen zijn dan moet de gebruiker het bestand opslaan onder dezelfde naam (Runlist.bat)

**4.** Open RunAll.bat in een editor (crimson) en pas het pad naar de LD-folder aan zoals zelf is ingesteld door de gebruiker (bijvoorbeeld van `C:\LD` naar `C:\Vesta\LD` indien wordt aangehouden aan de eerste voorgestelde paden in onderdeel [[B.1 Installeren]]). Ook dient in dit bestand verwezen te worden naar de juiste versie van GeoDMS (zie regel 3 op de afbeelding)

[[images/runAll_bat.jpg]]
_Aanpassen van het pad naar LD in RunAll.bat en de versie van GeoDMS in een editor._

**5.** Dubbelklik met de linkermuisknop op het bestand **RunAll.bat** Als alles goed gaat opent er nu een Command Prompt-scherm (een soort van MS-DOS Prompt),  scherm waar een aantal regels worden weggeschreven. Na deze regels komt de naam van de eerste run in beeld aan het einde van een Command Prompt-regel. Dit zal gedurende een periode blijven staan, het model is op dat moment aan het rekenen voor de betreffende run(s).

[[images/RunAllPbl_bat_v2.jpg]]
_Voorbeeld van RunAll.bat geactiveerd in Command Prompt (cmd.exe)._

**6.** Indien de CalcCache reeds gevuld is komt eerst de melding (zie onderstaande figuur):
'Removing CalcCache? C:\LD\VestaDV-master\CCRUN, Are you sure (Y/N)?'. Kies Y indien men eerder aangemaakte tijdelijke tussenresultaten wil verwijderen. Kies N indien men nog gebruik wilt maken van reeds eerder aangemaakte tijdelijke tussenresultaten.

[[images/melding_removing_calccache_bij_bat.jpg]]  
_Voorbeeld melding Removing CalcCache._

**6.** Na verloop van tijd zullen de resultaten worden opgeslagen in de Local Data directory onder `%LocalDataDir%\_runnaam_\`. Hier kunnen de resultaten bekeken worden.

**Het eindresultaat**

Wanneer het model klaar is met het berekenen van de 1e run, dan gaat deze verder met de 2e run mocht deze gespecificeerd zijn. Op dit moment is het mogelijk om maximaal 5 runs op te nemen in de Runlijst (Runlist.bat).

Het eindresultaat van deze stap kunnen dus bijvoorbeeld 5 mappen met resultaten zijn (met de betreffende run-naam in `%LocalDataDir%\Runs\`). De 5 mappen staan hierbij voor de mogelijke 5 runs samengesteld door de gebruiker.

Bij het veelvuldig draaien van runs kan het handig zijn om enige kennis te bezitten van de functie en werking van de Local Data (LD) map en de CalcCache daarin waarin (tussen)resultaten worden opgeslagen. Bij foutmeldingen in het MS-DOS scherm kan het soms noodzakelijk zijn de folders in deze Local Data map geheel te wissen. Voor meer info, zie de volgende [link](http://www.objectvision.nl/geodms/calccache-guide).

Voor meer informatie over het gebruik van de GeoDmsRun.exe, zie de volgende [link](http://www.objectvision.nl/geodms/users-guide/geodms-run).

## Selectie van resultaten
**Wordt binnenkort geüpdatet**
