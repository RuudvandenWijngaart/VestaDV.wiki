In de geavanceerde analyse gaan we de energieprijzen wijzigen. Om verschillende redenen kan het relevant zijn om met andere energieprijzen te rekenen dan standaard in het model aangegeven. Energieprijzen worden geladen met .csv bestanden in het model. Voor meer informatie over  het startjaar, zie onderdeel [[C.5.5 Defaultinstellingen]].

Probeer aan de hand van de opdracht zelf opzoek te gaan naar hoe de energieprijzen veranderd kunnen worden. Indien hulp nodig is kijk eerst naar onderdeel: **Welke bestanden heb ik nodig?** Dit onderdeel biedt hulp betreft de locatie waar je de energieprijzen kan veranderen. Indien meer hulp nodig is kan je kijken naar het onderdeel: **Stappenplan**. Hier wordt per stap uitgelegd welke handelingen verricht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

## Opdracht
- Verlaag de elektriciteitsbelasting voor klein-gebruikers eenmalig in 2020 met 0,10 €/kWh tov. de huidige prijzen in het model.
- Verhoog de belasting op gas voor klein-gebruikers van 2020 t/m 2050 met 0,30 €/m3 de huidige prijzen in het model.

## Welke bestanden heb ik nodig?
* Invoer data: `%ProjDir%\data`
* Het gaat om de .csv bestanden:
  * **####_Elek.csv** voor de elektriciteitsprijzen voor afnemers.
  * **####_Gas.csv** voor de gasprijzen voor afnemers.

## Stappenplan

1. Open '20190909_Energieprijzen_KEV2019_Elek.csv' en '20190909_Energieprijzen_KEV2019_Gas.csv' met Excel. De energieprijzen in deze bestanden worden standaard gebruikt in het model.

2. Om .csv bestanden aan te passen in Excel format dient de optie 'Text to Columns' gebruikt te worden.

3. Voer je gewenste wijzigingen door onder de kolom 'KG_PC_BEL_' in de Elek- en Gas-bestanden (om de belasting voor kleingebruikers aan te passen). Voor een volledige uitleg van alle variabelen in de prijzenbestanden zie onderdeel [[C.0.4 Naamgeving variabelen]]. Houd dus rekening mee dat de aanpassing in 'KG_PC_BEL' gevolgen hebben voor de 'KG_PC_BTW' en 'KG_P'.

[[images/usecaseadv_gprijs.jpg]]
_Voorbeeld aanpassing van de belasting op gas._

4. Sla vervolgens deze prijzendata op als .csv bestanden, geef deze de namen ‘####_Elek.csv’ en ‘####_Gas.csv’ (####; mag zelf gedefinieerd worden). Controleer of de opzet van de gemaakte .csv bestanden overeenkomen met de orginele .csv bestanden (bijv. met die van 20190909_Energieprijzen_KEV2019_Elek.csv). Let hierbij op de comma seperator format en de punt decimaal notatie. 

5. In de container SpecifiekeInstellingen worden de .csv bestanden met de energieprijzen aangeroepen.
   * In de container SpecifiekeInstellingen onder de parameter ‘prijzenbron’ moet verwezen worden naar de nieuwe naam (####) van de .csv bestanden waar de energieprijzen zijn opgeslagen. Navigeer met de GUI naar: `/Invoer/SpecifiekeInstellingen/prijzenbron`. Open de parameter prijzenbron met de Crimson Editor en pas de parameter aan naar de nieuwe naam (afbeelding hieronder).

[[images/usecaseadv_prijzenbron.jpg]]

6. Controleer of de aanpassingen gelukt zijn door te navigeren in de GUI naar:
    * `Referentie\Invoer\energieprijzen\Elektriciteit\Table`
    * `Referentie\Invoer\energieprijzen\Gas\Table`

7. Vervolgens kan je nieuwe resultaten genereren met de nieuwe energieprijzen.

## Extra
Naast het aanpassen van de elektriciteitsprijs en gasprijs kunnen ook andere energieprijzen aangepast worden. Zie hiervoor de volgende bestanden in de datamap `%ProjDir%\data`:
  * **TypeInfo.csv** voor de uitkoppelingskosten voor restwarmte.
  * **OverigeKosten.csv** voor de kosten van commodities als biomassa en kolen.