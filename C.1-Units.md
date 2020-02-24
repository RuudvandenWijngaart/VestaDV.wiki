* **Beschrijving:** In de container Units staan alle eenheden gedefinieerd die het Vesta MAIS-model nodig heeft om de berekeningen correct uit te kunnen voeren.

* **Locatie:** `/Units/`

* **Hoe werkt het?:** In de Units container staan variabelen die beschrijven wat het model definieert als bijvoorbeeld een 'meter' en een 'KWh per jaar'. Deze Units worden vervolgens aangeroepen bij de berekeningen van het model wanneer bijvoorbeeld een afstand (in meter) of het energieverbruik (in KWh per jaar) moet worden vastgesteld. Vervolgens is er tevens een functie die controleer of de dimensies van het model overal correct is (dimensieanalyse; IntegrityCheck in de modelcode).

