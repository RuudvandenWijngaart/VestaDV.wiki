## Vraag vanuit het Vesta MAIS team
Voordat u aan de slag gaat met Vesta MAIS, willen we u vragen om wat eenvoudige gegevens ter informatie te versturen naar het Vesta MAIS team. De reden dat we dit vragen is dat we vanuit GitHub geen informatie krijgen wie het model allemaal downloaden. Om toch een idee te krijgen wat betreft de toepassing van Vesta MAIS vragen we u daarom de volgende gegevens door te sturen naar Info-Vesta@pbl.nl:
-	Naam
-	Emailadres
-	Telefoonnummer
-	Organisatie/bedrijf
-	Korte beschrijving van het doel waarvoor u Vesta MAIS wil gebruiken

Dit is geheel vrijblijvend, maar u zou ons er wel mee helpen. 
Dan volgen nu de stappen om het Vesta MAIS-model te installeren.

_**18-1-2022: momenteel ondersteunt Ecorys PBL bij het beheren van Info-Vesta@pbl.nl. Als u liever niet wilt dat Ecorys uw bericht aan Info-Vesta@pbl.nl inziet, dient u dit expliciet aan te geven in uw bericht.**_

## Technische vereisten

Ten behoeve van de installatie is het noodzakelijk om over de volledige admin-rechten op de laptop te beschikken.
De hardware-vereisten voor het installeren en runnen van Vesta MAIS zijn:  
a.       RAM: minimaal 16 Gb  
b.       HD/SSD: minimaal 30 Gb beschikbaar, waarvan:  
-    ongeveer 10 Gb nodig is voor SourceData  
-    ongeveer 100 Mb voor de GeoDMS software en de Vesta MAIS project data;  
-    en de rest voor opslag van (tussen) resultaten.  
-    _let op: wanneer je de Vesta MAIS versies Leidraad 2019 of Leidraad 2020 gebruikt en de batches gaat runnen om de datapakketten voor de gemeentes en NL als geheel door te rekenen stijgt de benodigde harddisk ruimte van minimaal 30 Gb richting 150 Gb._
  
De software-vereisten voor het installeren en runnen van Vesta MAIS zijn:  
a.       Operating system: 64 bits versie van Windows x64  
b.       Windows versie: 10 en Windows 2008 server zijn getest en werken correct. Andere Windows versies draaien Vesta MAIS mogelijk ook correct.
  
## Installatie Vesta MAIS
Alvorens met Vesta MAIS te kunnen werken dienen de volgende drie stappen doorlopen te worden:

