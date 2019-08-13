Vesta is het tegenovergestelde van een 'black-box model', elke parameter is open toegankelijk en kan naar wens worden aangepast. Ten behoeve van de gebruiksvriendelijkheid van het doorrekenen van een toekomstscenario zijn verschillende parameters die door velen gevarieerd worden verzameld in slechts drie bestanden om het definiëren van een run te vereenvoudigen. Deze bestanden zijn:
* **De Runfile:** `C:\Vesta\PD\VestaDV-master\Runs\Referentie.dms`
* **De basisinstellingen:** `C:\Vesta\PD\VestaDV-master\Runs\DefaultSettings\Basis.dms`
* **De Toekomstige keuzen:** `C:\Vesta\PD\VestaDV-master\Runs\DefaultSettings\Toekomst.dms`

Het aanpassen van deze bestanden geeft de modelleur de mogelijkheid om zelf scenario's te ontwikkelen. Hierdoor kunnen bijvoorbeeld verschillende toekomstscenario’s worden verkend voor de ontwikkeling van de energievraag in de gebouwde omgeving, met verschillende beleidsinstrumenten worden gerekend of verschillende aannamen voor de beschikbaarheid van WKO en Geothermie in specifieke gebieden.

Indien de gebruik zelf scenario's wil defineren kan de gebruiker de parameters in de de bestanden voor de basisinstellingen en de toekomstige keuzen wijzigen. Zo kan de gebruiker zelf verschillende scenario's te defineren voor het startjaar en de toekomstjaren. Een beschrijven over hoe de basisinstellingen en toekomstige keuzen werken verwijzen we u naar onderdeel [[C.4.4 DefaultInstellingen]]. Om zelf scenario's te defineren moet de modelcode gewijzigd worden, zie onderdeel [[B.4 Tips voor de gebruiker]] voor meer informatie. Van de bovenaan genoemde 3 bestanden wordt de Runfile hieronder kort beschreven. De Runfile is het bestand die de basisinstellingen en toekomstige keuzen aanroept om vervolgens door te rekenen.

## Runfile
De runfile is hét bestand dat een doorrekening aanstuurt. De standaard runfile meegeleverd in Vesta is Referentie.dms (`C:\Vesta\PD\VestaDV-master\Runs\Referentie.dms`). Echter, het is ook mogelijk om zelf verschillende (meerdere) runfiles te maken met ieder een hun eigen toekomstscenario's. Door het defineren van verschillende runfiles kunnen verschillende scenario's met elkaar vergeleken worden (zie onderdeel [[D.3 Resultaten genereren met batch procedure]] voor meer informatie).

Wanneer u de code van de runfile leest zult u de configuratiestructuur van het Vesta model herkennen zoals deze wordt weergegeven in de [[GUI |C.0.3 Vesta configuratiestructuur en de GUI]]. In de runfile worden onder andere de [[basisinstellingen en toekomstinstellingen|C.4.4 DefaultInstellingen]] ingelezen voor een modelrun. Hierbij gaat het om het aanroepen van bepaalde omgevingsvariabelen, zoals de energieprijzen of de ruimtelijke ontwikkeling, maar ook keuzen in beleidsinstrumenten zoals subsidies en verplichtingen. In onderdeel [[D.3 Model code wijzigen en zoeken met Crimson Editor]] wordt uitgelegd hoe deze variabelen kunnen worden gewijzigd.

In de runfile ziet u tussen regel 27 en 48 hoe deze standaardinstellingen worden aangeroepen. Goed om te vermelden is dat Vesta werkt met een 'overervingsstructuur'. Op regel 37 worden alle standaarinstellingen meegegeven voor het startjaar in het model. In regel 44 wordt meegegeven met aangepaste instellingen te werken voor zichtjaar 2020 en zichtjaar 2030, waarna zichtjaren 2040 en 2050 de instellingen van de zichtjaren daarvoor overnemen.

[[images/Runfile_referentie.jpg]]

## Runfiles doorrekenen
Het doorrekenen van de runfiles (met de onderliggende scenario's) kan op twee manieren:
1. Door data direct op te vragen vanuit de **Graphical User Interface (GUI)** van het model, zie hiervoor de onderdeel [[D.2 Resultaten genereren met de GUI]] voor meer informatie; of,
2. Door een batch-run uit te voeren, zie hiervoor onderdeel [[D.3 Resultaten genereren met batch procedure]] voor meer informatie.

Middels methode 1 kan specifieke data worden opgevraagd en direct worden bekeken van een enkele run, door te navigeren met de GUI naar de [[TussenResultaten | C.6 TussenResultaten]] en [[Resultaten | C.7 Resultaten]] containers. Methode 2 rekent het volledige model door voor (indien gedefineerd) verschillende runs en geeft de modelleur de mogelijkheid om op het gekozen aggregatieniveau de gewenste standaard, of eigen, rapportages weg te schrijven.
