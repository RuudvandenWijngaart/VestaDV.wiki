# De doorrekening van een toekomstscenario
Vesta maakt het mogelijk om toekomstscenario’s te verkennen voor de ontwikkeling van de energievraag in de gebouwde omgeving. Hierbij wordt inzicht verkregen in de doorwerking van bijvoorbeeld beleidsinstrumenten en andere omgevingsvariabelen op de gebouwde omgeving. Elk scenario dat met Vesta gedraaid wordt genereert een aanzienlijke hoeveelheid data. Niet al deze data wordt feitelijk gebruikt binnen de analyses van Vesta-resultaten, omdat veel data voornamelijk wordt gegenereerd als tussenresultaat om de uiteindelijke berekeningen te kunnen uitvoeren. De relevante data wordt weggeschreven tijdens het draaien van het Vesta model in de zogenaamde batch-mode. 

In deze wiki wordt beschreven welke stappen moeten worden gezet om te komen van modeloutput naar analyseerbare grafieken en tabellen. Hierbij wordt ervan uitgegaan dat een gebruiker verschillende toekomstscenario’s heeft gedraaid binnen Vesta en deze data nu wil omzetten in analyseerbare resultaten. 
Belangrijk om hierbij te vermelden is dat de stappen die in deze wiki worden beschreven uitgaan van een analyseniveau op nationale schaal. Vesta is in de voorbeeldberekeningen alleen gedraaid op nationale schaal en de bewerkingsstappen zijn daarom ook gebaseerd op uitvoer van dit niveau.

# Genereren van run-output
Binnen de Vesta modellering wordt de term toekomstscenario zelf niet gebruikt, maar een toekomstscenario wordt een run genoemd. In de map ' Runs' worden verschillende soorten runs weergegeven, waarbij elke run weer een toekomstscenario verkent met verschillende beleidsmaatregelen of omgevingsomstandigheden. Maar voordat we de resultaten kunnen analyseren moeten we het model nog wel aanzetten. Om Vesta te draaien in batch-mode is er niet een grote knop met ' Start'  erop of iets dergelijks, maar hiervoor moet een bestand worden geactiveerd.

Wanneer de gebruiker de runs heeft samengesteld, dan moeten deze runs feitelijk gedraaid gaan worden. Hiervoor moeten een aantal stappen worden doorlopen:

Stap 1: De gebruiker klikt met de rechtermuisknop in de windows verkenner op het bestand **Runlist.bat** (in de map Runs), waarbij in het oppopmenu de knop 'Edit file' aangeklikt moet worden. Hiermee wordt een editor geopend (bijvoorbeeld notepad, afhankelijk van de bestandsassociatie met de bat-extensie) met daarin enkele regels tekst. De regels vertegenwoordigen de namen van de runs welke worden gedraaid.
[[images/bat_bestand_runs.jpg]]
Voorbeeld van Runlist.bat geopend in notepad

Stap 2: Wanneer de gebruiker zijn/haar eigen runs wil draaien moeten de namen van deze runs worden ingevuld waar de namen van de huidige runs staan. Zorg ervoor dat de namen exact hetzelfde zijn zoals de namen van de runs zelf (de naam van de run van het dms-bestand).

Stap 3: Als alle namen goed overgenomen zijn dan moet de gebruiker het bestand opslaan onder dezelfde naam (Runlist.bat)

Stap 4: Open RunAll.bat in een editor (crimson) en pas het pad naar de LD-folder aan (bijvoorbeeld van C:\LD naar C:\Vesta\LD indien wordt aangehouden aan de eerste voorgestelde paden).

[[images/runAll_bat.jpg]]
Aanpassen van het pad naar LD in RunAll.bat in een editor

Stap 5: Dubbelklik met de linkermuisknop op het bestand **RunAll.bat** Als alles goed gaat opent er nu een Command Prompt-scherm (een soort van MS-DOS Prompt),  scherm waar een aantal regels worden weggeschreven. Na deze regels komt de naam van de eerste run in beeld aan het einde van een Command Prompt-regel. Dit zal gedurende een periode blijven staan, het model is op dat moment aan het rekenen voor de betreffende run(s).

[[images/RunAllPbl_bat_v2.jpg]]
Voorbeeld van RunAll.bat geactiveerd in Command Prompt (cmd.exe) 

Indien de CalcCache reeds gevuld is komt eerst de melding (zie onderstaande screendump):
Removing CalcCache?
C:\LD\VestaDV-master\CCRUN, Are you sure (Y/N)?  

Kies Y indien men eerder aangemaakte tijdelijke tussenresultaten wil verwijderen. Kies N indien men gebruik wilt maken van reeds eerder aangemaakte tijdelijke tussen resultaten.

[[images/melding_removing_calccache_bij_bat.jpg]]  
Voorbeeld melding Removing CalcCache

Na verloop van tijd zal er in de 'Runs' map een nieuwe map ontstaan met dezelfde naam als de 1e run. In deze map worden de resultaten van deze map weggeschreven (zie de onderstaande screendump), waarbij eerst 2010 zichtbaar wordt en daarna de andere zichtjaren worden berekend.

[[images/relatie_rundms_folderresultaat.jpg]]


Wanneer het model klaar is met het berekenen van de 1e run, dan gaat deze verder met de 2e run mocht deze gespecificeerd zijn. Op dit moment is het mogelijk om maximaal 5 runs op te nemen in de Runlijst (Runlist.bat). De reden hiervoor is dat in de verwerking nu ook 5 scenario's worden gebruikt en het hierdoor goed op elkaar aansluit.

Het eindresultaat van deze stap kunnen dus 5 mappen met resultaten zijn in de map 'Runs' . De 5 mappen staan hierbij voor de mogelijke 5 runs samengesteld door de gebruiker.

Bij het veelvuldig draaien van runs kan het handig zijn om enige kennis te bezitten van de functie en werking van de Local Data (LD) map en de CalcCache daarin waarin (tussen)resultaten worden opgeslagen. Bij foutmeldingen in het MS-DOS scherm kan het soms noodzakelijk zijn de folders in deze Local Data map geheel te wissen. Het verwijderen van de LD-map verdient bij voorkeur plaats te vinden door middel van de toetsencombinatie SHIFT DELETE. Dit voorkomt dat een grote hoeveelheid bestanden in de prullenbak (recycle bin) belanden en schijfruimte vragen. Voor meer info, zie [[http://www.objectvision.nl/geodms/calccache-guide]]


Voor meer informatie over het gebruik van de GeoDmsRun.exe, zie [[http://www.objectvision.nl/geodms/users-guide/geodms-run]].
