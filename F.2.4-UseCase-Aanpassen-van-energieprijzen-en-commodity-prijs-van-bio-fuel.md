De diverse prijscomponenten van gas, elektra, overige kosten (biofuel en kolen), en type informatie van gebiedsopties zijn gedefineerd in [[.csv tabellen|https://nl.wikipedia.org/wiki/Kommagescheiden_bestand]] die in de folder %projdir%\data zijn te vinden. De filenamen van deze tabellen beginnen allemaal met wat als [[Gebruikerschil parameter|F.1 Gebruikerschil parameters]] prijzenbron is gedefinieerd, die standaard de waarde '20160528_Vesta_energieprijzen_WLO_hoog' heeft. 

Deze tabellen kunnen worden gewijzigd, er kan door wijziging van de prijzenbron parameter een andere set van tabellen gelezen worden en de gebruiker kan deze tabellen kopieren en onder een nieuwe naam verder bewerken. Ook kan het overeenkomstige .xls bestand geopend worden en kunnen betreffende selctie ranges geactiveerd, bewerkt en naar het klembord gekopieerd worden teneinde in een tekst editor deze data in een .csv bestand te overschrijven. Let er op dat in het .csv bestand de ';' als veldseparator en de '.' als decimaalteken wordt gebruikt, en er geen komma's of quotes in ongequoteerde velden mogen voorkomen.

Het volgende quartet aan tabellen moet beschikbaar zijn:
* xxx_Elek.csv
* xxx_Gas.csv
* xxx_OverigeKosten.csv
* xxx_TypeInfo.csv

Het bijbehorende xxx.xls wordt niet door Vesta gelezen maar kan gebruikt worden om eenvoudiger nieuwe data samen te stellen. Deze bevat selection regions met namen die overeen komen met de quartet suffices, waarin informatie over de te specificeren kolommen is te vinden.
