In de geavanceerde analyse III gaan we zelf gebouwopties aanpassen en aanmaken in de vorm van ‘arrangementen’. Deze gebouwopties kunnen bestaand uit een arrangement van isolatiesprongen en gebouwinstallaties. Vervolgens kan de gebruiker een zelfgemaakte gebouwoptie doorrekenen. Meer informatie over gebouwopties vind je in onderdeel [[C.6.4 DefaultInstellingen]].
Probeer aan de hand van de opdracht eerst zelf opzoek te gaan naar de oplossing, met hulp van de Wiki. Indien hulp nodig is kan je kijken naar het onderdeel: Stappenplan. Hier wordt per stap uitgelegd welke handelingen verricht moeten worden. Ook kan dit stappenplan gebruikt worden om te controleren of je de opdracht juist hebt uitgevoerd.

## Opdracht
- Verander de eigenschappen van een bestaande gebouwoptie: verhoog de ruimte verwarming Seasonal Performance Factor van de hybride warmtepomp voor woningen met label A met 10% (zowel de piek- als de basisbelasting).
- Verander de kosten van een installatie: verhoog de investeringskosten van de HR-ketel voor zowel woningen als utiliteit met 20% 
- Maak zelf een nieuwe gebouwoptie aan: een elektrische lucht warmtepomp voor woningen met energielabel C. Hierbij kan je aannamen dat de eigenschappen van deze combinatie hetzelfde zijn als bij woningen met energielabel B. Zorg dat deze nieuwe gebouwoptie wordt meegenomen in de rentabiliteitafweging van het model voor bestaande woningen.
## Stappenplan

### Veranderen eigenschappen
1. Ga naar `%ProDir%\installaties\GebouwOptie.csv`. Hier zie je dat op regel 11 al een gebouwoptie is gedefinieerd voor woningen met een hybride warmtepomp en energielabel A. We zien dat de eigenschappen voor deze gebouwoptie ten aanzien van de ruimte verwarming basis- en piekbelasting (kolom E en F) worden ingelezen middels de installatie ‘BasisHWP_w’. Hier dient niets aangepast te worden.
2. Ga vervolgens naar `%ProDir%\ installaties \performance.csv`. Op regel 41 worden de eigenschappen ingelezen voor de ‘BasisHWP_w’ met schillabel A. Verhoog de waarden in kolom H en I met 10%.

### Veranderen kosten
1. Ga naar `%ProDir%\installaties\GebouwOptie.csv`. Hier zie je dat verschillende gebouwopties gebruik maakt van eenzelfde ‘HR’ installatie. Hier dient niets aangepast te worden. 
2. Ga vervolgens naar `%ProDir%\ installaties \Installatie.csv`. Op regel 6 worden de kosten voor de ‘HR’ installatie gedefinieerd. Deze kosten zullen ingelezen worden door de verschillende gebouwopties. De Investeringskosten (Ki) bestaan uit een vast component (kosten per woningen of per utiliteit) en een variabel component (kosten per oppervlakte woningen en utiliteit). Woningen hebben standaard enkel een vaste kostencomponent en utiliteit een variabel kostencomponent. Verhoog deze kostencomponenten met 10%.
### Aanmaken gebouwoptie
1. Ga naar `%ProDir%\installaties\GebouwOptie.csv`. Kopieer regel 8 (betreft een luchtwarmtepomp voor woningen met schillabel B), deze gebruiken we als basis voor een nieuwe gebouwoptie. Plak deze regel in het bestand. Verander vervolgens de naam en het label (bijv. LeWP_zK_C, kolom A en C). Verander tot slot het doellabel naar C (kolom D).
2. De installatie in de gemaakte gebouwoptie omvat een  ‘eWP_lw’. Deze installatie is al opgenomen in `%ProDir%\ installaties \Installatie.csv` (waarbij de investeringskosten zijn gedefinieerd). Dit betekent dat we geen nieuwe installatie hoeven toe te voegen in dit bestand.
3. Ga vervolgens naar `%ProDir%\ installaties \performance.csv`. Controleer of er eigenschappen zijn gedefinieerd voor de installatie ‘eWP_lw’ in combinatie met energielabel C (zoals vastgesteld in de nieuwe gebouwoptie). Deze combinatie is standaard al aangemaakt op regel 50. _Mocht de gebruiker een gebouwoptie aanmaken waarvan niet de eigenschappen zijn gedefinieerd, dan moet de gebruiker in dit bestand zelf de eigenschappen definiëren die horen bij de combinatie van de installatie en het energielabel._
4. Navigeer naar `%ProDir%\ Runs\DefaultSettings\Rekenstap.dms` en open het bestand met de Crimson editor . Voeg de nieuwe gebouwoptie toe in de rentabiliteitsafweging onder de container gebouwoptie/BestaandeWoningen door het label van de gebouwoptie op te nemen in de lijst met `Criteria/NoAlloc`. Zie het figuur hieronder:

[[images/gebouwoptie_rekenstap.jpg]]







