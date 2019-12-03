De bron voor de vastgoed informatie voor woningen en utiliteit in Vesta MAIS is de [BAG](https://www.kadaster.nl/bag). De BAG is een historische database waarin voor meerdere tijdsperioden informatie over panden en verblijfsobjecten is opgenomen. In Vesta wordt gebruik gemaakt van een momentopname (een zogenaamd snapshot) uit de BAG.  

De BAG wordt vrijwel dagelijks geupdate en beschikbaar gesteld. Het is mogelijk om de in Vesta MAIS gebruikte BAG te updaten (bijvoorbeeld om vergelijkingen te maken tussen verschillende jaren). Hiervoor kan gebruikt gemaakt worden van dezelfde GeoDMS software als gebruikt in Vesta MAIS.
Wel dient hiervoor de door Object Vision beschikbaar gestelde BAG_Toolkit gedownload te worden, zie hiervoor de volgende [link](http://www.objectvision.nl/geodms/projects/bag-toolkit), sectie: Download. Echter, sinds Vesta MAIS versie 4.0 wordt de BAG-Toolkit meegeleverd met het model. Deze kan je vinden in de volgende map `%ProjDir%\BagTools`.

## Welke bestanden heb ik nodig?
De Bag Toolkit is bedoeld om de BAG te verwerken tot een bruikbare vorm voor meerdere toepassingen, waaronder Vesta MAIS. De Toolkit bestaat uit 3 configuraties, waarvan voor Vesta MAIS de eerste twee relevant zijn:
* Xml2FSS: Om de BAG te converteren van xml-formaat naar het interne fss-formaat van de GeoDMS
* MakeSnapshot: Om een momentopname van de BAG te maken en een aantal relevante afleidingen te doen
* Geocode: Om te geocoderen op basis van de adressen van de BAG

## Update de BAG, Stappenplan
1. Download de BAG van [inspireadressen](http://geodata.nationaalgeoregister.nl/inspireadressen/atom/inspireadressen.xml) (gebruik Internet Explorer). Hier vindt u een zip file met meer dan 3.000 xml files. Unzip het bestand. Vervolgens worden er 8 mapjes aangemaakt, waaronder bijvoorbeeld '999LIG08082019.zip'. Selecteer de 8 mapjes en unzip de mapjes nogmaals. Het resultaat is een map met ongeveer 50,8GB aan .xml bestanden. Hernoem de map met de .xml bestanden naar: 'NGR'

2. Maak de bronfolder: `%SourceDataDir%\BAG\_date_\` aan, waarbij _date_ wordt vervangen door de datum waarop u de BAG-update uitvoert, met als formaat: yyyymmdd. Plaats de NGR map in de aangemaakte bronfolder.

3. Unzip de BAG_Toolkit indien je deze gedownload hebt. En plaats de toolkit in je Vesta folder. Bij standaard instellingen is dat de locatie: `C:\Vesta\`. Sinds Vesta MAIS versie 4.0 wordt de BAG Toolkit meegeleverd in het model, welke je kan vinden in de map `%ProjDir%\BagTools`. In dit geval hoeft de BAG Toolkit niet gedownload te worden.

4. Open het bestand Xml2FSS.dms met een text editor (bijvoorbeeld Crimson Editor).

5. Configueer in dit bestand de datum (_date_), gelijk aan die van stap 1: `parameter<string> date = 'date'`, met als formaat: yyyymmdd. Bewaar het bestand.

6. Open het Xml2FSS.dms in de GeoDMSGUI en update het item: `MaakFSSBestanden`, door te dubbelklikken op het item in de TreeView. Het verwerken van de XML bestanden kan even duren.

7. De resulterende FSS bestanden zijn weggeschreven naar een folder: `%SourceDataDir%\BAG\_date_\FSS.new` folder. Hernoem de FSS.new subfolder naar FSS.

Alle XML bestanden zijn nu verwerkt tot een set van FSS bestanden per BAG ObjectType. Hieruit kunnen momentopnames van de BAG gemaakt worden.

8. Open het bestand MakeSnapshot.dms met een text editor (bijvoorbeeld Crimson Editor).

9. Pas in dit bestand de code aan: `parameter<string> FSSDir := '%SourceDataDir%\BAG\20190101\fss'`
, door de datum te vervangen naar de datum van de subfolder waarin de nieuwe FSS bestanden zijn verwerkt (zie stap 1 & 3).

10. Op regel 27 wordt vervolgens aangegeven van welk moment een snapshot gemaakt dient te worden. Door het aanpassen van de parameter `SnapShotDate    := 20190101[eenheden/datum];` kan je aangeven welk moment moet worden gekozen. De parameter "SnapshotBaseDir" bepaalt waar het resultaat zal worden opgeslagen. Bewaar het bestand na het aanpassen van de instellingen.

11. Voor een volledige Vesta MAIS snapshot, die rekening met gestapelde woningbouw, is ook het PHN (Pand Hoogte Nederland) bestand nodig. Dit bestand is te downloaden via de volgende [link](http://www.objectvision.nl/outgoing/PHN/PHN_20181001_fss.zip). Sinds Vesta MAIS versie 4.0 wordt het PHN bestand standaard meegeleverd in de SourceData. In dat geval hoeft het PHN bestand niet nogmaals gedownload te worden. 

12. Binnen de BAG-toolkit vindt u in de map `cfg\MakeSnapshot\MakeSnapshot/`(als de BAG toolkit is gedownload) of in de map `%ProjDir%\BagToolkit\MakeSnapshot\MakeSnapshot` (indien je Vesta MAIS 4.0 of later gebruikt) het bestand "afleidingen.dms". Binnen "afleidingen.dms" vind je een verwijzing naar de locatie waar het hoogtebestand moet staan. Standaard staat dit ingesteld op `%SourceDataDir%\PHN\PHN_20181001.fss`. Controleer hiermee of het bestand op de juiste locatie staat. Indien je gebruik maakt van Vesta MAIS 4.0 of later staat het PHN bestand standaard al op de juiste plaats.

13. Open het MakeSnapshot.dms bestand in de GeoDMSGUI en dubbelklik op het item : `snapshot__date_/MaakVolledigeSnapshot` voor een volledige snapshot. Dit proces kan even duren. 

14. De momentopname uit de BAG is nu weggeschreven in de folder:
`%SourceDataDir%\BAG\snapshots.ext\_date_.new folder`. Hernoem de `date.new` subfolder naar 'date'.

15. Verplaats de gemaakt 'date' subfolder  naar `%SourceDataDir%\BAG\`. Defineer vervolgens in Bag.dms de nieuw aangemaakte knip door te verwijzen naar de nieuwe 'date': `parameter<string> SnapShotDate := 'date'`. Bag.dms is te vinden via de GUI: `/Invoer/RuimtelijkeData/Bag/`

## Extra Attributen

Er is nu een momentopname gemaakt van de BAG, waarbij tevens 2 extra attributen voor panden zijn aangemaakt:

1. type_woonpand_rel: een attribuut coderingen voor woonpandtypes, te weten:
* 0: geen woonpand
* 1: vrijstaand 
* 2: twee onder 1 kap 
* 3: hoekwoning 
* 4: tussenwoning 
* 5: meergezinspand 

Dit attribuut is volledig afgeleid van de pand geometrie en de vbo - pand relatie uit de BAG. Zie voor een [voorbeeld](http://maps.objectvision.nl/gallery/?layers=BRT,PANDTYPERING_OBJECTVISION_PAND_TYPE,&zoom=12&lat=455152.3&lon=138916.52&language=nl).  

2. nr_bouwlagen: Dit attribuut is bepaald door de panden te relateren aan het Pand Hoogte Bestand Nederland (PHN). De veronderstelde verdiepingshoogte hierbij is 2.8 meter (dit is inclusief de vloerdikte).

## Knippen van de BAG, Stappenplan
_**Disclaimer: Dit onderdeel wordt binnenkort geüpdate. Sinds Vesta MAIS versie 4.0 hoeft geen BAG knip meer uitgevoerd te worden om regionaal te rekenen. Zie onderdeel [[D.4 Regionaal rekenen]] voor meer informatie.**_

Het is ook mogelijk een momentopname te maken voor een geografische selectie. Op deze manier worden alleen panden meegenomen die binnen de aangegeven gebiedsgrenzen vallen. Dit kan handig zijn als je slechts geïntreseerd bent in een specifiek gebied en niet alle resultaten van heel Nederland nodig hebt. Dit scheelt aanzienlijke tijd in de rekentijd door het model maar ook in de verwerking van de resultaten door de modelleur. Er zijn 2 manieren om een knip uit te voeren (let in het bestand MakeShapshot.dms op welke mehtode commented is om te zien welke actief is). Tussen stap **10** en **11** van het stappenplan dient een van de volgende handeling uitgevoerd te worden:

* **Shape file methode**: In het bestand MakeSnapshot.dms op regel 82 vindt u de volgende of soortgelijke invoer: `StorageName     = %SourceDataDir%\hulpbestanden\buurt\20190430_CBS_buurt_2019.shp`. Op deze regel kan naar een bestand met gebiedsgrenzen worden verwezen, een bestand in shape formaat (.shp). Let op, de bijbehorende .dbf en .shx bestanden (die nodig zijn om een .shp te lezen) dienen in dezelfde folder geplaatst te worden als het .shp bestand. Bij het maken van de snapshot zal dit bestand gebruikt worden om te bepalen welke panden wel en niet worden meegenomen in de doorrekening van Vesta Mais. Zorg ervoor dat deze methode geactiveerd is door de comments weg te halen (tussen regel 82 en 89) en deze te plaatsen bij de _'coördinaten methode'_ (tussen regel 60 en 80). Open vervolgens het MakeSnapshot.dms bestand in de GeoDMSGUI en dubbelklik op het item : snapshot__date_geo_selectie om de knip uit te voeren.

* **Coördinaten methode**: In het bestand MakeSnapshot.dms op regel 63 kan een selectie gedefineerd worden met Rijksdriehoekcoördinaten. Deze coördinaten dienen ingevuld te worden in regel 68 t/m 71. De coördinaten van de gemeentegrenzen is te vinden in onderdeel [[Opzoek tabel extent gemeenten 2017]]. Zorg ervoor dat deze methode geactiveerd is door de comments weg te halen (tussen regel 60 en 80) en deze te plaatsen bij de _'Shape file methode'_ (tussen regel 82 en 89). Open vervolgens het MakeSnapshot.dms bestand in de GeoDMSGUI en dubbelklik op het item : snapshot__date_geo_selectie om de knip uit te voeren.
