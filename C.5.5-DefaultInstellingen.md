* **Beschrijving:** In deze container zijn een groot aantal 'standaardinstellingen' verzameld welke deel uitmaken van uw modelrun instellingen. In het onderdeel [[D.1 Doorrekening van een run]] wordt nader context gegeven bij het concept van een modelrun.

* **Locatie:** `/Invoer/DefaultInstellingen`

* **Hoe werkt het?**  De Defaultinstellingen kunnen onderverdeeld worden in **Basis** en **Toekomst** instellingen. Deze instellingen bepalen hoe de modelparameters er in het startjaar uitziet en hoe zij zich ontwikkellen in de toekomst.

## De basisinstellingen

De basis instellingen vermelden de instellingen voor het startjaar van de doorrekening. Dit bestand wordt bovendien tevens gebruikt als basis voor de overige instellingen per zichtjaar, zie voor een uitleg van de overervingsstructuur [[deze pagina|D.1 Doorrekening van een run]]. 

Pad in de GUI: `/Invoer/DefaultInstellingen/Basis`

Pad op uw computer: `%ProjDataDir%\Runs\DefaultSettings\Basis.dms`

### Beschrijving van de instellingen

Er is een grote diversiteit aan instellingen mogelijk binnen dit bestand, welke variëren van subsidies tot de mee te nemen gebiedsopties binnen het scenario. Hieronder wordt om u op weg te helpen van een selectie van de mogelijke instellingen nader toegelicht wat het precies is en wat u er mee kan. Deze instellingen zijn aan te passen met de Crimson Editor om bijvoorbeeld scenario's te genereren.

**Parameter PlanRegioNaam (Niveau van doorrekenen gebiedsopties)

Het is mogelijk om de rentabiliteit van gebiedsopties op verschillende ruimtelijke niveaus door te rekenen. Hierbij worden er op dit moment twee verschillende ruimtelijke niveaus onderscheiden:
* Buurt
* Gemeente

Het gekozen ruimtelijk niveau wordt binnen Vesta MAIS aangeduid met PlanRegio. Hierbij is de Planregio buurt dus gebaseerd op het CBS-buurten bestand, waarbij Nederland wordt ingedeeld in ongeveer 13.000 buurten.

**Container Rapportage

Dit geeft de mogelijkheden voor rapportage weer. Het is mogelijk om de resultaten te laten zien voor verschillende institutionele niveaus in Nederland, dus gemeentes, buurten, Energieregio's of Nederland als geheel. In het geval gekozen wordt voor ‘gemeete’, dan worden de resultaten weergegeven voor alle gemeeten van Nederland. 
Daarnaast is het mogelijk om een additionele onderverdeling te kiezen, onderscheid makend naar bijvoorbeeld woningtype of bouwjaarklasse. Deze onderverdelingen kunnen worden gekozen door een cijfer te kiezen bij de parameter ‘WoningBestaandRapGroep’.
 
**Container Beleid, container EIA (investeringssubsidies)

In het Vesta MAIS model kan gerekend worden met investeringssubsidies voor verschillende onderdelen in de warmteketen. Hierbij kan het percentage van het investeringsbedrag opgegeven worden. Deze verschillende onderdelen in de keten zijn weergegeven met de volgende termen (enkele voorbeelden):
-	Rs_LokaleOpwekking: Een subsidie op gebouwgebonden installaties zoals zon-PV of een elektrische warmtepomp
-	Rs_Gebouwverbetering: Hierbij gaat het om een subsidie op de schilverbeteringen, zoals beschreven in het kopje “Energiebesparing”
-	Rs_Ongeriefsvergoeding: Binnen Vesta MAIS wordt een ongeriefsvergoeding meegenomen voor wanneer bewoners hun woning uit moeten vanwege een verbouwing. 
-	Rs_ProjectManagement: Daarnaast worden ook de project managements kosten meegenomen.
-	id: Inpandige distributie, hierbij gaat het om bijvoorbeeld de kosten voor het vervangen van de radiatoren door een LT-afgiftesysteem in een gebouw
-	wd: Wijkdistributie, de netten die aangelegd moeten worden in de wijk zelf
-	pt: Primair Tansport, de pijpleiding om de warmte te transporteren van de primaire warmtebron naar de desbetreffende wijk
-	WKO: De investeringskosten van het WKO systeem

