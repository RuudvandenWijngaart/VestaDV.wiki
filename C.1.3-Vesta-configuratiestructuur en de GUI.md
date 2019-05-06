# Voormalig Werken met de GUI
Met de informatie over de [[Vesta PD en LD folderstructuur | C.1.1 Vesta PD en LD folderstructuur]] en de [[Vesta SourceData structuur | C.1.2 Vesta SourceData structuur]] in het achterhoofd is het tijd om Vesta te starten. De GeoDMS Graphical User Interface (GUI) kan worden gebruikt om naar de berekeningen van Vesta te kijken, door voor gewenste zichtjaren (2020, 2030, 2040 en 2050) tabellen en kaarten op te vragen. Naast de GUI kan ook gebruik gemaakt worden van een GeoDMS batch tool (zie [[D.1 Rekenen met de batch procedure]]). De GUI is geschikt voor interactief werken ten behoeve van modelinzicht en modelontwikkeling, de batch tool om (veel) eindresultaten te genereren. 

Voor meer informatie over het gebruik van de GeoDmsGui, zie de laatste versie van de gebruikersdocumentatie voor de Gui van de Ruimtescanner, een ander model dat ook in de GeoDms omgeving is geimplementeerd: [[http://www.objectvision.nl/geodms/users-guide/geodms-gui]].

## Onderdelen van de GeoDMS GUI
De GeoDMS GUI bestaat uit 4 hoofdonderdelen:
-	Treeview. De Treeview bevindt zich aan de linkerzijde van de GeoDMS GUI. Hierin wordt een overzicht gegeven van de alle items, opgedeeld in folders (containers). De iconen hebben verschillende betekenissen, zie onder. In de voorbeeldafbeelding hieronder zijn verschillende items weergegeven, waarbij een ‘+’ aangeeft dat een item subtitems heeft, welke zichtbaar worden wanneer op de ‘+’ gedrukt wordt.

[[images/TreeView.jpg]]

**Uitleg opbouw containersructuur binnen de GUI**

Op het eerste gezicht lijkt de logica van de Treeview in de GUI mogelijk moeilijk te volgen doordat de volgorde van de containers vrij willekeurig lijkt te zijn. Dit is natuurlijk niet waar, de volgorde van containers in de Treeview is namelijk gebaseerd op de volgorde van de berekeningen. Zo worden bijvoorbeeld eerst de benodigde eenheden voor de berekeningen ingelezen vanuit de container 'Units', direct onder 'Referentie'. Vervolgens worden er respectievelijk ruimtelijke definities vanuit 'Geography' en classificaties ingelezen vanuit 'Classifications'. 

Na deze definitiecontainers wordt alle benodigde invoerdata voor de modelberekeningen ingelezen vanuit de container 'Invoer' - zie voor meer informatie de pagina [[C.2 Invoer]]. Onder de container 'Invoer' vallen tevens de scenario-instellingen die men definieert voor het uitvoeren van een run. Hiervoor kijkt men met name naar de container [['DefaultInstellingen'|C.2.4 DefaultInstellingen]] en in tweede instantie de container [['SpecifiekeInstellingen'|C.2

De volgende stap is het inlezen van de rekenschema's voor de berekeningen die het model uitvoert. Deze stap vindt plaats in de container [[C.3 Model | 'model']]. Deze rekenschema's worden gebruikt ten behoeve van het doorrekenen van de [[C.4 TussenResultaten | 'TussenResultaten']] en [[C.5 Resultaten | 'Resultaten']].

Binnen de container 'TussenResultaten' bevinden zich verschillende 'zichtjaren'. Binnen deze zichtjaren is er wederom een grote diversiteit  aan containers, waarbij de containers wederom worden getoond op basis van de volgorde van de berekeningen in het model. Op basis van de containers is het dus mogelijk de verschillende stappen in de modelberekeningen te doorlopen, waarbij de structuur van het model duidelijker wordt. Op het eerste gezicht dus een beetje een chaotische indeling, maar wanneer de gebruiker met het model gaat werken wordt deze snel logischer.

-	Kaart/Tabel view. Deze worden getoond in het vlak in het midden van de GeoDMS GUI. Brondata of resultaten worden hierin weergegeven wanneer op een item wordt dubbel geklikt in de treeview. Het kan gaan om tabellen of kaarten, in de afbeelding hieronder is een klimaatcorrectiekaart weergegeven voor Nederland. Bij een tabel of kaart wordt ook altijd een toolbar getoond met daarin voor de view relevante tools. 


[[images/Kaart_Tabel_View.jpg]]

-	Detail pages. De detail pages bevinden zicht aan de rechterzijde van de GeoDMS GUI. De detail pages geven informatie over het geselecteerde item in de TreeView. Als het geselecteerde item naar data verwijst (gelezen uit een bronbestand of berekend), geeft de detail page Statistics algemene statistiek. Ook is het mogelijk om op te vragen hoe berekeningen zijn opgebouwd. Selecteer hiervoor een feature in een kaart of een regel in een tabel en vraag de detail page Value info op. De berekening, inclusief tussenresultaten voor dat feature of die regel worden dan getoond.

[[images/Detail_pages.jpg]]

-	Log. Deze wordt getoond aan de onderzijde van de GeoDMS GUI. Hier wordt weergegeven welke berekeningen gedaan zijn en met welke berekeningen de GUI op dit moment bezig is. Omdat Vesta met veel en grote databestanden rekent, kunnen berekeningen soms enige tijd kunnen duren (5 minuten is geen uitzondering). 

[[images/Log.jpg]]

Alles bij elkaar geeft dit dan het volgende beeld

[[images/overzicht_geodms_GUI.jpg]]
 
## Iconen in GeoDMS Treeview
Met de GeoDMS GUI kunnen alle bron- of berekende data worden opgevraagd, waarbij afhankelijk van het type data en de configuratie deze in tabelvorm of ook ruimtelijk kunnen worden weergegeven. De verschillende iconen in de Treeview geven dit aan.

[[images/Treeview_geodms.jpg]]

In het voorbeeld zien we de volgende iconen:
* [[images/Globe_icon.jpg]] De data kan worden weergegeven in een kaart. De data heeft een geografisch component, maar kan ook in tabelvorm worden weergegeven.
 
* [[images/table_icon.jpg]] De data kan alleen in tabelvorm worden weergegeven.
* [[images/map_icon.jpg]] Een container met daaronder alleen containers, er kan geen data worden opgevraagd.
* [[images/table_grid_icon.jpg]] Een container met daaronder ook data items, alle data items die hetzelfde domein hebben als het eerste item in de container kunnen in een tabel worden opgevraagd. 
* [[images/wiskundig_verzamelteken_icon.jpg]] De berekening van een eenheid aan, er kan geen data worden opgevraagd.

Vanuit de GUI kan direct geschakeld worden naar de code, mits de DMS Editor goed geconfigureerd is, zie [[F.2 Check werking Vesta na Installatie]] bij External programs. 
Selecteer een item in de TreeView en activeer de rechtermuisknop optie: ‘Edit Config Source’.

[[images/edit_config_source.jpg]]
 
De (Crimson Editor) editor waarmee de code kan worden bekeken en eventueel aangepast wordt nu geopend, met het relevante configuratiebestand en de locatie van het geselecteerde item in de treeview geselecteerd in de Editor.  

[[images/crimson_editor.jpg]]

## Voormalig Rekenen met de GUI procedure
Zoals besproken in [[B.6 Uitvoer]] en [[C) Rekenen met het model]] is het binnen de GeoDMS GUI mogelijk om de resultaten te zien van elke rekenstap binnen Vesta. De GeoDMS GUI is dus een manier om inzicht te krijgen in het rekenmodel, waarbij de resultaten van alle tussenstappen om te komen tot het eindresultaat (zoals berekend in de batch procedure) in te zien zijn. Hierbij is het mogelijk om de berekeningen te bekijken op individueel niveau waar deze op dit niveau berekend worden, daarnaast is het mogelijk om kaarten te laten zien van data met een ruimtelijk component.

De GeoDMS software is voor veel gebruikers een nieuw programma en om snel aan de slag te kunnen met de GeoDMS software worden de belangrijkste componenten van dit programma toegelicht in [[onderdeel C.2.1|C.2.1 Werken met de GUI]]. 
Daarnaast wordt hier beschreven wat de relatie is tussen de GeoDMS software en de Crimson Editor, waarbij de Crimson Editor wordt gebruikt om in de code van Vesta aan te passen of in te zien. Vanwege de grote hoeveelheid data is de GUI soms wat onoverzichtelijk, maar binnen de GUI staan de mappen altijd in de volgorde waarin deze meegenomen worden in de berekening. Dus een map die verder naar beneden staat wordt ook later ingelezen/berekend binnen Vesta. Verder zijn enkele Tree Items wel handig om te weten en daarom zijn deze toegelicht in [[onderdeel C.2.2|C.2.2 Voorbeelden van relevante GUI tree items]] en [[onderdeel B.2|B.2 Invoer]]