**1. Aanmaken folderstructuur:**
* Maak een hoofdfolder onder de root van de schijf (bijv. `C:\`)  aan genaamd `Vesta` of kies een eigen gekozen naam en bovenliggende folderstructuur. 
* Maak in de folder `Vesta` de volgende folders aan: `PD` en `LD`. PD staat voor Project Directory en LD staat voor Local Data.

**2. Installatie VestaDV project map:**
* Ga naar de [master branch](https://github.com/RuudvandenWijngaart/VestaDV) op de 'code' pagina van Github om de laatste default-versie van het model te verkrijgen. Klik op de groene knop 'Clone or Download' en kies voor 'Download zip'. De branch van de laatste default-versie is momenteel 'Vesta50'. _Mocht je aan de slag willen gaan met oudere modelversies, dan kan je via Github navigeren naar de betreffende branch en commits._
* Plaats de uitgepakte bestanden (de map VestaDV-[versienummer]) in de map genaamd `PD`.

**3. Installatie Vesta MAIS SourceData:**
* Download de laatste SourceData50 zip file van [[deze webpagina| https://dataportaal.pbl.nl/downloads/VESTA/V50/202103_SD50.zip]]. _Mocht je aan de slag willen gaan met oudere modelversies, dan heb je de overeenkomende SourceData versie nodig. Oudere SourceDataversies kan je vinden via [[deze webpagina| https://dataportaal.pbl.nl/downloads/VESTA/]]._

* Pak deze bestanden uit in de `Vesta` hoofd-folder. Gebruik hiervoor zip-software zoals WinRAR of 7Zip. De standaard Windows zip-software werkt hiervoor niet (!). De zip-file is password-protected en kan worden opgevraagd bij het Vesta MAIS team van PBL: Info-Vesta@pbl.nl

Na deze installatiestappen waarbij gebruik is gemaakt van de standaard paden dient de gehele folderstructuur er als volgt uit te zien:

* Hoofdmap: `C:\Vesta`
* PD-map: `C:\Vesta\PD`
* LD-map: `C:\Vesta\LD`
* SourceData-map: `C:\Vesta\SourceData[versienummer]`

In de Windowsverkenner ziet dat er als volgt uit:
 
[[images/mapstructuur_vesta.jpg]]

## Installatie GeoDMS software
GeoDMS wordt gebruikt als de grafische user interface (GUI) van het model. De volgende stappen dienen genomen te worden voor de installatie van GeoDMS:
  
* Browse naar [deze webpagina](https://github.com/ObjectVision/GeoDMS/releases/tag/v8.044).
* Download het bestand GeoDms8044-Setup-x64.exe.
* Installeer het setup bestand.
* Kies tijdens de installatie van GeoDMS voor de default voorgestelde bestandslocaties indien er geen reden is om hiervan af te wijken.


![geodmsv8044](https://github.com/RuudvandenWijngaart/VestaDV/assets/106243975/d0b2b7c8-9ee6-4d54-8d34-1b3aecc04430)


## Installatie overige software
Twee additionele software programma's zijn nodig om het Vesta MAIS-model volledig te kunnen besturen:

**1. Installatie Crimson editor:**  
Ten behoeve van het raadplegen van de code wordt aangeraden om de Crimson Editor te installeren.
* Ga naar [deze webpagina](http://www.crimsoneditor.com).
* Klik linksboven op het kopje download  .
* Klik op: _Crimson Editor 3.70 Release (Sep. 22, 2004, 1224KB)_. 
* Tijdens de installatie, kies voor de default voorgestelde bestandslocaties indien er geen reden is om hiervan af te wijken.

[[images/setup_crimson370.jpg]]

**2. Installatie Python:** 
Ten behoeve van verdere verwerking van de resultaten die Vesta MAIS genereert dient nog als laatste Python geïnstalleerd te worden.
* Ga naar [deze webpagina](https://www.python.org/download/releases/2.7).
* Browse een stukje naar beneden en kies: _Windows X86-64 MSI Installer (2.7.0) 1 (sig)_.
* Tijdens de installatie, kies voor de default voorgestelde bestandslocaties indien er geen reden is om hiervan af te wijken.
  
[[images/installatieschermen_setup_python27.jpg]] 

## Updaten van het model

### Updaten van Vesta MAIS
Bij de installatie van een nieuwe Vesta MAIS-versie dient de folder hoofdfolder Vesta geheel te worden verwijderd als je niet over de oude versie (inclusief eventuele resultaten) wil blijven beschikken. Vervolgens kunnen de stappen onder de paragraaf 'Installatie Vesta MAIS' opnieuw worden doorlopen.

Indien je over de oude versie inclusief eventuele resultaten wil blijven beschikken is het advies om de hoofdfolder `Vesta` in stand te houden, de naam ervan te wijzigen naar `Vesta_[oudeversienummer]` en een nieuwe hoofdfolder `Vesta_[nieuweversienummer]` aan te maken. Daarna kunnen de stappen onder het paragraaf 'Installatie Vesta MAIS' opnieuw  doorlopen worden voor de nieuwe Vesta MAIS installatie. 

Om later te werken met de oude versie van Vesta MAIS moet de gebruiker eerste de GeoDMS GUI opstarten, klikken op 'File' en daarna op 'Open Configuration File'. Vervolgens opent de gebruiker de oude runfile door te navigeren naar de oudere `Vesta_[oudeversienummer]` hoofdfolder. Tevens dienen padnamen in het 'Tools/Options' menu te worden aangepast onder het tabblad 'General settings' voor de 'LocalDataDir' en de 'SourceDataDir' (zoals beschreven in [[onderdeel B.2|B.2 Instellingen aanpassen en controle na installatie]]).

### Updaten GeoDMS
Bij een nieuwe versie van Vesta MAIS is het soms ook nodig om een nieuwere versie van GeoDMS te gebruiken. Bij de installatie van een nieuwe GeoDMS-versie is het niet noodzakelijk om de oude GeoDMS-versie te verwijderen. Verwijderen dient bij voorkeur niet te worden gedaan als je de oude modelresultaten opnieuw zou willen berekenen (waarvoor de oude versie van GeoDMS noodzakelijk is). Een nieuwe versie van de GeoDMS wordt op het systeem gezet naast de oude versie (een aparte folder).