Door middel van het aanpassen van de factor achter deze verschillende onderdelen is het mogelijk om het percentage investeringssubsidie te bepalen. Hierbij is 0.1 een investeringssubsidie van 10% van de investeringskosten voor het desbetreffende onderdeel.

Bovenaan is hier ook nog de instelling ‘R_SplitIncentiveFactor’ opgenomen. Dit is het aandeel van de vermeden kosten dat de eigenaar krijgt in het geval van een investering in energiebesparing of lokale opwekking. Om de investering terug te verdienen ontvangt de investeerder (de verhuurder) een gedeelte van de uitgespaarde energiekosten over de rest van de levensduur van de maatregel. Standaard staat dit op 80%, wat betekend dat 80% van de uitgespaarde energiekosten naar de verhuurder en 20% van de uitgespaarde energiekosten komen ten goede aan de huurder.
 
**Container EEA (Exploitatiesubsidies)

De exploitatiesubsidies zijn onderverdeeld in twee categorieën, namelijk de exploitatiekosten gerelateerd aan energiekosten en aan de totale jaarlijkse kosten (O&M + kapitaallasten). De opzet van een subsidie op de totale jaarlijkse kosten volgt dezelfde opzet als de investeringssubsidies. Het is dus mogelijk om een bepaalde subsidie te geven op de totale jaarlijkse kosten voor bepaalde actoren in de keten. De meeste van de actoren zijn hetzelfde als voor de investeringssubsidies.

Daarnaast is het mogelijk om een exploitatiesubsidie te introduceren die lijkt op de SDE+ subsidie. Hierbij gaat het dus om een subsidie op de hoeveelheid GJ geleverde duurzame energie. Hierbij kan er onderscheid worden gemaakt naar de verschillende gebiedsopties die warmte zouden kunnen leveren. De SDE subsidie voor WKO wordt opgegeven bij de parameter ‘SDE_WKO’, de SDE subsidie voor de overige gebiedsopties wordt bepaald in de parameter ‘SDE’ waarbij het dus mogelijk is om te variëren in de warmtebronnen. 

**Container 'RuimtelijkeVraag'

Onder de container RuimtelijkeVraag vind u de container Drager. In deze container kunt u de verwachtingen in de algemene vraag naar verschillende onderdelen van de energievraag binnen de gebouwde omgeving definiëren. Dus als er in het algemeen wordt verwacht dat de elektriciteitsvraag gerelateerd aan apparatuur nog gaat stijgen dan moet in onderstaand figuur de factor ‘ElektrischeApparatuur’ aangepast worden van 1.0 naar bijvoorbeeld 1.05. Hiermee zou de elektriciteitsvraag voor alle gebouwen stijgen met 5% ten opzichte van de originele getallen beschreven in het [[Energiekentallenbestand| C.5.3 Kengetallen]]. Hetzelfde zou gelden voor warmwatervraag, als in het algemeen wordt verwacht dat deze met 5% daalt dan moet de factor 1.0 voor ‘WarmWater’ aangepast worden naar 0.95. Op deze manier is het mogelijk om algemene trends in de energievraag binnen de gebouwde omgeving mee te nemen binnen Vesta MAIS.  
 
**Container 'Lokaal'

Binnen Vesta MAIS is het mogelijk om verschillende gebouwgebonden-installaties mee te nemen in de berekening. Hierbij is het nog niet mogelijk om deze mee te nemen op basis van een doorrekening van een businesscase, maar moet door de gebruiker worden opgegeven met welk percentage deze technologie ingroeit. Als bijvoorbeeld wordt verwacht dat 25% van de gebouwen een zon-PV installatie in het basisjaar, dan wordt bij ‘Zon-PV’ een factor van 0.25 opgegeven. Hetzelfde geldt voor de zonneboiler, Micro-WKK (mWK) en de hybride warmtepomp (hWP). Deze laatste factor kan nog niet worden meegenomen in het basisjaar, maar wel in de opvolgende zichtjaren (zie hiervoor Toekomst.dms)
 
