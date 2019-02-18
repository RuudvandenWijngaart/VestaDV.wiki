# Voormalig Runfile

Dit is het aansturende bestand van een doorrekening, waarbij het bestand is opgedeeld in drie onderdelen:
-	Inputfiles: Hierbij gaat het om het aanroepen van bepaalde omgevingsvariabelen, zoals de energieprijzen of de ruimtelijke ontwikkeling
-	De [[Gebruikerschil Parameters|E.1 Gebruikerschil Parameters]]: Dit zijn de enige parameters die niet in de Vesta-config staan. 
-	De aan te roepen bestanden voor de verschillende zichtjaren

Om de Runfile verder te beschrijven wordt uitgegaan van de Runfile ‘Run4Combi_2016_Referentie’, de referentierun binnen Vesta. In het runbestand worden eerst enkele bestand aangeroepen, waarbij van regel 44 t/m 46 de Vesta-config wordt aangeroepen (stam.dms). Hierna worden de verschillende UserInput-files aangeroepen die worden gebruikt om de beleidsinstellingen voor de zichtjaren te beschrijven. Voor de referentierun zijn dit de bestanden [[UserInput1|B.3.2 UserInput1]] en  [[UserInput4|B.3.3 UserInput4]]. 

Het volgende bestand dat wordt aangeroepen is het [[Energieprijzenbestand|B.2.1 Energieprijzen]], waarbij alleen de basisnaam wordt opgegeven. Er is niet één energieprijzenbestand, maar dit is een verzameling van vier csv-bestanden (Gas, Elek, OverigeKosten en TypeInfo). Deze hebben allemaal dezelfde basisnaam, met alleen een andere uitgang (bijvoorbeeld _Gas). Binnen de Runfile hoeft alleen deze basisnaam opgegeven te worden. Het tweede bestand dat wordt ingelezen is de folder waarin de ruimtelijke ontwikkeling voor de desbetreffende run is opgenomen. 

Na het inlezen van deze bestanden is het mogelijk om enkele parameters in te stellen, deze worden de [[Gebruikerschil Parameters|E.1 Gebruikerschil Parameters]] genoemd. Deze parameters kunnen makkelijker gevarieerd worden per doorrekening, waarbij de reden hiervoor verder wordt toegelicht  in [[B.4 Run samenstelling]]. 

De laatste instellingen in de Runfile betreft de te gebruiken bestanden voor de instellingen in de verschillende zichtjaren. Voor de referentierun worden de volgende instellingen gehanteerd:
 
[[images/UserInput1_Instelling voor aangeroepen bestanden per zichtjaar.jpg]] 

Dit houdt in dat de instellingen voor de beleidsinstellingen voor 2010 worden ingelezen uit [[UserInput1|B.3.2 UserInput1]] en voor 2020 uit [[UserInput4|B.3.3 UserInput4]]. De instellingen staan dus niet in de Runfile zelf, maar de Runfile roept de juiste bestanden aan voor de desbetreffende doorrekening. Hierbij wordt in bovenstaand voorbeeld de instellingen voor 2030 overgenomen uit 2020, voor 2040 de instellingen uit 2030 en voor 2050 de instellingen voor 2040. Deze zijn dus allemaal hetzelfde in het geval van deze doorrekening. Natuurlijk is het mogelijk om hiervoor nieuwe ‘UserInput’ bestanden aan te maken met andere instellingen. Als laatste wordt nu redelijk vastgehouden aan de term ‘UserInput’, maar de gebruiker kan deze bestanden natuurlijk ook een andere naam geven dan ‘UserInput’. 

# Voormalig Gebiedsopties
Binnen Vesta zijn er diverse mogelijkheden om buurten te voorzien op basis van warmte afkomstig vanuit één centrale bron. Deze centrale bron voor warmtevoorziening kunnen verschillende technologieën zijn, zoals geothermie, WKO (Warmte-Koude Opslag), restwarmte of een wijk-WKK (Warmte-Kracht Koppeling). Binnen Vesta vallen dergelijke opties onder de term gebiedsopties. De businesscase van deze gebiedsopties wordt berekend per buurt, waarbij de gebiedsoptie wordt toegepast als de businesscase positief is. Hoe de gebiedsopties verder worden meegenomen binnen Vesta wordt verder beschreven in [[B.3.2 UserInput1]]. 

**Opzet bestand(en)**

Voor geothermie, WKO en restwarmte zijn er ruimtelijke bestanden die invloed hebben op de mogelijkheden van deze technologieën in de verschillende gebieden. Voor geothermie en WKO wordt gebruik gemaakt van contouren, waarbij deze contouren aangeven in welke gebied van Nederland deze technologie toegepast kan worden. De toepassing van restwarmte is afhankelijk van de bron die deze warmte kan leveren, deze bronnen worden binnen Vesta aangeduid als puntbronnen. Hierbij zijn er verschillende vormen van puntbronnen, voorbeelden hiervan zijn  elektriciteitscentrales, industrieën, WKK-installaties of biomassacentrales. Binnen Vesta worden deze verschillende puntbronnen ruimtelijk ingedeeld, waarbij bekend is welke type puntbron zich op een bepaalde locatie bevindt.
De ruimtelijke bestanden voor deze verschillende gebiedsopties zijn te vinden op de volgende directory: SourceData/Vesta/aanbod

