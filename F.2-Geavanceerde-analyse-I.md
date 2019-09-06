In de geavanceerde analyse gaan we het startjaar aanpassen. Dit doen we met de energieprijzen. Om verschillende redenen kan het relevant zijn om met andere energieprijzen te rekenen dan standaard in het model aangegeven. Energieprijzen worden geladen met .csv bestanden in het model. Voor meer informatie over  het startjaar, zie onderdeel [[C.4.4 Defaultinstellingen]].

Probeer aan de hand van de opdracht zelf opzoek te gaan naar hoe de energieprijzen veranderd kunnen worden. Indien hulp nodig is kijk eerst naar onderdeel: **Welke bestanden heb ik nodig?**. Dit onderdeel biedt hulp betreft de locatie waar je de energieprijzen kan veranderen. Indien meer hulp nodig is kan je kijken naar het onderdeel: **Stappenplan**. Hier wordt per stap uitgelegd welke handelingen vericht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

## Opdracht
- Verlaag de elektriciteitsbelasting voor klein-gebruikers eenmalig in 2020 met 0,10 €/kWh.
- Vehoog de gasbeslasting voor klein-middengroot gebruikers van 2020 t/m 2050 met 0,30 €/m3.

## Welke bestanden heb ik nodig?
* Invoer data: `C:\Vesta\PD\VestaDV-master\data`
  * Vesta leest .csv bestanden, de .xls bestanden kunnen gebruik worden ter intrepetatie voor de gebruiker.
* Het gaat om de .csv bestanden:
  * **####_elek.csv** voor de elektriciteitsprijzen voor afnemers.
  * **####_gas.csv** voor de gasprijzen voor afnemers.

## Stappenplan

1. Open het 'Vesta_energieprijzen_WLO_hoog.xls en ga naar het `elektriciteit` en `gas` tabblad.

2. Voer je gewenste wijzigingen door zoals in de afbeeldingen hieronder. Wijzigingen in deze cellen worden doorgerekend in de datasheet.

[[images/usecaseadv_eprijs.jpg]]

[[images/usecaseadv_gprijs.jpg]]

3. Selecteer vervolgens de nieuwe data, bestaand uit de veriabele naam en alle datapunten t/m het jaar 2080. Hiervoor kan op het tablad `gas` de knop in cel B6 gebruikt worden. Sla de prijzendata op als .csv bestanden, geef deze de namen ‘####_elek.csv’ en ‘####_gas.csv’ (####; mag zelf gedefineerd worden). Controleer of de opzet van de gemaakte .csv bestanden overeenkomen met de orginele .csv bestanden (bijv. Vesta_energieprijzen_WLO_hoog_Elek.csv; zie figuur hieronder). Let hierbij op de comma seperator notatie en de punt decimaal notatie. 

[[images/vbprijzencsv.jpg]]

4. Pas de naamgeving (####) aan in de Basis.dms file naar de desbetreffende .csv bestanden.
   * '####' wordt aangeroepen in de parameter ‘prijzenbron’, zie hiervoor de scriptfile ‘Basis.dms’ in de folder 
 `Vesta\PD\VestaDV-master\Runs\DefaultSettings` (afbeelding hieronder).

[[images/usecaseadv_prijzenbron.jpg]]

5. Controleer of de aanpassingen gelukt zijn door te navigeren in de GUI naar:
    * `Referentie\Invoer\energieprijzen\Elektriciteit\Table`

6. Vervolgens kan je nieuwe resultaten genereren met de nieuwe energieprijzen.

## Extra
Naast het aanpassen van de elektriciteitsprijs en gasprijs kunnen ook andere energieprijzen aangepast worden. Zie hiervoor de volgende bestanden in de datamap `C:\Vesta\PD\VestaDV-master\data`:
  * **TypeInfo.csv** voor de uitkoppelingskosten voor restwarmte.
  * **OverigeKosten.csv** voor de kosten van commodities als biomassa en kolen.