**Container Verbeteringen (energiebesparing) 

Binnen Vesta MAIS zijn er twee manieren waarop energiebesparing meegenomen kan worden, namelijk door deze op te leggen of op basis van rentabiliteit. Daarnaast is het mogelijk om energiebesparing uit te zetten zodat gebouweigenaren geen maatregelen nemen. Om te begrijpen hoe energiebesparing meegenomen wordt, is het belangrijk om de gebruikte afkortingen te begrijpen die hiervoor gebruikt worden (zie figuur hieronder). Deze afkortingen zijn opgebouwd uit verschillende letters:
-	S: Dit geeft aan dat het om het Schillabel gaat
-	H: Huidig, dit geeft aan dat het om een gebouw gaat met een schillabel G, F of E
-	T: Tussenlabel, dit geeft aan dat het om een gebouw gaat met een schillabel D of C
-	B: Label B, dit geeft aan dat het om een gebouw gaat met een schillabel B
-	AP: Aplus, dit geeft aan dat het om een gebouw gaat met een schillabel Aplus
-	eWP: Elektrische WarmtePomp, een installatie die gebruik maakt van elektriciteit en de buitenlucht om zo het huis van warmte te voorzien
-	EWV: Elektrische WeerstandsVerwarming, een installatie die elektriciteit direct omzet in warmte om zo het huis van warmte te voorzien

Binnen Vesta MAIS wordt per gebouwobject naar de volgende schilovergang (met eventueel een extra installatie zoals een eWP):
-	S_H_T: Voor gebouwen met het label ‘Huidig’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Tussenlabel’ gebouw
-	S_H_B: Voor gebouwen met het label ‘Huidig’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Label B’ gebouw
-	S_H_AP: Voor gebouwen met het label ‘Huidig’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw
-	S_T_B: Voor gebouwen met het label ‘Tussenlabel’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘label B’ gebouw
-	S_T_AP: Voor gebouwen met het label ‘Tussenlabel’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw
-	S_B_AP: Voor gebouwen met het label ‘label B’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw
-	S_H_eWP: Voor gebouwen met het label ‘Huidig’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw met een elektrische warmtepomp
-	S_T_eWP: Voor gebouwen met het label ‘Tussenlabel’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw met een elektrische warmtepomp
-	S_B_eWP: Voor gebouwen met het label ‘Label B’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw met een elektrische warmtepomp
-	S_AP_eWP: Voor gebouwen met het label ‘Aplus’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw met een elektrische warmtepomp
-	S_H_EWV: Voor gebouwen met het label ‘Huidig’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw met een elektrische weerstandsverwarming installatie
-	S_T_EWV: Voor gebouwen met het label ‘Tussenlabel’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw met een elektrische weerstandsverwarming installatie
-	S_B_EWV: Voor gebouwen met het label ‘Label B’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw met een elektrische weerstandsverwarming installatie
-	S_AP_EWV: Voor gebouwen met het label ‘Aplus’ wordt de mogelijkheid meegenomen om over te gaan naar een ‘Aplus’ gebouw met een elektrische weerstandsverwarming installatie

Dit zijn de verschillende mogelijkheden voor energiebesparing die meegenomen worden binnen Vesta MAIS. Hierbij kunnen deze verschillende labels worden opgelegd of de beslissing kan worden genomen o.b.v. rentabiliteit. Essentieel hierin zijn de instellingen onderaan de figuur, ‘SpringMeestRendabel’ en ‘SpringMaatschappelijk’. Het belangrijk verschil tussen deze twee instellingen is het rentepercentage waar mee gerekend wordt, bij ‘SpringMaatschappelijk’ is dit 4% en bij ‘SpringMeestRendabel’ het ingestelde percentage voor de gebouweigenaar. Hoe deze instellingen verder doorwerken komt aan bod in onderdeel [[C.6.1 CalculationSchemes]].