[[images/Gebiedsopties_opzet bestanden.jpg]]

In elke van deze mappen bevinden zich een aantal bestanden. Hierbij zijn de belangrijkste voor Vesta de .shp-bestanden en de .dbf-bestanden. Deze geven namelijk de ruimtelijke informatie die wordt ingelezen binnen Vesta. 

[[images/Gebiedsopties_opzet bestanden2.jpg]]

**Onderbouwing Vesta data**

In het rapport referentie (RVO)/Nationale Energie Atlas (2017) wordt een kansenkaart voor geothermie in Nederland gepresenteerd. Hierbij wordt aangegeven wat de kans is om bij een boring een nuttige bron te vinden voor de toepassing van geothermie. Nederland is hierbij opgedeeld in verschillende zones van verschillende vind-kansen. Binnen Vesta wordt nu gerekend met zone 1 en 2, dit houdt in dat alleen de gebieden met een kans groter dan 30% worden meegenomen binnen Vesta. Hierbij wordt er vanuit gegaan dat alleen gebieden met een ‘vind-kans’ groter dan 30% en een aquifer meer dan 10 meter dik, volgens deze kaart, in aanmerking komen voor de toepassing van geothermie.

[[images/Gebiedsopties_GeothermieContourGeoDMS.jpg]]

Voor WKO geldt hetzelfde principe als voor geothermie, hierbij wordt ook gerekend met een contour. Deze data is afkomstig vanuit dezelfde databron van RVO, waarbij er een selectie wordt gemaakt binnen de kaart o.b.v. de te leveren warmte. Hierbij is gekozen voor de mogelijkheid voor warmtelevering tussen 900 en 4560 GJ/ha vanuit het WKO systeem.

[[images/Gebiedsopties_WKOContourGeoDMS.jpg]]

Zoals hierboven beschreven zijn er verschillende soorten puntbronnen die geschikt zijn voor de levering van restwarmte. Deze puntbronnen worden binnen Vesta verzameld in een Excel fileGIS-bestand (shp-bestand) die de volgende zaken beschrijft (* is verplicht veld):
-	Naam*: Naam van de puntbron: zoals deze in de literatuur bekend staat of in enkele gevallen een zo logisch mogelijke eigen gekozen naam (met volgnummer)
-	Type*: Type warmtebron: : hierbij is er de keuze uit (in haakjes de aantallen in het puntbronnen_20180517.shp-bestand): STEG (33), Gasmotor (24), AVI (13), Industrie (12), Gasturbine (8), Raffinaderij (6), BMC (3), Conventioneel (2), Bio-WKK (1), Warmteproductie (1)
-	Ingebruik*: Jaartal van ingebruikname. Indien dit jaartal in de toekomst ligt is het eerst volgende zichtjaar de puntbron actief (voorbeeld 2026 tot 2030 ).
-	Uitgebruik: Jaartal van het uit productie nemen van de puntbron. Is zowel een niet verplicht veld als nog niet functioneel werkend in het Vesta-model.Vermogen*: Het beschikbare thermische vermogen (MWth)
-	Eigenaar: Eigenaar van de puntbron.
-	Brandstof: Welke energiedrager wordt als input gebruikt. GAS (58), Onbekend (30), BIOMASS (4), Derived GAS (1).Brandstof: 
-	Provincie: naam van de provincie waar puntbron in ligt. 
-	X_RD/Y_RD: Coördinaten van de locatie van de puntbron in Rijksdriehoekstelsel coördinaten
-	LONGWGS84,LATWGS84: Coördinaten van de locatie van de puntbron in WGS84  (Long/Lat)
-	GEMNM: Naam van de gemeente waar de puntbron in ligt.
-	CO2_YYYY*: De CO2-uitstoot in kg CO2/GJ geleverde warmte in jaar YYYY
-	Nox_YYYY*: De NOx-uitstoot in kg NOx/GJ geleverde warmte in jaar YYYY
-	SO2_YYYY*: De SO2-uitstoot in kg SO2/GJ geleverde warmte in jaar YYYY
-	VOS_YYYY*: De VOS-uitstoot in kg VOS/GJ geleverde warmte in jaar YYYY
-	TS_YYYY*: De TS-uitstoot in kg TS/GJ geleverde warmte in jaar YYYY

Deze gegevens zijn nu gebaseerd op een combinatie van PBL data en ECN data (Developments of Heat Distribution Networks in the Netherlands, 2015), waarbij enkele recent geopende puntbronnen zijn toegevoegd. Ook zijn enkele kolencentrales inactief gemaakt die momenteel nog wel in productie zijn maar op relatief korte termijn sluiten. Bovenstaande GIS-data kan in een kaart kan worden getoond met de verdeling van puntbronnen in Nederland (zie hieronder). Op deze kaart staan alle verschillende bronnen, waarbij de grootte van het icoontje ook aangeeft hoe groot het beschikbare MWth is. 


[[images/Gebiedsopties_PuntbronlocatieGeoDMS.jpg]]

**Bronnen**

Nationale Energie Atlas, 2017
http://www.nationaleenergieatlas.nl/kaarten;jsessionid=BF628E85C65B7FB172484563230D4360
Pagina bezocht op: 03-02-2017

