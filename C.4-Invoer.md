Vesta maakt gebruik van verschillende input bestanden, waarbij het gaat om zowel [[ruimtelijke data|C.4.1 RuimtelijkeData]], zoals bijvoorbeeld de [[BAG|B.2.3 BAG]] en de ruimtelijke ontwikkeling van de gebouwde omgeving, als niet-ruimtelijke data, zoals [[(energie) kengetallen|C.4.2 Kengetallen]] en [[energieprijzen|C.4.3 Energieprijzen]]. 

De genoemde data invoerbestanden kunnen op twee verschillende plekken terugkomen binnen de Vesta directory structuur. Zoals beschreven in [[Vesta directories|B.1 Vesta directories]] zijn een aantal kengetallenbestanden terug te vinden in de Project directory (`Vesta\PD\VestaDV-master\data`) en het grootste gedeelte van de data invoerbestanden, waaronder de ruimtelijke bestanden, in de SourceData directory (`\Vesta\SourceData33`).

De verschillende invoerbestanden worden op eenzelfde manier beschreven, waarbij de volgende opzet is gehanteerd:
-	Opzet bestand(en): Hier wordt een algemene beschrijving gegeven van hoe de gebruiker het bestand moet lezen. Dus wat wordt bijvoorbeeld bedoeld met de verschillende sheets en wat wordt er beschreven in elke sheet. 
-	Onderbouwing Vesta data: Naast de opzet is het natuurlijk ook belangrijk om te weten welke databronnen worden gebruikt binnen Vesta en hoe is gekomen tot bepaalde data. 
-	GeoDMS containers: Hier wordt gepresenteerd waar de desbetreffende de data kan worden gevonden binnen de GeoDMS GUI. Waarbij verder op de GUI wordt ingegaan in [[Onderdeel C|C) Rekenen met het model]]. 
-	Hoe aan te passen? (is nog in ontwikkeling)
-	Bronnen: Referenties voor de gebruikte bronnen binnen de onderbouwing van Vesta data

# Voormalig Voorbeelden van relevante GUI tree items
Vesta is een complex model, met veel rekenstappen per run. De containers brengen structuur in het model, waardoor het overzichtelijk blijft waar wat te vinden is. De structuur kent de volgende opbouw:
- Vesta: de container waarin onder andere de brondata wordt ingelezen
- Userinput1’, ‘Userinput4’, ‘Parameters’ en ‘UserInput2010’: de containers waarin  de run-instellingen worden ingelezen.
- RunContext: de container van waaruit de resultaten van de run, per periode, kunnen worden opgevraagd.

Een belangrijke input voor een Vesta run is het energieprijzenbestand, zie afbeelding hieronder. In dit bestand wordt onderscheid gemaakt naar jaren en verschillende componenten van een elektriciteitsprijs voor verschillende actoren. De data wordt ingelezen uit vier verschillende csv-bestanden in de map …PD/data, zoals beschreven in [[B.1 Vesta Directories]]. In de uitgangssituatie zijn dit de volgende bestanden:
* 20160528_Vesta_energieprijzen_WLO_hoog_Elek (zichtbaar in de afbeelding hieronder)
* 20160528_Vesta_energieprijzen_WLO_hoog_Gas
* 20160528_Vesta_energieprijzen_WLO_hoog_OverigeKosten
* 20160528_Vesta_energieprijzen_WLO_hoog_TypeInfo

[[images/table_GUI.jpg]]
 
De energievraag per woning wordt bepaald aan de hand van kengetallen voor verschillende woningtypes binnen verschillende bouwjaren. De kengetallen data wordt hieronder weergegeven. De energievraag bestaat uit verschillende componenten zoals ruimteverwarming, warmwater en elektriciteitsvraag. De kengetallen worden in het model toegekend aan de woningen van dat woningtype en bouwjaar uit de BAG. De kengetallen data staat op dezelfde plek als de energieprijzen in de Vesta folder. In de uitgangssituatie zijn dit de volgende bestanden:
* 20160707_Woningen_BAG
* 20160525_Woningen_Nieuwbouw_BAG
* 20160706_UtilTuin_BAG
* 20160525_UtilTuin_Nieuwbouw_BAG


[[images/table2_GUI.jpg]]
 
De twee voorbeelden hierboven geven aan op welke plekken verschillende brondata te vinden is. In onderstaand voorbeeld wordt een berekening weergegeven, in dit geval de ontwikkeling van geothermie-installaties in 2020 onder het referentiescenario. Het plaatje laat de ruim 12000 CBS-buurten van Nederland zien waar in de berekening Geothermie gealloceerd wordt. Buurt is op dit moment de basis voor de ruimtelijke opdeling van Vesta ten aanzien van de gebiedsopties (behalve WKO). Dit kan aangepast worden zodat op een ander ruimtelijk schaalniveau gerekend wordt (bijvoorbeeld Postcode4-niveau ruim 4000 gebieden). Het grootste deel van de kaart is wit (een andere gebiedsoptie is hier actief of er wordt teruggevallen op de gas-optie), geothermie wordt dus nog niet heel veel ingezet in dit voorbeeld. In de legenda is te zien dat geothermie in 71 buurten wordt toegepast, dit 0.6% van de buurten in Nederland. 

[[images/buurten_GUI.jpg]]
 
Binnen Vesta wordt onderscheid gemaakt tussen de verschillende actoren in de energieketen. Transacties tussen de verschillende actoren worden geaggregeerd in een ‘grootboek’, naar analogie van een boekhouding. Dit grootboek wordt uitgelegd in [[D.2 Verwerking Resultaten in Excel]]”. Binnen de Vesta configuratie zijn de resultaten van deze berekeningen op te vragen gedaan onder de container: Runcontext, voor het voorbeeld het jaar 2020.
 
[[images/table3_GUI.jpg]]

Het laatste voorbeeld is een tabel met een geaggregeerd overzicht van de energiestromen binnen de gebouwde omgeving. De tabel is te vinden onder de container ‘indicatoren’, waar ook andere interessante outputtabellen staan.
 
[[images/table4_GUI.jpg]]

Andere belangrijke container-items zijn (voorbeelden voor het zichtjaar 2020):

Energielabel in het betreffende zichtjaar:
RunContext/Y2020/VestaRunData/Woning/energielabel/CurrValue    
   
Totale Metervraag:  
RunContext/Y2020/AllocatieResultaat/Woning/MeterVraag/totaal    

Toegekende gebiedsoptie per buurt:
RunContext/Y2020/AllocatieResultaat/Woning/PlanRegioWarmteAllocatie    

Toegekende gebiedsoptie per object (BAG):
RunContext/Y2020/AllocatieResultaat/Woning/WarmteAllocatieComponent
    
De Nationale flowtabellen:  
/RunContext/Y2020/indicatoren/InputOutput/NL/CostsFlow    
/RunContext/Y2020/indicatoren/InputOutput/NL/EnergyFlow    
/RunContext/Y2020/indicatoren/InputOutput/NL/CO2Flow    

 


