* **Beschrijving:** De 'Invoer' container omvat het grootste deel van de data die als input door het model wordt gebruikt om de modelberekeningen te maken.

* **Locatie:** `/Invoer`

* **Hoe werkt het?:** In de container 'Invoer' worden twee typen informatie ingelezen, Invoerdata en Runinstellingen. Invoerdata omvat alle standaard data die in het model ingevoegd wordt om de berekeningen te maken. Runinstellingen zijn de door de gebruiker gedefinieerde parameters die het model aansturen.

## Invoerdata
Vesta MAIS maakt gebruik van verschillende invoerdata, waarbij het gaat om zowel [[ruimtelijke data|C.6.1 RuimtelijkeData]] (bijvoorbeeld de BAG en de ruimtelijke ontwikkeling van de gebouwde omgeving) als niet-ruimtelijke data zoals [[(energie) kengetallen|C.6.2 Kengetallen]] en [[energieprijzen|C.6.3 Energieprijzen]]. 

De genoemde data invoerbestanden kunnen op twee verschillende plekken terugkomen binnen de Vesta MAIS folderstructuur. Zoals beschreven in [[C.0 Structuren]] zijn een aantal kengetallenbestanden terug te vinden in de Project directory, specifiek `%ProjDataDir%\data`. Het grootste gedeelte van de data invoerbestanden (waaronder de ruimtelijke bestanden) is te vinden in de SourceData directory: `%SourceDataDir%`.

## Runinstellingen
Rekenen met het Vesta MAIS-model geeft je de mogelijkheid om tal van mogelijke toekomsten te verkennen voor de ontwikkeling van de warmtetransitie in de gebouwde omgeving. Om deze mogelijke toekomsten te definiëren kan de modelleur voortbouwen op vooraf ingestelde [[DefaultInstellingen | C.6.4 DefaultInstellingen]] en enkele [[SpecifiekeInstellingen | C.6.5 SpecifiekeInstellingen]]. Naar wens, kan de modelleur deze instellingen aanpassen, door bijvoorbeeld andere energieprijzenschema's aan te roepen, of te werken met pakketten van beleidsmaatregelen om de transitie te faciliteren.