## SourceData Directory
De SoureData folder, ook wel SD genoemd, omvat het grootste deel van alle invoerdata van het model. Hier zijn (grote) (GIS-) bronbestanden  opgeslagen die meestal niet door de gebruiker gemakkelijk gewijzigd kan worden (eventueel wel geüpdatet). Denk hierbij aan de BAG (Basisregistraties Adressen en gebouwen ), de geothermiecontour en de ruimtelijke locaties van puntbronnen. De SourceData folder wordt in de Grafische User Interface (GUI) en code van Vesta MAIS aangeroepen als `%sourceDataDir%` of als `%sourceDataProjDir%`. _Wanneer de gebruiker precies dezelfde installatie instructies gevolgd heeft als in onderdeel [[B.1 Installeren]] wordt met `%SourceDataDir%` het volgende pad aangeroepen op je computer: `C:\Vesta\SourceData[versienummer]\`._

De folder is opgedeeld in de volgende subfolders:

1. **aanbod**: Omvat de ruimtelijke data van de gebiedsmaatregelen die het energieaanbod verzorgen: de midden-temperatuur en lage-temperatuur puntbronnen (in .csv format), WKO en geothermiecontouren (GIS-formaat). Ook de ligging van de gasleidingen van Stedin (Utrecht, Zuid-Holland, deel Friesland) is in deze folder opgenomen en dient enkel ter referentie.

2. **BAG**: De BAG beschrijft de locatie en de eigenschappen van verschillende panden in Nederland, waar Vesta MAIS vervolgens mee rekent. De BAG-bestanden zijn opgenomen in een intern .fss formaat. Vbo.fss, pand.fss en nummeraanduiding.fss zijn de bestanden die feitelijk worden gebruikt; waarbij vbo staat voor VerblijfsObject.  De BAG kan worden geüpdatet, zie hiervoor [[onderdeel D.5|D.5 Importeren van nieuwe BAG data]].

3. **CBS**: Data aangaande Kerncijfers Wijken en Buurten van het CBS.

4. **hulpbestanden**: GIS-bestanden t.b.v. gebiedsindelingen (o.a. buurtkaart en provinciekaart) en klimaatbestanden.

5. **infra**: In deze map zitten de bronbestanden voor de infrastructuur. Hier zitten bijvoorbeeld de eigenschappen van het elektriciteitsnet en het gasnet in. Deze bestand worden o.a. gebruikt bij de berekening van benodigde netverzwaring van het elektriciteitsnet en het aanpassen/vervangen van het aardgasnet. Daarnaast vind je een bestand die aangeeft waar huidige warmtenetten liggen in Nederland. Tot slot vind je er een bestand die de benodigde buislengtes aangeeft per buurt voor een warmtenet. Deze bestanden worden uiteraard gebruikt bij de berekening van de kosten van de infrastructuur van warmtenetten. 

6. **RO**: Bestanden met de toekomstige **R**uimtelijke **O**ntwikkeling voor 4 zichtjaren (2020, 2030, 2040 en 2050). Er zijn twee scenario's opgenomen: 'WLO-Hoog' en 'WLO-Laag'. De RO bestanden brengen wijzigingen aan ten opzichte van het vorige zichtjaar:
    * Wonen: Geeft aan waar nieuwbouw woningen worden geplaatst en waar bestaande woningen worden gesloopt in absolute aantallen.
    * Utiliteit : Geeft aan waar nieuwbouw utiliteiten worden geplaatst gegeven in BVO (Bedrijfsvloeroppervlak) in vierkante meters. De sloop wordt uitgedrukt in fracties (inbreiding en resterend).
    * Glastuinbouw: Per hectare wordt aangegeven waar glastuinbouw bij komt of verdwijnt. 

    Deze RO informatie is verwerkt in een kaart met gridcellen van 100 * 100 meter (1 hectare) die aangeven waar de nieuwbouw en sloop plaatsvinden. In de code wordt standaard het WLO-Hoog-scenario aangeroepen (folder "20151123_RO_WLO_hoog_concentratie").

7. **vraag**: (GIS-)bestanden ten behoeve van de bebouwingscomponenten glastuinbouw en wonen. Hierin wordt o.a. de energielabels van woningen in opgenomen, die vervolgens impact hebben op de energievraag.