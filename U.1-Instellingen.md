[[Onderdeel B.2|B.2 Invoer]] gaat in op de inputbestanden die worden gebruikt binnen Vesta. Dit zijn voornamelijk bestanden waarin omgevingsvariabelen zijn opgenomen voor Vesta, zoals de ruimtelijke ontwikkeling van de gebouwde omgeving of de prijzen van energiedragers. Deze gegevens zijn een belangrijke component binnen de verkenningen die kunnen worden uitgevoerd met Vesta. Andere belangrijke componenten binnen deze verkenningen zijn kostenontwikkelingen van technologieën of de ontwikkeling van beleid. Deze laatste twee componenten worden besproken in [[Onderdeel B.3|B.3 Instellingen]]. Binnen dit onderdeel worden eerst de instellingen binnen Vesta gerelateerd aan de verwachtingen omtrent beleid toegelicht, waarbij deze beleidsontwikkelingen worden beschreven in drie verschillende bestanden:

-	[[Runfile|B.3.1 Runfile]], deze heeft vaak een specifieke beschrijvende naam die het scenario beschrijft
-	[[UserInput1|B.3.2 UserInput1]]
-	[[UserInput4|B.3.3 UserInput4]]

Deze bestanden staan in de volgende map: Vesta/PD/Runs

Gezamenlijk beschrijven deze drie bestanden de instellingen voor beleid tot 2050. Hierbij is de [[Runfile|B.3.1 Runfile]], het aansturende bestand waarin de instellingen voor de verschillende zichtjaren worden aangeroepen. Daarnaast worden hier ook omgevingsbestanden ingesteld zoals [[energieprijzen|B.2.1 Energieprijzen]] of de [[ruimtelijke ontwikkeling van de gebouwde omgeving|B.2.5 Ruimtelijke ontwikkeling bebouwing]]. De instellingen per zichtjaar worden opgegeven in de verschillende UserInput-files. De instellingen voor 2010 zin opgenomen in [[UserInput1|B.3.2 UserInput1]], waarbij deze instellingen de basis vormen voor de overige zichtjaren. Binnen Vesta wordt namelijk voor deze instellingen uitgegaan van het overervingsprincipe, wat inhoudt dat de instellingen voor andere zichtjaren hetzelfde zijn als voor UserInput1 tenzij anders wordt aangegeven in een ander UserInput-bestand. Binnen de referentie-run (Run4Combi_2016_Referentie) wordt voor 2020 aangegeven dat hier afwijkende instellingen gelden, welke zijn opgenomen in [[UserInput4|B.3.3 UserInput4]]. Dit bestand beschrijft alleen de afwijkende instellingen ten opzichte van de instellingen in [[UserInput1|B.3.2 UserInput1]], in dit geval voor energiebesparing en de gebiedsopties. Het is natuurlijk ook mogelijk om de instellingen voor 2030 aan te passen, waarvoor dan een nieuw bestand ‘UserInput5’ kan worden gemaakt met de gewenste instellingen. Dit wordt verder beschreven in [[B.4 Run samenstelling]]. 

Het andere belangrijke component binnen de verkenningen met Vesta zijn de verschillende parameters die worden ingesteld. Hierbij gaat het bijvoorbeeld om de investeringskosten van een elektrische warmtepomp of de verschillende kostencomponenten gerelateerd aan infrastructuur. De meest van dergelijke parameters zijn opgenomen in de volgende bestanden:
-	[[BronData|B.3.4 BronData]]
-	[[Infraparams|B.3.5 InfraParams]]
-	[[ScenarioSpecs|B.3.6 ScenarioSpecs]]
-	[[KostenBatenSchema|B.3.7 KostenBatenSchema]]
-	[[VestaRun|B.3.8 VestaRun]]

Deze bestanden bevatten zowel parameters als de rekenregels waarin wordt gebruik gemaakt van deze parameters, deze bestanden zijn dus onderdeel van de Vesta code zelf. Deze Vesta code wordt hierna de Vesta-config genoemd, waarbij met de Vesta-config de samenstelling van de code wordt bedoeld zonder de Runfiles en de UserInput-files. Een overeenkomst is wel dat alle files met Vesta code zijn opgeslagen in .dms-bestanden, bestanden die specifiek zijn bedoeld voor de GeoDMS. Hierbij maken we op dit moment gebruik van [[Crimson Editor|C.4 Crimson Editor]] om de bestanden aan te passen. 

De bestanden met parameters in de Vesta-config staan in verschillende bestanden, op verschillende locaties. Zo staan de bestanden [[BronData|B.3.4 BronData]], [[Infraparams|B.3.5 InfraParams]] en [[ScenarioSpecs|B.3.6 ScenarioSpecs]] op de volgende locatie:

Vesta/PD/model/stam

En staan de bestanden [[KostenBatenSchema|B.3.7 KostenBatenSchema]] en [[VestaRun|B.3.8 VestaRun]] in de volgende map:

Vesta/PD/model/stam/CalculationSchemes

Deze verschillende bestanden worden verder beschreven in [[Onderdeel B.3|B.3 Instellingen]]. Een overzicht van het grootste deel van de parameters binnen Vesta is te vinden in het volgende bestand: [Parameteroverzicht](https://github.com/RuudvandenWijngaart/VestaDV/blob/master/Runs/20180629_Documentatie_Parameters_Invoerbestanden_RunInstellingen_GitHub.xlsx).
