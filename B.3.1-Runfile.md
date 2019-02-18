Dit is het aansturende bestand van een doorrekening, waarbij het bestand is opgedeeld in drie onderdelen:
-	Inputfiles: Hierbij gaat het om het aanroepen van bepaalde omgevingsvariabelen, zoals de energieprijzen of de ruimtelijke ontwikkeling
-	De [[Gebruikerschil Parameters|E.1 Gebruikerschil Parameters]]: Dit zijn de enige parameters die niet in de Vesta-config staan. 
-	De aan te roepen bestanden voor de verschillende zichtjaren

Om de Runfile verder te beschrijven wordt uitgegaan van de Runfile ‘Run4Combi_2016_Referentie’, de referentierun binnen Vesta. In het runbestand worden eerst enkele bestand aangeroepen, waarbij van regel 44 t/m 46 de Vesta-config wordt aangeroepen (stam.dms). Hierna worden de verschillende UserInput-files aangeroepen die worden gebruikt om de beleidsinstellingen voor de zichtjaren te beschrijven. Voor de referentierun zijn dit de bestanden [[UserInput1|B.3.2 UserInput1]] en  [[UserInput4|B.3.3 UserInput4]]. 

Het volgende bestand dat wordt aangeroepen is het [[Energieprijzenbestand|B.2.1 Energieprijzen]], waarbij alleen de basisnaam wordt opgegeven. Er is niet één energieprijzenbestand, maar dit is een verzameling van vier csv-bestanden (Gas, Elek, OverigeKosten en TypeInfo). Deze hebben allemaal dezelfde basisnaam, met alleen een andere uitgang (bijvoorbeeld _Gas). Binnen de Runfile hoeft alleen deze basisnaam opgegeven te worden. Het tweede bestand dat wordt ingelezen is de folder waarin de ruimtelijke ontwikkeling voor de desbetreffende run is opgenomen. 

Na het inlezen van deze bestanden is het mogelijk om enkele parameters in te stellen, deze worden de [[Gebruikerschil Parameters|E.1 Gebruikerschil Parameters]] genoemd. Deze parameters kunnen makkelijker gevarieerd worden per doorrekening, waarbij de reden hiervoor verder wordt toegelicht  in [[B.4 Run samenstelling]]. 

De laatste instellingen in de Runfile betreft de te gebruiken bestanden voor de instellingen in de verschillende zichtjaren. Voor de referentierun worden de volgende instellingen gehanteerd:
 
[[images/UserInput1_Instelling voor aangeroepen bestanden per zichtjaar.jpg]] 

Dit houdt in dat de instellingen voor de beleidsinstellingen voor 2010 worden ingelezen uit [[UserInput1|B.3.2 UserInput1]] en voor 2020 uit [[UserInput4|B.3.3 UserInput4]]. De instellingen staan dus niet in de Runfile zelf, maar de Runfile roept de juiste bestanden aan voor de desbetreffende doorrekening. Hierbij wordt in bovenstaand voorbeeld de instellingen voor 2030 overgenomen uit 2020, voor 2040 de instellingen uit 2030 en voor 2050 de instellingen voor 2040. Deze zijn dus allemaal hetzelfde in het geval van deze doorrekening. Natuurlijk is het mogelijk om hiervoor nieuwe ‘UserInput’ bestanden aan te maken met andere instellingen. Als laatste wordt nu redelijk vastgehouden aan de term ‘UserInput’, maar de gebruiker kan deze bestanden natuurlijk ook een andere naam geven dan ‘UserInput’. 
