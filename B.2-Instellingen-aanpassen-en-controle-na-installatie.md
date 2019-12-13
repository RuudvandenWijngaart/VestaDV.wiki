Na installatie van Vesta MAIS dienen de juiste instellingen gekozen te worden. Uiteraard moet ook gecheckt worden of Vesta MAIS daadwerkelijk gebruikt kan worden na de installatie. Daarom gaan we het Vesta MAIS-model laden in de GeoDMS GUI. Open hiervoor de shortcut GeoDms Gui 7202 x64 onder het startmenu of browse naar het bestand "GeoDmsGui.exe".

## Instellingen aanpassen
De onderstaande afbeeldingen laten de stappen zien die doorlopen dienen te worden om de instellingen aan te passen. Na openen van het bestand 'GeoDmsGui.exe' (versie 7.202) verschijnt de vrijwel lege GUI-interface van Vesta MAIS met de volgende indeling: Treeview (links), Map/Table View (midden), Detail Pages (rechts) en de Log (onder). Voor verdere uitleg van de indeling van de GUI zie [[C.0.3 Configuratiestructuur en de GUI]].

* Vervogens dient een model file geopent te worden waarin de model configuratie waarden zijn opgeslagen. Kies voor de menu-optie 'File' en vervolgens in het uitklapmenu voor 'Open Configuration File'.
    
[[images/setup_config_geodms7202.jpg]]    

* Browse in het opgepopte window naar het bestand "Referentie.dms", dit is te vinden onder `C:\Vesta\PD\VestaDV-[versienummer]\Runs` (indien gekozen is voor de geadviseerde padnamen bij installatie). Door deze file te selecteren open we het model met 'refentiewaarden'.
  
  
* Er verschijnt nu een zogenaamde containerstuctuur in de linkerzijde van de GUI. Kies vervolgens voor de menu-optie 'Tools' en vervolgens in het uitklapmenu voor 'Options'.
   
Check in het menu onder het tabblad 'General Settings' dat de volgende paden/instellingen goed staan:
* Er dient een een vink te staan voor de opties: Show Hidden Items, TraceLogFile, Parallel Processing 1 (tile based), Show State Colors in TreeView, Suspend View Updates to favour GUI en PP2 (multiple calculation steps simultaneously).  
* De LocalDataDir dient te staan op: `C:\Vesta\LD` (of het pad naar LD indien is afgeweken van de geadviseerde paden). 
* De SourceDataDir dient te staan op: `C:\Vesta\SourceData[versienummer]`. (of het pad naar SourceData indien is afgeweken van de geadviseerde paden). 
* Kopje External programs, DMS Editor: Het pad naar de Crimson Editor. Dit pad wordt als volgt: `C:\Program Files (x86)\Crimson Editor\cedt.exe /L:%L "%F"`
    
[[images/settings_options_geodms7202.jpg]]

* Vervolgens dient er op de OK-knop te worden gedrukt, dan popt waarschijnlijk de melding op "new LocalDataDir only becomes active after restarting the GeoDMS". Sluit de GUI af met het zwarte kruisje in de rechterbovenhoek. De executable dient vervolgens opnieuw te worden opgestart (zie wederom de eerste stap).      

## Testen of alles werkt
Voer de volgende stap uit om het model te testen:

* `/Invoer/RuimtelijkeData/WarmteBronnen/RestWarmte/BronSelecties/StartJaar/Bronnen/TypeInfoList_rel` (dubbelklik of CTRL+M).

Als het goed is verschijnt de kaart zoals in de onderstaande afbeelding. Indien dit niet het geval is, het betreffende containeritem is dan rood, is dat een teken dat er iets niet goed is gegaan. Een veel voorkomend probleem is bijvoorbeeld dat het pad naar de SourceData niet goed staat. Er verschijnen dan meldingen bij het openen van containteritems zoals "Error reading geographic reference info from" of "Cannot read data from .... because DBF Error: Cannot open .... for read (2: No such file or directory)". Voor andere issues zie [[B.3 Problemen]]. Als de containeritems goed kunnen worden geopend (er verschijnt een kaart of tabel) kan er daadwerkelijk met Vesta MAIS gewerkt  worden.

[[images/setup_testwarmtebronnen_geodms7202.jpg]]    



  
