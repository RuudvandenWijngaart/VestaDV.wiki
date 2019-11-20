De Leidraad versie van Vesta MAIS heeft een afwijkende installatie van de default versie van Vesta MAIS. De stappen om de Leidraad versie te installeren worden in dit onderdeel uitgelegd. De systeemvereisten voor de Leidraad versie zijn hetzelfde als de default versie van Vesta MAIS, zie hiervoor pagina [[B.1 Installeren]].

## Installatie van Leidraad versie Vesta MAIS
Om de met de Leidraad versie van Vesta MAIS te werken dienen de volgende stappen doorlopen te worden:

**1. Aanmaken folderstructuur**

_Optioneel_: De Leidraad versie kan naast de default versie van Vesta MAIS geïnstalleerd worden, door dezelfde folderstructuur te gebruiken. Het aanmaken van een nieuwe folderstructuur is in principe niet nodig. Echter, om het overzicht te bewaren tussen de verschillende versies kan het handig zijn om een eigen nieuwe folderstructuur te maken voor de Leidraad versie. Zie hiervoor de volgende stappen. Als je de default versie van het model niet hebt geïnstalleerd is het verplicht om de volgende stappen doorlopen te worden.

* Maak een hoofdfolder onder de root van de schijf aan genaamd `Vesta-Leidraad` of kies een eigen gekozen naam en bovenliggende folderstructuur. 
* Maak in de folder `Vesta-Leidraad` de volgende folders aan: `PD` en `LD`. PD staat voor Project Directory en LD staat voor Local Data.

**2. Installatie VestaDV-Leidraad project map:**
* Ga naar de ['VestaLeidraad' branch](https://github.com/RuudvandenWijngaart/VestaDV) op de 'code' pagina van Github en klik op de groene knop "Clone or Download" en kies voor "Download zip".
* Plaats de uitgepakte bestanden (de map VestaDV-Leidraad[versienummer]) in de map genaamd `PD`.

**3. Installatie Vesta Leidraad SourceData:**
* Download de SourceData zip file van [[deze webpagina| https://geoservice.pbl.nl/download/opendata/VESTA/Leidraad/SD_VestaLeidraadOktober2019.zip]].

* Pak deze bestanden uit in de `Vesta-Leidraad` hoofd-folder. Gebruik hiervoor zip-software zoals WinRAR of 7Zip. De standaard Windows zip-software werkt hiervoor niet (!). De zip-file is password-protected en kan worden opgevraagd bij het Vesta MAIS team van PBL (zie hiervoor pagina [[B.1 Installeren]]). _Het password is hetzelfde als bij de default versie van Vesta MAIS._ 
* Na het uitpakken van de source data wordt de map `Leidraad` aangemaakt. Voor gemak hernoem deze map naar `SourceDataLeidraad[datum]`, waarbij [datum] staat voor het moment wanneer deze sourcedata is vrij gegeven (bijvoorbeeld: Oktober2019).

Na deze installatiestappen waarbij gebruik is gemaakt van de standaard paden dient de gehele folderstructuur er als volgt uit te zien:

* Hoofdmap: `C:\Vesta-Leidraad`
* PD-map: `C:\Vesta\PD`
* LD-map: `C:\Vesta\LD`
* SourceData-map: `C:\Vesta\SourceDataLeidraad[datum]`

In de Windowsverkenner ziet dat er als volgt uit:
 
[[images/mapstructuur_vestaleidraad.jpg]]

## Installatie GeoDMS software

