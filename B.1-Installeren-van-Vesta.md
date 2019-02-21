# Vraag vanuit het Vesta team
Voordat u aan de slag gaat met Vesta, willen we u vragen om wat eenvoudige gegevens ter informatie te versturen naar het Vesta team. De reden dat we dit vragen is dat we vanuit GitHub geen informatie krijgen wie het model allemaal downloaden. Om toch een idee te krijgen wat betreft de toepassing van Vesta vragen we u daarom de volgende gegevens door te sturen naar Info-Vesta@pbl.nl:
-	Naam
-	Emailadres
-	Telefoonnummer
-	Organisatie/bedrijf
-	Korte beschrijving van het doel waarvoor u Vesta wil gebruiken

Dit is geheel vrijblijvend, maar u zou ons er wel mee helpen. 
Dan volgen nu de stappen om het Vesta model te installeren.

# Technische vereisten

Ten behoeve van de installatie is het noodzakelijk om over de volledige admin-rechten op de laptop te beschikken.
De hardware-vereisten voor het installeren en runnen van Vesta zijn:  
a.       RAM: minimaal 8 Gb  
b.       HD/SSD: minimaal 30 Gb beschikbaar, waarvan:  
-    ongeveer 10 Gb nodig is voor SourceData  
-    ongeveer 100 Mb voor de GeoDMS software en de Vesta project data;  
-    en de rest voor opslag van (tussen) resultaten.  
  
De software-vereisten voor het installeren en runnen van Vesta zijn:  
a.       Operating system: 64 bits versie van Windows x64  
b.       Windows versie: Vista, 7, 8, of 10  
  
# Installatie Vesta
Alvorens met Vesta te kunnen werken dienen de volgende zes stappen doorlopen te worden:

* Aanmaken folderstructuur:    
Maak een hoofdfolder onder de root van de schijf aan genaamd "Vesta" of kies een eigen gekozen naam en bovenliggende folderstructuur. Maak in de folder Vesta de volgende folders aan: "PD" en "LD". PD staat voor Project Directory en LD staat voor Local Data.

* Installatie VestaDV project map:  
Ga naar https://github.com/RuudvandenWijngaart/VestaDV en klik op de groene knop "Clone or Download" en kies voor Download zip. Plaats de uitgepakte bestanden (de map VestaDV-master) in de map genaamd "PD". (Let op bij uitpakken, selecteer de PD-map).

* Installatie Vesta SourceData:  
Laadt de SourceData zip file van [[deze webpagina| https://geoservice.pbl.nl/download/opendata/VESTA/V33/]] en pak deze uit in de Vesta-folder. Hierbij kan op dit moment worden gekozen tussen twee SourceData bestanden, met (SourceData32.zip) of zonder Ruimtelijke Ontwikkeling (SourceData32_Ruimtelijke_Ontwikkeling_uit.zip). Download het SourceData bestand dat u wilt gebruiken, voor de werking van Vesta heeft u maar één van deze bestanden nodig. De zip-file is password-protected en kan worden opgevraagd bij het Vesta-team van PBL. Mocht de ftp site niet werken, dan kunt u contact opnemen met info-vesta@pbl.nl, dan versturen we u het bestand via wetransfer. Op de ftp-site staat ook nog de oude versie van de SourceData behorende bij github-versie 53f08425ef0ba16078b240821400a2e716e6c3e4 (19 april 2018) genaamd SourceData31.

Na deze installatiestappen dient de gehele folderstructuur er als volgt uit te zien in de Windows Verkenner:  
[[images/mapsstructuur_vesta.jpg]]

# Installatie GeoDMS software:  
Browse naar http://wiki.objectvision.nl/index.php/GeoDms_Setups  
en kies
GeoDms Version 7.182 for x64  
Klik in het volgende scherm op x64  
Kies voor de default voorgestelde bestandslocaties indien er geen reden is om hiervan af te wijken.

[[images/installatieschermen_setup_geodms7180.jpg]]  
Voorbeeld van installatiescherm voor versie 7.180

# Installatie overige software
* Installatie editor:  
Ten behoeve van het raadplegen van de code dient de Crimson Editor te worden geïnstalleerd, ga naar:  
http://www.crimsoneditor.com  
Klik linksboven op het kopje download  
Klik op: Crimson Editor 3.70 Release (Sep. 22, 2004, 1224KB) - from this site  
Kies voor de default voorgestelde bestandslocaties indien er geen reden is om hiervan af te wijken.
[[images/crimson_editor_setup_370.jpg]]  

* Installatie Python:  
Ten behoeve van verdere verwerking van de Vesta-reken-resultaten dient nog als laatste het volgende geïnstalleerd te worden, ga naar:  
https://www.python.org/download/releases/2.7    
Browse een stukje naar beneden en kies:  
Windows X86-64 MSI Installer (2.7.0) 1 (sig)
  
[[images/installatieschermen_setup_python27.jpg]] 

# Overige opmerkingen
Het is mogelijk dat na gehele installatie van Vesta er zich problemen voordoen bij het lezen van aangemaakte bestanden in de LD-folder. Dit kan te maken hebben met de aanwezigheid van een Virusscanner op uw systeem. Het beste is om dan contact op te nemen met uw ICT helpdesk.

Naast Python wordt bij de verwerking van de resultaten ook gebruik gemaakt van Microsoft Excel (Versie 2010 of hoger).
Dit is het programma dat default gebruikt wordt, het is ook mogelijk dit met andere software te doen.

# Controle
Om te controleren of de installatie goed is gegaan kunt u de instructies op  [[F.2 Check werking Vesta na installatie]] volgen.

# Herinstallatie Geodms

Bij herinstallatie van de Geodms is het niet noodzakelijk om de oude Geodms-versie te verwijderen. Verwijderen dient bij voorkeur niet te worden gedaan indien men oude modelresultaten opnieuw zou willen berekenen. Een nieuwe versie van de Geodms wordt op het systeem gezet naast de oude versie (een aparte folder).


# Herinstallatie Vesta

Bij herinstallatie van Vesta dient de folder Vesta geheel te worden verwijderd indien men niet over de oude versie inclusief eventuele resultaten wil blijven beschikken. Vervolgens kunnen de stappen onder de paragraaf "Instructie Vesta" opnieuw worden doorlopen.

Indien men over de oude versie inclusief eventuele resultaten wil blijven beschikken is het advies om de hoofdfolder "Vesta" in stand te houden en een nieuwe folder Vesta_3_20 aan te maken waarna de stappen onder de paragraaf "Instructie Vesta" opnieuw kunnen worden doorlopen. 
Bij het werken met de oude versie dient na het opstarten van de GUI voor de menu-optie " File" te worden gekozen en vervolgens in het uitklapmenu voor " Open Configuration File"; open het oude scenario-bestand door te browsen naar de "Vesta"-folder.

Tevens dienen padnamen in het options menu te worden aangepast onder het tabblad "General settings" (gedeelte paths) voor de LocalDataDir en de SourceDataDir zoals in de screendump hieronder.  
  
[[images/Vesta_oude_versie_options_menu_v2.jpg]]