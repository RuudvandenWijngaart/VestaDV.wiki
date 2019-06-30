* **Beschrijving:** In de container 'model' bevinden zich de rekenregels van het model. Waar in voorgaande onderdelen is uitgelegd waar invoerbestanden, instellingen of parameters  aangepast kunnen worden gaat het hier om de wijze waarop Vesta rekent. Deze rekenregels gaan we niet regel voor regel beschrijven, maar het is wel goed om ter illustratie enkele van deze rekenschema's nader te bekijken. In dit onderdeel wordt ingegaan op deze rekenonderdelen, waarbij dit een pagina is die in ontwikkeling is en daarom zullen er nog meer beschrijvingen van rekenonderdelen volgen. 

* **Locatie:** `/model`

* **Hoe werkt het?**

Het gros van de rekenschema's zijn verzameld in de lager gelegen container [[CalculationSchemes|C.5.1 CalculationSchemes]], oftewel rekenschema's. 

In de lager gelegen container [[ReportingMetaData|C.5.2 ReportingMetaData]] worden er twee rekenschema's aangeroepen, één gericht op de rapportage van financiële outputindicatoren en één gericht op modeltechnische 'transformaties'. Laatstgenoemde is voor de meeste gebruikers irrelevant.