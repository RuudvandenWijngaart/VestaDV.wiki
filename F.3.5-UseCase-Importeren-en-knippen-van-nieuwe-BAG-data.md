## BAG Inleiding
De bron voor de vastgoed informatie voor woningen en utiliteit in Vesta is de [BAG](https://www.kadaster.nl/bag).

De [BAG](https://www.kadaster.nl/bag) is een historische database waarin voor meerdere tijdsperioden informatie over panden en verblijfsobjecten is opgenomen. In Vesta wordt gebruik gemaakt van een momentopname (een zogenaamd snapshot) uit de BAG, voor de deskundige versie betreft dit: 1 januari 2019.  

De BAG wordt vrijwel dagelijks geupdate en beschikbaar gesteld. Het is mogelijk om de in Vesta gebruikte BAG te updaten (bijvoorbeeld om vergelijkingen te maken tussen verschillende jaren). Hiervoor kan gebruikt gemaakt worden van dezelfde GeoDMS software als gebruikt in Vesta.
Wel dient hiervoor de door Object Vision beschikbaar gestelde BAG_Toolkit gedownload te worden, zie: 

http://www.objectvision.nl/geodms/projects/bag-toolkit, sectie: Download en download the Vesta versie.

## BAG ToolKit
De Bag Toolkit is bedoeld om de BAG te verwerken tot een bruikbare vorm voor meerdere toepassingen, waaronder Vesta. De Toolkit bestaat uit 3 configuraties, waarvan voor Vesta de eerste twee relevant zijn:
* Xml2FSS: Om de BAG te converteren van xml-formaat naar het interne fss-formaat van de GeoDMS
* MakeSnapshot: Om een momentopname van de BAG te maken en een aantal relevante afleidingen te doen
* Geocode: Om te geocoderen op basis van de adressen van de BAG

## Update de BAG, Stappenplan:
1. Download de BAG van [inspireadressen](http://geodata.nationaalgeoregister.nl/inspireadressen/atom/inspireadressen.xml). Hier vindt u een zip file met meer dan 3.000 xml files.
Maak de bronfolder: %SourceDataDir%/BAG/_date_/NGR aan voor deze XML bestanden, waarbij _date_ wordt vervangen door de datum genoemd in de zip file met als formaat: yyyymmdd.

2. Unzip de BAG_Toolkit bestanden (dubbele unzip).

3. Open het bestand Xml2FSS.dms met een text editor (bijvoorbeeld Crimson Editor).

4. Configueer in dit bestand de datum waar de xml bestanden zijn uitgepakt (_date_) op regel 27: `parameter<string> date = 'date'`, met als formaat: yyyymmdd. Bewaar het bestand.

5. Open het Xml2FSS.dms in de GeoDMSGUI en update het item: MaakFSSBestanden, door te dubbelklikken op het item in de TreeView. Het verwerken van de XML bestanden kan even duren.

6. De resulterende FSS bestanden zijn weggeschreven naar een folder: `%SourceDataDir%/BAG/_date_/FSS.new` folder. Hernoem de FSS.new subfolder naar FSS.


Alle XML bestanden zijn nu verwerkt tot een set van FSS bestanden per BAG ObjectType. Hieruit kunnen momentopnames van de BAG gemaakt worden.

7. Open het bestand MakeSnapshot.dms met een text editor (bijvoorbeeld Crimson Editor).

8. Pas in dit bestand op regel 26 de code aan: `parameter<string> FSSDir := '%SourceDataDir%/BAG/20190101/fss'`
, door de datum te vervangen door de datum subfolder waarin de FSS bestanden zijn verwerkt (zie 3).

9. Op regel 27 wordt vervolgens aangegeven van welk moment een snapshot gemaakt dient te worden. Door het aanpassen van de parameter "SnapShotDate    := 20190101[eenheden/datum];" kunt u aangeven welk moment moet worden gekozen. De parameter "SnapshotBaseDir" op regel 29 bepaalt waar het resultaat zal worden opgeslagen. Bewaar het bestand na het aanpassen van de nodige instellingen.

10. Voor een volledige Vesta snapshot is ook het PHN (Pand Hoogte Nederland) bestand nodig. Dit bestand is te downloaden via http://www.objectvision.nl/outgoing/PHN/PHN_20181001_fss.zip. Binnen de BAG-toolkit vindt u in de map model/MakeSnapshot/MakeSnapshot/ het bestand "afleidingen.dms". Binnen "afleidingen.dms" vidnt u op regel 25 een verwijzing naar de locatie van het hoogtebestand dat is gedownload. Standaard staat dit ingesteld op `%SourceDataDir%/PHN/PHN_20181001.fss`. Controleer hiermee of het bestand op de juiste locatie staat.

11. Open het MakeSnapshot.dms bestand in de GeoDMSGUI en dubbelklik op het item : snapshot__date_/MaakVolledigeSnapshot voor een volledige snapshot. Dit proces kan even duren. 

12. De momentopname uit de BAG is nu weggeschreven in de folder:
%SourceDataDir%/BAG/snapshots.ext/_date_.new folder. 
Hernoem de `date.new` subfolder naar date.

## Extra Attributen

Er is nu een momentopname gemaakt van de BAG, waarbij tevens 2 extra attributen voor panden zijn aangemaakt:

o type_woonpand_rel: een attribuut coderingen voor woonpandtypes, te weten:
* 0: geen wooonpand
* 1: vrijstaand 
* 2: twee onder 1 kap 
* 3: hoekwoning 
* 4: tussenwoning 
* 5: meergezinspand 

Dit attribuut is volledig afgeleid van de pand geometrie en de vbo - pand relatie uit de BAG. Zie voor een [voorbeeld] (http://maps.objectvision.nl/gallery/?layers=BRT,PANDTYPERING_OBJECTVISION_PAND_TYPE,&zoom=12&lat=455152.3&lon=138916.52&language=nl)  

o nr_bouwlagen: Dit attribuut is bepaald door de panden te relateren aan het Pbject Hoogte Bestand Nederland (PHN). De veronderstelde verdiepingshoogte hierbij is 2.8 meter (dit is inclusief de vloerdikte).

## Knippen van de BAG

Het is ook mogelijk een momentopname te maken voor een geografische selectie. Op deze manier worden alleen panden meegenomen die binnen de aangegeven gebiedsgrenzen vallen. Dit kan handig zijn als je slechts geïntreseerd bent in een specifiek gebied en niet alle resultaten van heel Nederland nodig hebt. Dit scheelt aanzienlijke tijd in de rekentijd door het model maar ook in de verwerking van de resultaten door de modelleur. Tussen stap **9** en **10** van het stappenplan dient de volgende handeling worden gedaan:

* Op regel 82 in hetzelfde bestand MakeSnapshot.dms vindt u de volgende of soortgelijke invoer: `StorageName     = "%SourceDataDir%/hulpbestanden/buurt/20190430_CBS_buurt_2019.shp"`. Op deze regel kan naar een bestand met gebiedsgrenzen worden verwezen (in shape formaat). Bij het maken van de snapshot zal dit bestand worden aangehouden om te bepalen welke panden wel en niet worden meegenomen.