**Container Kosten (kostenontwikkelingen en leercurves)

Binnen Vesta MAIS zijn er verschillende schuiven die de kosten en opbrengsten van Vesta MAIS beïnvloeden. In het figuur hieronder worden de belangrijkste schuiven weergegeven. In Vesta MAIS is voor elke kosteninschatting een maximum en een minimum opgenomen, de schuif ‘VerbeterMinMaxSchuif’ bepaald of wordt uitgegaan van de maximale of minimale kosteninschattingen. In de default situatie staat deze op 0.5 en wordt dus uitgegaan van de gemiddelde kosteninschatting. De kosteninschattingen zelf zitten ergens anders in het model, namelijk in de [[Container Kengetallen| C.5.3 Kengetallen]]. In deze container worden de kostenontwikkelingen middels leercurves gedefinieerd en ingelezen. Ook deze leercurves kunnen desgewenst worden aangepast.
Met de schuif ‘LeercurveMinMaxSchuif’ kan worden ingesteld of wordt uitgegaan van de optimistische of pessimistische leercurve. In de uitgangssituatie wordt van de gemiddelde leercurve uitgegaan. Daarnaast is het mogelijk om de leercurve in zijn geheel mee te nemen of niet, dit wordt aangegeven met de ‘LeercurveGebruikSchuif’. Tenslotte geeft de laatste schuif onder de container Kosten, de ‘IndividueleVerwarmingSchuif’,  aan welk percentage van de meergezinswoningen blokverwarming hebben. Dit heeft invloed op de businesscase van warmtenetten, omdat wanneer er blokverwarming aanwezig is de kosten voor de koppeling aan het warmtenet lager zijn.
 
**Container Voorkeuren, container Aanbodopties

In dit onderdeel worden de instellingen voor de warmtenetten beschreven. In het basis bestand, oftewel de instellingen voor het startjaar, zijn er nog geen collectieve aanbodopties om uit te kiezen. In het startjaar worden de gebouwde omgeving ingelezen maar wordt er nog niet gerekend aan en geïnvesteerd in verduurzaming van de gebouwde omgeving. Vanaf 2020, zie hiervoor het bestand Toekomst.dms alsook de sectie Toekomst (onder), is het wel mogelijk om verschillende gebiedsopties mee te nemen. Hier wordt ook uitgelegd hoe deze instellingen werken.
 
**Overige instellingen**

Dan zijn er nog enkele instellingen die niet duidelijk onder één noemer vallen en deze worden hier kort toegelicht. Het gaat hierbij om de MinderDanAndersFactor, de vaste warmteprijs en de groengasfactor.
Binnen Vesta MAIS wordt bij de berekening van de businesscase voor warmtenetten uitgegaan van het Niet-Minder-Dan-Anders (NMDA) principe. Hierbij wordt berekend wat de totale kosten voor een bepaald gebied zouden zijn wanneer deze op gas zouden blijven, de referentiecase. Vervolgens wordt er per warmtebron gekeken wat de kosten zijn voor dit gebied wanneer een warmtenet aangelegd zou worden. Met de MinderDanAndersFactor is het mogelijk om de situatie niet exact te vergelijken met de referentiecase (gas), maar met een bepaalde fractie van de kosten. Hierbij is het mogelijk om te kijken of een businesscase door te rekenen wanneer uitgegaan wordt van 90% van de kosten voor de referentiecase. In praktijk zou dit betekenen dat er gerekend wordt met een warmteprijs van 90% van de aardgasprijs. 

Daarnaast is het ook mogelijk om een vaste warmteprijs op te geven, hierbij wordt het NMDA-principe dan niet meer gehanteerd maar gerekend met een vaste warmteprijs. Hiervoor moet worden opgegeven dat er met een vaste warmteprijs gerekend wordt bij de instelling ‘IsVasteWarmtePrijs’, bij “true” wordt deze meegenomen en bij “False” niet. Daarbij moet de warmteprijs zelf ingesteld worden bij de instelling “VasteWarmtePrijs”.

