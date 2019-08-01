* **Beschrijving:** De 'Invoer' container omvat de data die als input door het model worden gebruikt om de modelberekeningen te maken.

* **Locatie:** De 'Invoer' container is te vinden onder het volgende pad:`/Invoer`

* **Hoe werkt het?:** In de container 'Invoer' worden twee typen informatie ingelezen, Invoerdata en Runinstellingen. Invoerdata omvat alle standaard data die in het model ingevoed wordt om de berekeningen te maken. Runinstellingen omdat de door de gebruiker gedefineerde parameters die het model aansturen.

## Invoerdata
Vesta maakt gebruik van verschillende invoerdata, waarbij het gaat om zowel [[ruimtelijke data|C.4.1 RuimtelijkeData]], zoals bijvoorbeeld de [[BAG|C.4.1 RuimtelijkeData##BAG]] en de ruimtelijke ontwikkeling van de gebouwde omgeving, als niet-ruimtelijke data, zoals [[(energie) kengetallen|C.4.2 Kengetallen]] en [[energieprijzen|C.4.3 Energieprijzen]]. 

De genoemde data invoerbestanden kunnen op twee verschillende plekken terugkomen binnen de Vesta directory structuur. Zoals beschreven in [[C.0 Vesta structuren]] zijn een aantal kengetallenbestanden terug te vinden in de Project directory, specifiek `Vesta\PD\VestaDV-master\data` en het grootste gedeelte van de data invoerbestanden, waaronder de ruimtelijke bestanden, in de SourceData directory `\Vesta\SourceData33`.

De verschillende invoerbestanden worden op eenzelfde manier beschreven, waarbij de volgende opzet is gehanteerd:
-	Opzet bestand(en): Hier wordt een algemene beschrijving gegeven van hoe de gebruiker het bestand moet lezen. Dus wat wordt bijvoorbeeld bedoeld met de verschillende sheets en wat wordt er beschreven in elke sheet. 
-	GeoDMS containers: Hier wordt gepresenteerd waar de desbetreffende de data kan worden gevonden binnen de GeoDMS GUI. De GUI is reeds uitgebreider besproken in [[C.0.3 Vesta configuratiestructuur en de GUI]]. 
-	Bronnen: Referenties voor de gebruikte bronnen binnen de onderbouwing van Vesta data

## Runinstellingen
Rekenen met het Vesta model geeft je de mogelijkheid om tal van mogelijke toekomsten te verkennen voor de ontwikkeling van de warmtetransitie in de gebouwde omgeving. Om deze mogelijke toekomsten te definiëren kan de modelleur voortbouwen op vooraf ingestelde [[DefaultInstellingen | C.4.4 DefaultInstellingen]] en enkele [[SpecifiekeInstellingen | C.4.5 SpecifiekeInstellingen]]. Naar wens, kan de modelleur deze instellingen aanpassen. Door bijvoorbeeld andere energieprijzenschema's aan te roepen, of te werken met pakketten van beleidsmaatregelen om de transitie te faciliteren.