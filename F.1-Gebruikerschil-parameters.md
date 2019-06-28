Gebruikerschil parameters zijn model parameters die gedefinieerd worden in de in te lezen runfile (en niet in een door verschillende run files geincludeerde model component scripts). Hiermee kan de modelleur gemakkelijk model parameters aanpassen en berekenen wat de effecten zijn voor de warmtevoorziening. Alle Gebruikerschil parameters zijn te vinden in de `container DefaultInstellingen`. De gebruikerschil parameters zijn op te slaan en in te laden via runfiles. 

Standaard wordt de runfile 'Referentie.dms' geopend. Deze runfile roepen 'basis.dms' en 'toekomst.dms' aan. Met deze twee bestanden kunnen parameters aangepast worden via de Crimson Editor. In 'basis' staan de uitgangswaarden gedefineerd die in het startjaar van de modelrun worden aangeroepen. In 'toekomst' kunnen toekomstige veranderingen worden gedefineerd (voor de jaren 2020, 2030, 2040 of 2050) die de waarden tenopzichte van het start jaar overschijven. 

In de figuur hieronder wordt bijvoorbeeld labelsprongen gedefineerd in de toekomst.
[[images/Defaultinstellingen.jpg]]
Deze labelsprongen worden aangeroepen in 2020 via de runfile
[[images/runfile.jpg]]

Er kunnen ook meerdere toekomstige veranderingen worden gedefineerd per jaar. Hiervoor moeten meeredere toekomst files worden aangemaakt (bijvoorbeeld toekomst_2030.dms en toekomst_2040.dms). Bij meerdere toekomstige veranderingen gelden het overervings principe: veranderingen in toekomstige jaren overschijven de waarden van de jaren ervoor. Indien er gebruik gemaakt wordt van meerdere toekomsten zullen deze wel aangeroepen moeten worden in de runfile (standaard 'referentie'.dms

## Stappenplan: voorbeeld 'wijzigen benodigde capaciteit vanuit het primaire net voor gebiedsopties'
