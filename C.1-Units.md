* **Beschrijving:** In de container Units staan alle eenheden gedefinieerd die het Vesta model nodig heeft om de berekeningen correct uit te kunnen voeren.

* **Locatie:** De Units container is te vinden onder het volgende pad: `/Units/`

* **Hoe werkt het?:** In de Units container staan variabelen die beschrijven wat het model defineert als bijvoorbeeld een 'meter' en een 'KWh per jaar'. Deze Units worden vervolgens aangeroepen bij de berekeningen van het model wanneer bijvoorbeeld een afstand (in meter) of het energieverbruik (in KWh per jaar) moet worden vastgesteld. Vervolgens is er tevens een functie die controleer of de dimensieanalyse van het model overal correct is (IntegrityCheck in Resultaten.dms).

