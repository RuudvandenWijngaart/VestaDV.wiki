## SourceData Directory
De SoureData folder, ook wel SD genoemd, wordt gebruikt voor (grote) (GIS-) bronbestanden die meestal niet door de gebruiker gewijzigd worden (eventueel wel geupdate). Denk hierbij aan de BAG (Basisregistraties Adressen en gebouwen ), de geothermie contour en de ruimtelijke verspreiding van puntbronnen. De SourceData folder wordt in de GUI en code van Vesta MAIS aangeroepen als `%sourceDataDir%` of als `%sourceDataProjDir%`. _Wanneer de gebruiker precies dezelfde installatie instructies gevolgd heeft als in onderdeel [[B.1 Installeren]] wordt met `%SourceDataDir%` dus het volgende pad aangeroepen op je computer: `C:\Vesta\SourceData[versienummer]\`._

De folder is opgedeeld in de volgende subfolders:

1. **aanbod**: de ruimtelijke data aangaande de gebiedsmaatregelen betreffende het aanbod van energie: de puntbronnen, WKO en de geothermie in het shp-bestandsformaat (een veel gebruikt en open GIS-formaat). Ook de ligging van de gasleidingen van Stedin (Utrecht, Zuid-Holland, deel Friesland) is in deze folder opgenomen en dient enkel ter referentie.

2. **BAG**: BAG-bestanden in intern fss-formaat. vbo.fss, pand.fss en nummeraanduiding.fss zijn de bestanden die feitelijk worden gebruikt en tevens grootste bestanden, waarbij vbo staat voor VerblijfsObject. De BAG kan worden geupdate, zie hiervoor: [[D.5 Importeren en knippen van nieuwe BAG data]].

3. **CBS**: Data aangaande Kerncijfers Wijken en Buurten van het CBS.

4. **hulpbestanden**: GIS-bestanden tbv gebiedsindelingen en klimaatbestanden.

5. **PHN**: Pand Hoogte Bestand van Nederland ten behoeve van regionaal rekenen.

6. **RO**: Bestanden met de toekomstige **R**uimtelijke **O**ntwikkeling voor 4 zichtjaren (2020, 2030, 2040 en 2050). Er zijn twee scenario's opgenomen: 'WLO-Hoog' en 'WLO-Laag'. De RO bestanden brengen wijzigingen aan ten opzichte van het vorige zichtjaar:
    * Wonen: Voor 15 woningtypes wordt de nieuwbouw (zogenaamde uitleg) in absolute aantallen en gebieden waar gesloopt wordt (in combinatie met BAG komt men tot absolute aantallen) gegeven. Het gaat om gridcellen van 100 * 100 meter (1 hectare).
    * Utiliteit : Voor 6 utiliteitstypes wordt de nieuwbouw gegeven in BVO (Bedrijfsvloeroppervlak) in vierkante meters. De sloop wordt uitgedrukt in fracties (inbreiding en resterend).
    * Glastuinbouw: Per hectare wordt aangegeven waar glastuinbouw bij komt of verdwijnt. 

    In de code wordt default het WLO-Hoog-scenario aangeroepen (folder "20151123_RO_WLO_hoog_concentratie").

7. **vraag**: (GIS-)bestanden ten behoeve van de bebouwingscomponenten glastuinbouw en wonen (energielabels)