# SourceData Directory (%sourceDataDir% en %sourceDataProjDir%)
De SoureData folder wordt gebruikt voor (grote) (GIS-) bronbestanden die meestal niet door de gebruiker gewijzigd worden (eventueel wel geupdate). Denk hierbij aan de BAG (Basisregistraties Adressen en gebouwen ), de geothermie contour en de ruimtelijke verspreiding van puntbronnen. De folder is opgedeeld in de volgende subfolders:

**Aanbod**: de ruimtelijke data aangaande de gebiedsmaatregelen betreffende het aanbod van energie: de puntbronnen, WKO en de geothermie in het shp-bestandsformaat (een veel gebruikt en open GIS-formaat). Ook de ligging van de gasleidingen van Stedin (Utrecht, Zuid-Holland, deel Friesland) is in deze folder opgenomen en dient enkel ter referentie.

**BAG**: BAG-bestanden in intern fss-formaat. vbo.fss, pand.fss en nummeraanduiding.fss zijn de bestanden die feitelijk worden gebruikt en tevens grootste bestanden, waarbij vbo staat voor VerblijfsObject. De BAG kan worden geupdate, zie hiervoor: [[E.3.5 UseCase Importeren van nieuwe BAG data en het gebruik van de BAG import tool]]

**CBS**: Data aangaande Kerncijfers wijken en buurten 2013-2015

**hulpbestanden**: GIS-bestanden tbv gebiedsindelingen en klimaatbestanden

**ImportedData**: lookup-tabel vo_pc6_table.dbf

**tiff**: Achtergrond GIS-referentiebestanden

**vraag**: (GIS-)bestanden ten behoeve van de bebouwingscomponenten glastuinbouw en wonen (energielabels)

**WLO2Energy**: bestanden met de toekomstige ruimtelijke ontwikkeling voor 4 zichtjaren (2020, 2030, 2040 en 2050) voor twee scenario's WLO-Hoog en WLO-Laag. Het gaat om de wijzigingen ten opzichte van het vorige zichtjaar:
   - Wonen: Voor 15 woningtypes wordt de nieuwbouw (zogenaamde uitleg) in absolute aantallen en gebieden waar gesloopt wordt (in combinatie met BAG komt men           tot absolute aantallen) gegeven. Het gaat om gridcellen van 100 * 100 meter (1 hectare).

   - Utiliteit : Voor 6 utiliteitstypes wordt de nieuwbouw gegeven in BVO (Bedrijfsvloeroppervlak) in vierkante meters. De sloop wordt uitgedrukt in fracties (inbreiding en resterend).

- Glastuinbouw: per hectare wordt aangegeven waar glastuinbouw bij komt of verdwijnt. 

In de code wordt default het WLO-Hoog-scenario aangeroepen (folder "hoog_concentratie_231115").
