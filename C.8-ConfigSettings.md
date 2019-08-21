* **Beschrijving:** Hier worden enkele paden in het model gedefinieerd zoals het SourceData pad en het EnergieData pad.

* **Locatie:** `/ConfigSettings`

* **Hoe werkt het?:** De definities zijn kort en bondig:
   * parameter<string> SourceDataProjDir: [ '%sourceDataDir%' ];
   * parameter<string> EnergieDataProjDir: [ '%projdir%/data' ];
   De paden hangen af de door de gebruiker zijn ingestelde folderstructuur.