De laatste instelling is de GroenGasFactor, deze factor geeft aan welk aandeel van het geleverde gas wordt geleverd door groen gas. Op dit moment wordt er binnen Vesta MAIS vanuit gegaan dat dit voor eenzelfde prijs gebeurd als gewoon aardgas. Er vindt dus niet een aparte berekening gemaakt voor de prijs van groen gas per m3 met een afweging per gebouweigenaar. De GroenGasFactor heeft daarom nu nog voornamelijk effect op de CO2-emissies gerelateerd aan gas. Het is natuurlijk wel mogelijk om deze in de toekomst aan te passen, zodat doorgerekend kan worden hoeveel CO2-emissies worden uitgestoten in bepaalde zichtjaren.

## De toekomstigeinstellingen

De toekomst instellingen vermelden de instellingen komend ná het startjaar van de doorrekening. Standaard zijn er twee rekenstappen die de instellingen van de toekomstige jaren (2020, 2030, 2040 en 2050) kunnen veranderen. De gebruiker kan ook zelf zelf meer van deze rekenstappen aanmaken om te variëren in de instellingen vanaf 2020, 2030, 2040 en 2050. Zie hiervoor ook de uitleg van de overervingsstructuur op [[deze pagina|D.1 Doorrekening van een run]].

Pad in de GUI: `/Invoer/DefaultInstellingen/Toekomst`

Pad op uw computer: `%ProjDataDir%\Runs\DefaultSettings\Toekomst.dms`

### Beschrijving van de instellingen

De toekomstige instellingen geven aan waar de modelleur wilt afwijken van de basisinstellingen zoals deze zijn opgesteld voor het startjaar. Hierbij geldt het principe dat wanneer er niks wordt opgegeven in Toekomst.dms er uit wordt gegaan van de instellingen in Basis.dms. Standaard zijn er twee aanpassingen ten opzichte van de basis instellingen gedefineerd, namelijk de instellingen voor energiebesparing en gebiedsopties. Het is mogelijk om per toekomstige zichtjaar te differentiëren in de toekomstige instellingen middels verschillende rekenstappen. De rekenstappen in toekomstige zichtjaren werken met een overervingsstructuur, deze wordt verder toegelicht in de [[runfile|D.1 Doorrekening van een run]].

Standaard wordt in Toekomst.dms energiebesparing toegepast wanneer dit rendabel is. Dit wordt ingesteld doordat de instelling “SpringMeestRendabel” op ‘True’ staat. Deze rentabiliteitsafweging wordt uitgevoerd voor alle besparingsopties waar ‘Always’ is ingevuld, dus wanneer er staat ‘Criteria/Always’ dan wordt deze overgang meegenomen in de rentabiliteitsafweging. De schilsprong wordt alleen gedaan wanneer deze rendabel is, waarbij het natuurlijk ook kan zijn dat er meerdere schilsprongen rendabel zijn. Hierbij wordt de meest rendabele optie voor de eigenaar dan geselecteerd. 

Daarnaast is het mogelijk om het aantal gebiedsopties in te stellen dat wordt meegenomen in het betreffende zichtjaar, waarbij het ook mogelijk is om te variëren in welke gebiedsopties worden meegenomen. Het minimum van de in te stellen gebiedsopties is 0 en het maximum is 8. Het gekozen aantal moet ook terugkomen in de opties hieronder, wanneer het ingestelde aantal 5 dan moeten eronder ook 5 gebiedsopties terugkomen. In deze opties geldt ook dat de volgorde hierin een belangrijke rol speelt. Dit bepaald namelijk de volgorde waarin de gebiedsopties worden meegenomen. Hierbij wordt per gebied eerst gekeken of optie 1 rendabel is, wanneer deze niet rendabel is dan wordt gekeken naar de rentabiliteit van optie 2 enz.. Hierdoor kan het zo zijn dat optie 2 misschien wel meer rendabel is dan optie 1, maar omdat optie 1 eerder in de rangorde staat wordt deze toegepast. De volgorde van de gebiedsopties is dus een belangrijke input voor Vesta MAIS. 


