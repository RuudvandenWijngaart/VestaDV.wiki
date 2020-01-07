Met het Vesta MAIS model kunnen vele verschillende resultaten berekend worden. Hierdoor kan het lastig zijn voor een beginnende gebruiker om zijn of haar relevante resultaten te vinden. Om deze gebruikers op weg te helpen wordt in dit onderdeel een omschrijving gegeven van de resultaten die de meeste gebruikers nodig zullen hebben bij hun analyse naar de warmtetransitie. De bijbehorende GUI paden van de resultaten zullen ook gepresenteerd worden zodat de gebruiker zelf deze resultaten kan visualiseren met de GUI of zelf een selectie van resultaten kan maken met de batch procedure (zie **Selectie van resultaten** in onderdeel [[D.3 Resultaten genereren met batch procedure]].
## Zoekstrategie
PBL biedt de gebruiker al enige hulp door belangrijke outputindicatoren voor standaardrapportages op te nemen in de Resultaten container ([[C.8 Resultaten]]). We raden dan ook aan om eerst in deze container te zoeken als je opzoek bent naar een resultaat. 
Echter, soms ben je opzoek naar een specifiek gedetailleerd resultaat. Ga dan opzoek in de TussenResultaten container ([[C.7 TussenResultaten]]). In deze container kan je alle resultaten vinden die het model kan berekenen. Omdat hier alle resultaten staan kan het lastig zijn om door deze container te navigeren. 
## Overzicht belangrijke resultaten
Hieronder worden enkele belangrijke resultaten toegelicht die interessant kunnen zijn voor een analyse naar de warmtetransitie.

**Optimale warmteopties voor gebouwen:**
* Optimale alternatieve warmteoptie per bebouwingscomponent: `/Resultaten/Rx_xxxx/AllocatieResultaten/[Bebouwingscomponent]/WarmteAllocatie`
* De jaarlijkse energieproductie per bron: `/Resultaten/ProductiePerBron/Rx_xxxx`

**Maatregelenrapportages per bebouwingscomponent:**
* De toegepast isolatiemaatregelen per type gebouw per gemeente: `/Resultaten/Rx_xxxx/MaatregelenRapportage/[Bebouwingscomponent]/[GMcode]/Bebouwingsrapportage/Gebouw/Verbeteringen/Table`
* De toegepaste opwekkingsmaatregelen per type gebouw per gemeente: `/Resultaten/Rx_xxxx/MaatregelenRapportage/[Bebouwingscomponent]/[GMcode]/Bebouwingsrapportage/Gebouw/Opwekking/Table`
* De toegepaste gebiedsmaatregelen per type gebouw per gemeente: `/Resultaten/Rx_xxxx/MaatregelenRapportage/[Bebouwingscomponent]/[GMcode]/Bebouwingsrapportage/Gebied/Opwekking/Table`

**Kosten van de energietransitie:**
* Jaarlijkse kosten voor gebouwmaatregelen: `/Resultaten/Rx_xxxx/Maatschappelijk/gebouwen/Kmi_Totaal` _(in dezelfde container staan de individuele kostenposten)_ 
* Jaarlijkse kosten voor lokale energieproductie: `/Resultaten/Rx_xxxx/Maatschappelijk/LokaleEnergieProductie/Kmi_Totaal` _(in dezelfde container staan de individuele kostenposten)_ 
* Jaarlijkse kosten voor gebiedsopties: `/Resultaten/Rx_xxxx/Maatschappelijk/Gebiedsopties_Kmi/totaal` _(in dezelfde container staan de individuele kostenposten)_


