Vesta MAIS is het tegenovergestelde van een 'black-box model', elke parameter is open toegankelijk en kan naar wens worden aangepast. Ten behoeve van de gebruiksvriendelijkheid van het doorrekenen van een toekomstscenario zijn verschillende parameters die door velen gevarieerd worden verzameld in slechts drie bestanden om het definiëren van een run te vereenvoudigen. Deze bestanden zijn:
* **De Runfile:** `%ProjDir%\Runs\Referentie.dms`
* **De basisinstellingen:** `%ProjDir%\Runs\DefaultSettings\Basis.dms`
* **De Toekomstige keuzen:** `ProjDir%\Runs\DefaultSettings\Toekomst.dms`

Het aanpassen van deze bestanden geeft de modelleur de mogelijkheid om zelf scenario's te ontwikkelen. Hierdoor kunnen bijvoorbeeld verschillende toekomstscenario’s worden verkend voor de ontwikkeling van de energievraag in de gebouwde omgeving, met verschillende beleidsinstrumenten worden gerekend of verschillende aannamen voor de beschikbaarheid van WKO en Geothermie in specifieke gebieden.

Indien de gebruiker zelf scenario's wil defineren kan de gebruiker de parameters in de bestanden voor de basisinstellingen en de toekomstige keuzen wijzigen. Een beschrijven over hoe de basisinstellingen en toekomstige keuzen werken verwijzen we je naar onderdeel [[C.5.5 DefaultInstellingen]]. Om zelf scenario's te defineren moet de modelcode gewijzigd worden, zie onderdeel [[B.4 Tips voor de gebruiker]] voor meer informatie. Van de bovenaan genoemde 3 bestanden wordt de Runfile hieronder kort beschreven. De Runfile is het bestand die de basisinstellingen en toekomstige keuzen aanroept om vervolgens mee te rekenen.

## Runfile
De runfile is hét bestand dat een doorrekening aanstuurt. De standaard runfile meegeleverd in Vesta MAIS is Referentie.dms (`%ProjDir%\Runs\Referentie.dms`). Echter, het is ook mogelijk om zelf verschillende (meerdere) runfiles te maken met ieder een hun eigen toekomstscenario's. Door het defineren van verschillende runfiles kunnen verschillende scenario's met elkaar vergeleken worden (zie onderdeel [[D.3 Resultaten genereren met batch procedure]] voor meer informatie).

Wanneer u de code van de runfile leest zult u de configuratiestructuur van het Vesta MAIS-model herkennen zoals deze wordt weergegeven in de [[GUI |C.0.3 Configuratiestructuur en de GUI]]. In de runfile worden onder andere de [[basisinstellingen en toekomstinstellingen|C.5.5 DefaultInstellingen]] ingelezen voor een modelrun. Hierbij gaat het om het aanroepen van bepaalde omgevingsvariabelen, zoals de energieprijzen of de ruimtelijke ontwikkeling, maar ook keuzen in beleidsinstrumenten zoals subsidies en verplichtingen.

In de runfile ziet u onder de container 'SpecifiekeInstellingen' hoe deze standaardinstellingen worden aangeroepen. Goed om te vermelden is dat Vesta MAIS werkt met een 'overervingsstructuur'. Zo zien we dat de standaarinstellingen in Basis.dms worden meegegeven aan het startjaar van het model. Vervolgens zien we dat in het toekomstige zichtjaar 2020 de standaardinstellingen in Basis.dms worden overschreven met de toekomstige instellingen in Toekomst.dms onder container Stap_1. Vervolgens worden deze instellingen in het toekomstige zichtjaar 2030 wederom overschreven met de toekomstige instellingen in Toekomst.dms onder container Stap_2. Deze overervingsstructuur kan je zelf aanpassen voor de zichtjaren t/m 2050.

[[images/Runfile_referentie.jpg]]

## Runfiles doorrekenen
Het doorrekenen van de runfiles (met de onderliggende scenario's) kan op twee manieren:
1. Door data direct op te vragen vanuit de **Graphical User Interface (GUI)** van het model, zie hiervoor de onderdeel [[D.2 Resultaten genereren met GUI]] voor meer informatie; of,
2. Door een batch-run uit te voeren, zie hiervoor onderdeel [[D.3 Resultaten genereren met batch procedure]] voor meer informatie.

Middels methode 1 kan specifieke data worden opgevraagd en direct worden bekeken van een enkele run, door te navigeren met de GUI naar de [[TussenResultaten | C.7 TussenResultaten]] en [[Resultaten | C.8 Resultaten]] containers. Methode 2 rekent het volledige model door voor (indien gedefineerd) verschillende runs en geeft de modelleur de mogelijkheid om op het gekozen aggregatieniveau de gewenste rapportages weg te schrijven.
