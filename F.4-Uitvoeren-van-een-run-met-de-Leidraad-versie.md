_Nota bene: De leidraad-versie van het model kent twee jaargangen, 2019 en 2020. Op dit moment wordt de Vesta MAIS Wiki ge-update. Hierdoor kan het zijn dat op verschillende plekken enkel nog de jaargang van 2019 wordt beschreven. De installatie instructies voor jaargang 2020 vind u reeds [[hier | F.3.2 Installatie en instellingen Leidraad versie 2020]]._

Om de bediening van de Leidraad versie volledig te begrijpen is het van belang om stil te staan bij de structuur. Zoals in onderdeel [[F.2 | F.2 Het gebruik van Vesta MAIS in de Startanalyse]] schematisch beschreven is, bestaat deze versie uit een verzameling van berekeningen die met elkaar vergeleken worden. Per technologie wordt een volledige run doorgerekend om vervolgens vergeleken te worden met de andere technologieën binnen dezelfde strategie _S'X'_, waarna de resulterende strategieën vervolgens met elkaar vergeleken zullen worden om de variant te bepalen met de laagste nationale kosten.

In sectie D van deze Wiki is de bediening van Vesta 4.0 uitgelegd. Voor de bediening van één enkel sub-scenario (dus op specifieke technologie niveau) geldt dezelfde werkwijze. Voor de vergelijking van de scenario’s zijn complete sets resultaten van al deze sub-scenario’s vereist. Het produceren van deze sets gebeurt via batch-procedures. De benodigde handelingen hiervoor worden hieronder in het stappenplan de benodigde aanvullende handelingen beschreven. 

_Tip: %ProjDir%\Technische_toelichting_VestaLeidraadOktober2019.pdf biedt een overzicht van hoe de verschillende run- en batchfiles aan elkaar gerelateerd zijn!_

## Stappenplan
De volgende stappen dienen doorlopen te worden:

1. Volg de werkwijze zoals beschreven in onderdeel [[D.1 | D.1 Doorrekening van een run]] tot en met onderdeel [[D.2 | D.2 Resultaten genereren met GUI]]. Je hoeft hier nog geen resultaten op te slaan, maar je GeoDMS dient correct geconfigureerd te zijn. Mocht je wijzigingen aangebracht hebben in runfiles of andere .dms bestanden, zorg dan aan de hand van de gegeven werkwijze ervoor dat alle runfiles werken. 

2. Stel de juiste paden in voor de batch-procedures: Open `%ProjDir%\Runs\path\set.bat` met een tekstverwerker (bijvoorbeeld Notepad) en stel in de bovenste regels jouw machine specifieke paden in. Bij `prj_dir` moet verwezen worden naar je `%ProjDir% `(bijvoorbeeld `C:\Vesta-Leidraad\PD\VestaDV-VestaLeidraadOktober2019`), bij `log_dir` moet verwezen worden naar de map waar jij je logbestanden wilt opslaan (bijvoorbeeld `C:\Vesta-Leidraad\LD\Logfiles`) en `exe_dir` moet verwijzen naar de locatie van je GeoDMS versie 7182 (bijvoorbeeld `C:\Program Files\ObjectVision\GeoDms7182`). 

3. Er zijn nu twee verschillende manieren om je resultaten te genereren: 

   a. Je kunt alle berekeningen tegelijk aanzetten. LET OP: dit genereert een grote hoeveelheid data omdat ook datapakketten per gemeente gemaakt zullen worden. Dit doe je door `%ProjDir%\Runs\batch_leidraad_totaal.bat` aan te roepen. Tip: Open eerst deze batch-file en verwijder de regel `call batch_leidraad_datapakket.bat` of comment de regel weg door er `REM call batch_leidraad_pakket` van te maken.

   b. Je kunt ook de batch procedures individueel aanroepen. Hiermee kun je zelf kiezen welke data wel of niet gegenereerd zal worden. Het is aan te raden om in de eerste instantie via deze weg te werken vanwege de controleerbaarheid van deze werkwijze. Stappen 4 t/m 6 zijn van toepassing bij het volgen van deze werkwijze.

4. Exporteer statische modeldata: Roep batch_leidraad_statisch.bat aan om basisdata te genereren waardoor volgende rekenstappen efficiënter verlopen. De batch-bestanden van de Leidraad versie zijn dusdanig ingericht dat een set statische data noodzakelijk is voor verdere berekeningen.

5. Genereer resultaten voor alle sub-strategieën: Roep batch_leidraad_runs.bat aan. Dit rekent alle sub-strategieën door en plaatst de resultaten in je LD map. Per sub-strategie ontstaat er een aparte map met daarin verschillende resultaten exports.

6. Vergelijk alle resultaten en bereken de laagste nationale kosten: Roep batch_leidraad_scenarios.bat aan om alle sub-strategieën met elkaar te vergelijken en de laagste nationale kosten te berekenen. De map “vergelijking” wordt in je LD geplaatst met daarin de relevante uitkomsten.

## Additionele tips
-	Indien de gebruiker een doorrekening van elke run (strategie) heeft uitgevoerd (dus stappenplan is uitgevoerd t/m stap 5; de LD map is gevuld met resultaten), kan de gebruiker ook een handmatige vergelijking van de strategieën uitvoeren. Dit kan gedaan worden door vergelijking.dms te openen in `%ProjDir%/CombineerRuns/Vergelijking.dms` als een runfile met de GUI. Via de GUI kan handmatige de vergelijking worden uitgevoerd. Ook zijn hier andere (visuele) variabelen te vinden die de gebruiker kan helpen bij de interpretatie van de vergelijking van strategieën.

