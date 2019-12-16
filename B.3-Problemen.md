In dit onderdeel worden de handelingen uitgelgd wanneer een gebruiker problemen ondervind met het Vesta MAIS-model. De gebruiker dient eerst te kijken of het probleem wordt veroorzaakt door te veel cached data en local data. Indien dit het probleem niet oplost dient de gebruiker te kijken naar de problemen omschreven onder het kopje _bekende issues_. Hier wordt een groot deel van de problemen die gebruikers ondervinden behandeld. Indien het ondervonden probleem niet overeen komt met het overzicht, dient de gebruiker de handelingen te volgen onder het kopje _overige issues_.

## CalcCache en local data legen

Wanneer de gebruiker een foutmelding heeft is altijd een goede eerste optie om eerst te kijken of de Calcache en local data directory (LD) niet vol zit. Wanneer de gebruiker bijvoorbeeld een aanpassing doet in het energieprijzenbestand dan moet de CalCache eerst verwijderd worden voor opnieuw gerekend kan worden met Vesta MAIS. Ook voor andere aanpassingen is het handig om de CalCach en local data directory even leeg te gooien (locatie: `C:/Vesta/LD/`)

## Bekende issues

Hierbij volgt een overzicht van de bekende issues bij het installeren van en het werken werken met Vesta MAIS en de GeoDMS software:

* Foutmelding bij eerste keer starten van de GeoDmsGui.exe (na installatie):
_The program can't start because api-ms-win-crt-runtime-l1-1-0.dll is missing from your computer_. Zie: http://www.objectvision.nl/geodms/known-issues/installation-error 

* Brondata kan niet worden gelezen:
Na het openen van de GeoDMSGUI met het Vesta MAIS project en het opvragen van brondata worden items rood en verschijnen foutmeldingen over het niet kunnen lezen van data. Zie: http://www.objectvision.nl/geodms/known-issues/missing-sourcedata

* Vesta MAIS draait al:
Er kan 1 versie van Vesta MAIS (GUI or Batch) tegelijk draaien, als meerdere versies worden opgestart verschijnt een foutmelding over een gelockte CalcCache. Zie: http://www.objectvision.nl/geodms/known-issues/another-running-instance 

* Sommige virusscanners kunnen de werking van Vesta MAIS verstoren (bijvoorbeeld Avast Antivirus).

* Voor de volledige lijst met known issues voor de GeoDMS, zie: http://www.objectvision.nl/geodms/known-issues

* Het inlezen van csv-bestanden in Excel gaat fout: 
Het decimale scheidingsteken in de csv bestanden is altijd een punt. Dit geeft problemen indien het scheidingstekens van het systeem op niet op een punt (bijvoorbeeld een komma) staat. Dit is het geval bij sommige landinstellingen van het operating systeem zoals "Dutch (Netherlands)". Er zijn twee mogelijke oplossingen:
1. Zorg ervoor dat het operating systeem de punt als decimaal scheidingsteken hanteert. Bij Windows 10 gaat dit als volgt. Ga naar Windows System, Control Panel, Region, tabblad Formats en zet Format op "English (United States)". Excel hanteert dan automatisch de punt als decimaal scheidingsteken. Zie de eerste onderstaande screendump.
2. Zorg ervoor dat Excel de punt als decimaal scheidingsteken hanteert (het operating systeem hoeft dan niet te worden aangepast). Als voorbeeld hoe je dat kan doen gaan we hier uit van versie Excel 2016. De instellingen in versie Excel 2016 kun je wijzigen onder Options, Advanced. Vink "Use system seperators" uit en kies als "Decimal separator" de punt en voor de "Thousands seperator" de komma. Zie de tweede onderstaande screendump.

[[images/decimale_scheidingsteken_landinstellingen_windows10.jpg]]
  
  
[[images/decimale_scheidingsteken_in_excel.jpg]]

Voor info over het decimale scheidingsteken in Windows 2007, zie het volgende microsoft office issue: 
<a href="https://support.office.com/nl-nl/article/Het-scheidingsteken-voor-duizendtallen-of-decimalen-wijzigen-c093b545-71cb-4903-b205-aebb9837bd1e" target="_blank">Het-scheidingsteken-voor-duizendtallen-of-decimalen-wijzigen</a>


## Overige issues

Naast de bekende issues is het natuurlijk mogelijk dat een gebruiker problemen tegen het lijf loopt die hier niet beschreven staan. Dit kunnen verschillende soorten type problemen zijn. Om te zorgen dat gebruikers niet altijd afhankelijk zijn van het PBL is er binnen GitHub een ‘Issue’ pagina. Deze is te vinden in het tabblad van GitHub naast “Code”. 

### Forum
Het idee van deze issue-pagina is om gebruikers de mogelijkheid te geven om vragen te stellen over verschillende problemen die kunnen spelen bij het rekenen met Vesta MAIS. Een PBL-medewerker en/of ander gebruikers uit de Vesta MAIS-community zal dan reageren op dit probleem, waarbij zijn/haar antwoord ook op de issue-pagina komt te staan. Op deze manier kan een volgende gebruiker met hetzelfde probleem de oplossing gelijk vinden en hoeft deze geen antwoord van het PBL of de Vesta MAIS-community af te wachten. Op deze manier kan de issue-pagina als een soort Frequently Asked Questions (FAQ) pagina fungeren. Echter, voordat je een vraag stelt, controleer of de vraag niet al eerder is gesteld door een andere gebruiker. Een overzicht van alle forumregels is te vinden op de _issuepagina_.

### TraceLogFile
Indien er iets fout gaat in het model kan je sneller geholpen worden op het forum om de **TraceLogFile** te delen. De TraceLogFile is een bestandje dat bijhoud welke paden je opent binnen de GUI. Indien er foutmeldingen voorkomen tijdens het navigeren in de GUI worden ze 'gedocumenteerd' in de TraceLogFile. Om de TraceLogFile te activeren ga je binnen de GUI naar `Options -> General settings` en dient er een vinkje geplaatst te worden bij TraceLogFile (zoals beschreven in onderdeel [[B.2 Instellingen aanpassen en controle na installatie]]. De TraceLogFile wordt opgeslagen in de `%LocalDataDir%\Results\log`.

### Mantis
Om op de hoogte te blijven van de laaste ontwikkelingen met betrekking tot bug-fixes en model-updates kan Mantis gebruikt worden. Mantis is een bug tracker programma. Om gebruik te maken van Mantis is authorisatie noodzakelijk.
Voor geautoriseerde gebruikers, navigeer naar de volgende [link](http://www.mantis.objectvision.nl/roadmap_page.php).
 