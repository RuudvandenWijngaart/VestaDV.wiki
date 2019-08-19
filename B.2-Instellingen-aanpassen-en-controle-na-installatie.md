Na installatie van Vesta MAIS dienen de juiste instellingen gekozen te worden. Uiteraard moet ook gecheckt worden of Vesta MAIS daadwerkelijk gebruikt kan worden na de installatie. Open hiervoor de shortcut GeoDms Gui 7182 x64 onder het startmenu (of onder de groep GeoDMS) of browse naar het bestand "GeoDmsGui.exe" (in sommige browsers: GeoDmsGui.Application) onder de map waar de geodms-sofware is geïnstalleerd (Bij default gekozen bestandslocatie installatie `C:/Program Files/ObjectVision/GeoDms7182`).

## Instellingen aanpassen
* De onderstaande screendumps laten de stappen zien die doorlopen dienen te worden om de instellingen aan te passen. Na openen van het bestand "GeoDmsGui.exe" verschijnt de volgende vrijwel lege GUI-interface van Vesta MAIS met de volgende indeling: Treeview (links), Map/Table View (midden), Detail Pages (rechts) en de Log (onder). Voor verdere uitleg zie [[C.0.3 Vesta configuratiestructuur en de GUI]].

[[images/startscherm_na_installatie_vesta_stap1.jpg]]  

* Vervogens dient er model file geopent te worden waarin de model configuratie waarden zijn opgeslagen. Kies voor de menu-optie "File" en vervolgens in het uitklapmenu voor "Open Configuration File".
    
[[images/startscherm_na_installatie_vesta_stap2.jpg]]    

* Browse in het opgepopte window naar het bestand "Referentie.dms", dit is te vinden onder `C:\Vesta\PD\VestaDV-master\Runs` (indien gekozen is voor de geadviseerde padnamen bij installatie). Door deze file te selecteren open we het model met "refentiewaarden".
  
[[images/startscherm_na_installatie_vesta_stap3.jpg]]    

* Er verschijnt nu een zogenaamde containerstuctuur in de linkerzijde van de GUI.  
  
[[images/startscherm_na_installatie_vesta_stap4.jpg]]    

* Kies vervolgens voor de menu-optie "Tools" en vervolgens in het uitklapmenu voor "Options".


[[images/startscherm_na_installatie_vesta_stap5.jpg]]    

Check in het oppopmenu onder het tabblad "General Settings" dat de volgende paden/instellingen goed staan:
* Er dient een een vink te staan voor de opties: Administrator mode, Parallel Processing 1 (tile based), Show State Colors in TreeView, Suspend View Updates to favour GUI en PP2 (multiple calculation steps simultaneously).  
* De LocalDataDir dient te staan op: `C:\Vesta\LD` (of het pad naar LD indien is afgeweken van de geadviseerde paden). 
* De SourceDataDir dient te staan op: `C:\Vesta\SourceData`. (of het pad naar SourceData indien is afgeweken van de geadviseerde paden). 
* Kopje External programs, DMS Editor: Het pad naar de executable van in dit geval de Crimson Editor. Dit zou bijvoorbeeld kunnen zijn: `C:\Program Files (x86)\Crimson Editor\cedt.exe /L:%L "%F"`
    
[[images/Vesta_nieuwe_versie_options_menu.jpg]]

* Vervolgens dient er op de OK-knop te worden gedrukt, dan popt waarschijnlijk de melding op "new LocalDataDir only becomes active after restarting the GeoDMS". Sluit de GUI af met het zwarte kruisje in de rechterbovenhoek. De executable dient vervolgens opnieuw te worden opgestart (zie wederom de eerste stap).  
 
 
[[images/startscherm_na_installatie_vesta_stap7.jpg]]    

*Nota bene: Controleer ook of de verwijzing naar de SourceData op het tabblad **'ConfigSettings'** in het dialoogvenster **'Tools/Options'** overeenkomt met de mapstructuur op uw schijf. De term `%sourceDataDir%/Vesta` wijst aan dat achter het gedefineerde SourceData pad op het tabblad **'General settings'** er ook nog een map genaamd **'Vesta'** te vinden is vóórdat de verscheidene submappen van de SourceData aan bod komen. Zie hiervoor ook onderstaande figuur:*

[[images/mapsstructuur_vesta.jpg]]

## Testen of alles werkt
* Browse in de containterstructuur naar (bijvoorbeeld): `VestaRun/Vesta/BronData/WarmteBronnen/RestWarmte/bron/P` (dubbelklik of CTRL+M).

Als het goed is verschijnt de kaart zoals in de onderstaande screendump. Indien dit niet het geval is, het betreffende containeritem is dan rood, is dat een teken dat er iets niet goed is gegaan. Een veel voorkomend probleem is bijvoorbeeld dat het pad naar de SourceData niet goed staat. Er verschijnen dan meldingen bij het openen van containteritems zoals "Error reading geographic reference info from" of "Cannot read data from .... because DBF Error: Cannot open .... for read (2: No such file or directory)". Voor andere issues zie [[B.3 Problemen]].
  
[[images/startscherm_na_installatie_vesta_stap8.jpg]]    

Als de containeritems goed kunnen worden geopend (er verschijnt een kaart of tabel) kan er daadwerkelijk met Vesta MAIS gewerkt  worden.



  
