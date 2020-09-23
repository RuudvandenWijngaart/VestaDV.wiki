_Nota bene: Op dit moment wordt de Vesta MAIS Wiki ge-update. De Vesta MAIS Wiki beschrijft op dit moment Vesta MAIS versie 4.0. Met de aanstaande lancering van Vesta MAIS versie 5.0 (gepland voor oktober 2020) worden de Wiki pagina's allen opnieuw onder de loep genomen. Daarnaast is op 24 september de Startanalyse 2020 versie van het Vesta MAIS model gelanceerd. Meer informatie hierover vind u in [[onderdeel F|F)-Vesta-MAIS-in-de-Leidraad]]._

## Vraag vanuit het Vesta MAIS team
Voordat u aan de slag gaat met Vesta MAIS, willen we u vragen om wat eenvoudige gegevens ter informatie te versturen naar het Vesta MAIS team. De reden dat we dit vragen is dat we vanuit GitHub geen informatie krijgen wie het model allemaal downloaden. Om toch een idee te krijgen wat betreft de toepassing van Vesta MAIS vragen we u daarom de volgende gegevens door te sturen naar Info-Vesta@pbl.nl:
-	Naam
-	Emailadres
-	Telefoonnummer
-	Organisatie/bedrijf
-	Korte beschrijving van het doel waarvoor u Vesta MAIS wil gebruiken

Dit is geheel vrijblijvend, maar u zou ons er wel mee helpen. 
Dan volgen nu de stappen om het Vesta MAIS-model te installeren.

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
b.       Windows versie: 10 en windows 2008 server zijn getest en werken correct. Andere Windows versies draaien Vesta MAIS mogelijk ook correct. Bij eventuele problemen met het runnen van Vesta MAIS wanneer u een andere versie van Windows gebruikt kunt u contact opnemen via Info-Vesta@pbl.nl.
  
## Installatie Vesta MAIS
Alvorens met Vesta MAIS te kunnen werken dienen de volgende drie stappen doorlopen te worden:

**1. Aanmaken folderstructuur:**
* Maak een hoofdfolder onder de root van de schijf aan genaamd `Vesta` of kies een eigen gekozen naam en bovenliggende folderstructuur. 
* Maak in de folder `Vesta` de volgende folders aan: `PD` en `LD`. PD staat voor Project Directory en LD staat voor Local Data.

**2. Installatie VestaDV project map:**
* Ga naar de ['default' branch](https://github.com/RuudvandenWijngaart/VestaDV) op de 'code' pagina van Github en klik op de groene knop "Clone or Download" en kies voor "Download zip".
* Plaats de uitgepakte bestanden (de map VestaDV-[versienummer]) in de map genaamd `PD`.

**3. Installatie Vesta MAIS SourceData:**
* Download de SourceData zip file van [[deze webpagina| https://dataportaal.pbl.nl/downloads/VESTA/V40/SourceData40.zip]].

* Pak deze bestanden uit in de `Vesta` hoofd-folder. Gebruik hiervoor zip-software zoals WinRAR of 7Zip. De standaard Windows zip-software werkt hiervoor niet (!). De zip-file is password-protected en kan worden opgevraagd bij het Vesta MAIS team van PBL. 

Na deze installatiestappen waarbij gebruik is gemaakt van de standaard paden dient de gehele folderstructuur er als volgt uit te zien:

* Hoofdmap: `C:\Vesta`
* PD-map: `C:\Vesta\PD`
* LD-map: `C:\Vesta\LD`
* SourceData-map: `C:\Vesta\SourceData[versienummer]`

In de Windowsverkenner ziet dat er als volgt uit:
 
[[images/mapstructuur_vesta.jpg]]

## Installatie GeoDMS software
GeoDMS wordt gebruikt als de grafische interface van het model. De volgende stappen dienen genomen te worden voor de installatie van GeoDMS:
  
* Browse naar [deze webpagina](http://wiki.objectvision.nl/index.php/GeoDms_Setups) en selecteer: GeoDms Version 7.202. _
* Klik vervolgens in het volgende scherm op _x64_ om GeoDms te downloaden. 
* Kies tijdens de installatie van GeoDms voor de default voorgestelde bestandslocaties indien er geen reden is om hiervan af te wijken.

[[images/setup_geodms7202.jpg]] 

_Voorbeeld van installatiescherm voor versie 7.202_

## Installatie overige software
Twee aditionele software programma's zijn nodig om het Vesta MAIS-model volledig te kunnen besturen:

**1. Installatie Crimson editor:**  
Ten behoeve van het raadplegen van de code dient de Crimson Editor te worden geïnstalleerd.
* Ga naar [deze webpagina](http://www.crimsoneditor.com).
* Klik linksboven op het kopje download  .
* Klik op: _Crimson Editor 3.70 Release (Sep. 22, 2004, 1224KB) - from this site_ . 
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
Bij de installatie van een nieuwe Vesta MAIS-versie dient de folder hoofdfolder Vesta geheel te worden verwijderd indien men niet over de oude versie (inclusief eventuele resultaten) wil blijven beschikken. Vervolgens kunnen de stappen onder de paragraaf "Installatie Vesta MAIS" opnieuw worden doorlopen.

Indien men over de oude versie inclusief eventuele resultaten wil blijven beschikken is het advies om de hoofdfolder `Vesta` in stand te houden, de naam ervan te wijzigen naar "Vesta_[oudeversienummer]" en een nieuwe folder "Vesta_[nieuweversienummer]" aan te maken. Daarna kunnen de stappen onder de paragraaf "Installatie Vesta MAIS" opnieuw  doorlopen worden voor de nieuwe Vesta MAIS installatie. 

Om vervolgens later weer te werken met de oude versie dient na het opstarten van de GUI voor de menu-optie " File" te worden gekozen en vervolgens in het uitklapmenu voor " Open Configuration File"; open de oude runfile door te browsen naar de oude "Vesta_[OudeVersieNummer]"-folder. Tevens dienen padnamen in het options menu te worden aangepast onder het tabblad "General settings" (gedeelte paths) voor de LocalDataDir en de SourceDataDir (zoals beschreven in [[B.2 Instellingen aanpassen en controle na installatie]]).

### Updaten GeoDMS
Bij een nieuwe versie van Vesta MAIS is het soms ook nodig om een nieuwere versie van GeoDMS te gebruiken. Bij de installatie van een nieuwe Geodms-versie is het niet noodzakelijk om de oude GeoDMS versie te verwijderen. Verwijderen dient bij voorkeur niet te worden gedaan indien men oude modelresultaten opnieuw zou willen berekenen (waarvoor de oude versie van GeoDMS noodzakelijk is om deze in te lezen). Een nieuwe versie van de Geodms wordt op het systeem gezet naast de oude versie (een aparte folder).

  
