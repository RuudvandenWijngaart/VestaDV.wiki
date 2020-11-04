_Nota bene: De leidraad-versie van het model kent twee jaargangen, 2019 en 2020. Op dit moment wordt de Vesta MAIS Wiki ge-update. Hierdoor kan het zijn dat op verschillende plekken enkel nog de jaargang van 2019 wordt beschreven. De installatie instructies voor jaargang 2020 vind u reeds [[hier | F.3.2 Installatie en instellingen Leidraad versie 2020]]._

Om de bediening van de Leidraad versie volledig te begrijpen is het van belang om stil te staan bij de structuur. Zoals in onderdeel [[F.2 | F.2 Het gebruik van Vesta MAIS in de Startanalyse]] schematisch beschreven is, bestaat deze versie uit een verzameling van strategieberekeningen die met elkaar vergeleken worden. Per sub-strategie wordt een volledige modelrun doorgerekend om vervolgens vergeleken te worden met de andere sub-strategieën binnen dezelfde (hoofd)strategie _S'X'_, waarna de resulterende (hoofd)strategieën vervolgens met elkaar vergeleken zullen worden om de variant te bepalen met de laagste nationale kosten. In dit onderdeel wordt uitlegt welke handelingen nodig zijn om een doorrekening te maken zoals in de Startanalyse.

## Achtergrond
In onderdeel D van deze Wiki is de bediening van Vesta 5.0 uitgelegd. Voor de bediening van één enkel sub-strategie geldt dezelfde werkwijze. Zo kan je bijvoorbeeld de runfile _S1a_B_LuchtWP.dms_ openen in de GUI, vervolgens parameters en instellingen wijzigen, en tot slot de resultaten inzien in de resultaten containers. De container 'LeidraadResultaten' presenteert de resultaten van de sub-strategie in 2030 (zichtjaar) zoals deze worden gebruik in onder andere de ['Startanalyse viewer' en de 'gemeenterapporten'](https://www.expertisecentrumwarmte.nl/themas/de+leidraad/startanalyse/default.aspx).

Echter, in de Startanalyse dienen de sub-strategieën met elkaar vergeleken te worden om uiteindelijk inzicht te krijgen in de strategie met de laagste nationale kosten. Voor de vergelijking vn zijn complete sets resultaten van al deze sub-scenario’s vereist. Dit gaat niet efficiënt met de GUI, omdat de GUI slechts één sub-strategie (middels een runfile per sub-strategie) per keer kan inladen. Dit zou betekenen dat de gebruiker handmatige alle sub-strategie moet inladen en de resultaten er van moet berekenen. Het produceren van de sets resultaten van alle sub-strategieën kan veel efficiënter berekent worden via batch-procedures. De batchprocedure berekent met 'één druk op de knop' alle sets resultaten van de sub-strategieën door en maakt tevens een vergelijking tussen de strategieën op basis van de laagste nationale kosten. De benodigde handelingen worden hieronder in het stappenplan beschreven. 

_Tip: %ProjDir%\Technische_toelichting_VestaLeidraadOktober2019.pdf biedt een overzicht van hoe de verschillende run- en batchfiles aan elkaar gerelateerd zijn!_

## Stappenplan
De volgende stappen dienen doorlopen te worden:

1. Volg de werkwijze zoals beschreven in onderdeel [[D.1 | D.1 Doorrekening van een run]] tot en met onderdeel [[D.2 | D.2 Resultaten genereren met GUI]] om de instellingen van je runs (sub-strategieën) aan te passen. Je hoeft hier nog geen resultaten op te slaan, maar je GeoDMS dient correct geconfigureerd te zijn. Mocht je wijzigingen aangebracht hebben in runfiles of andere .dms bestanden, zorg dan aan de hand van de gegeven werkwijze ervoor dat alle runfiles werken. 

2. Stel de juiste paden in voor de batch-procedures: Open `%ProjDir%\Runs\path\set.bat` met een tekstverwerker (bijvoorbeeld Notepad) en stel in de bovenste regels jouw machine specifieke paden in. Bij `prj_dir` moet verwezen worden naar je `%ProjDir% `(bijvoorbeeld `C:\Vesta-Leidraad-2020\PD\VestaDV-VestaStartanalyse2020`), bij `log_dir` moet verwezen worden naar de map waar jij je logbestanden wilt opslaan (bijvoorbeeld `C:\Vesta-Leidraad-2020\LD\Logfiles`) en `exe_dir` moet verwijzen naar de locatie van je GeoDMS versie 7182 (bijvoorbeeld `C:\Program Files\ObjectVision\GeoDms7206`). 

3. Er zijn nu twee verschillende resultaten generen: 

   a. Wil je de standaard resultaten berekenen zoals deze wordt weergegeven in de Startanalyse viewer? Roep dan in `%ProjDir%/Runs` het bestand batch_leidraad_runs.bat of batch_leidraad_runs_NL.bat aan voor respectievelijk een doorrekening van het studiegebied of voor heel Nederland. De resultaten worden geplaatst in je `%LD%` map.  

   b. Wil je gedetailleerde bebouwingsdata berekenen zoals deze wordt gepresenteerd in de gemeenterapporten? Doep dan in `%ProjDir%/Runs het bestand batch_leidraad_runs.bat of batch_leidraad_runs_NL.bat aan voor respectievelijk een doorrekening van het studiegebied of voor heel Nederland. De resultaten worden geplaatst in je `%LD%` map. 

_Noot: Indien je geen studiegebied hebt ingesteld in stap 1, dan is je studiegebied standaard 'NL' en zal er geen verschil zitten in de resultaten die wordt gegenereerd tussen de twee batchfiles. Een doorrekening van een kleiner studiegebied is doorgaans sneller dan een doorrekening voor heel Nederland._

## Aanpassen van de vergelijking
Mocht de gebruiker een aanpassing maken in hoe vergelijking tussen sub-strategieën wordt gemaakt, dan is dit ook mogelijk middels de GUI. Deze situatie kan zich voordoen als de gebruiker een bepaalde sub-strategie wil uitsluiten van de vergelijking. Standaard wordt de strategie S5 Waterstof niet in overweging genomen in de vergelijking. Met het aanpassen van de vergelijking kan de gebruiker instellen dat waterstof wel in overweging wordt genomen. _Het aanpassen van de vergelijking is een handeling voor de geavanceerde gebruiker_.

Om de vergelijking aan te passen dient runfile.dms geopend te worden in `%ProjDir%/Runs/Runfile.dms` als een runfile met de GUI. Navigeer met de GUI naar de container 'Vergelijking'. In deze container kan de gebruiker aanpassingen maken in de vergelijking die het model maakt. Ook zijn hier andere (visuele) variabelen te vinden die de gebruiker kan helpen bij de interpretatie van de vergelijking van strategieën. Om deze variabelen weer te geven in de GUI dient uiteraard de sets van resultaten van elke run (sub-strategie) te zijn doorgerekend (dus stappenplan is uitgevoerd t/m stap 3a; de LD map is gevuld met resultaten).

