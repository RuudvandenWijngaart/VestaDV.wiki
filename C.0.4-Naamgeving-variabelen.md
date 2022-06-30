Deze pagina geeft een overzicht van afkortingen en terminologie die veelvuldig terugkomt om variabelen te duiden in de code van het model. Deze pagina is bedoeld als naslagwerk. Let op, combinaties van verschillende afkorting zijn mogelijk; zoals bijv. Kj_ow_adm, jaarlijkse kosten voor admistratie bij energieopwekking.

## Algemeen
* K: kosten
* O: opbrengsten
* P: vermogen
* V: energievraag (in Gj, kWh of m^3 gas)
* R: ratio
* L: lengte
* _i: incidenteel
* _j: jaarlijks
* m: maatschappelijk
* _g: gas
* _e: elektricteit
* _tr(ans): transport (gas/electriciteit)
* _di(str): distributie (gas/electriciteit)
* R_: relatieve fractie
* Rj_: groeifactor (eenheid is yr^-1)
* Rs_: ratio subsidie
* ASW: aansluitwaarde
* GTF: gelijktijdigheidsfactor
* T: Temperatuur

### Eenheidsaanduiding van kentallen
* _len: gegeven per lengte
* _opp: gegeven per oppervlakte-eenheid (bijvoorbeeld functionele vraag of investeringskosten), gerelateerde eenheid: per m2
* _asl: gegeven per aansluiting (bijvoorbeeld functionele vraag of investeringskosten), gerelateerde eenheid: per aansluiting, unit Woning wordt merendeels vervangen door unit Aansluiting.
* _p: gegeven per capaciteits-eenheid (bijvoorbeeld investeringskosten voor een eEP), gerelateerde eenheid: per kW of per MW

## Kosten en opbrengsten
### Typelogie
* K: kosten
   * Ki_: incidentele kosten
   * Kj_: jaarlijkse kosten (annualisering)
   * Km_: maatschappelijke kosten
   * Kw_: eindgebruikers kosten
* O: opbrengsten
   * Oi_: incidentele opbrengsten
   * Oj_: jaarlijkse opbrengsten (annualisering)
   * Om_: maatschappelijke opbrengsten
   * Ow_: eindgebruikers opbrengsten

### Soorten
* _adm: administratiekosten
* _oh: onderhoudskosten
* _pm: projectmanagement
* _ov: ongeriefsvergoeding
* _hv: huurverlaging
* _gv_: gebouwverbetering
* PA_: periodieke aansluitvergoeding
* _infra: infrastructuurkosten LD-/LS-net elektriciteit/gas
* _verzw: verzwaren infrastructuur LD-/LS-net elektriciteit/gas
* _verzw: verwijderen infrastructuur LD-/LS-net elektriciteit/gas
* _gas: (duurzame)gaskosten
* _elek: (duurzame) elektriciteitskosten
* _SDE: stimulering duurzame energieproductie

* _excl: exclusief BTW
* _incl: inclusief BTW
* NCW: netto contante waarde

### Plaatsen in energieketen
* _lv_: leverancier
* _id_: inpandige distributie 
* _wd_: wijk distributie
* _pt_: primair transport
* _ge_: gebouweigenaar
* _ow_: opwekking energieproducenten
* _lo_: lokale opwekking

## Gebouwen
### Bebouwingscomponent aanduiding:
* BC: bebouwings component
* _w : woningen
* _bw : bestaande woningen
* _nw : nieuwe woningen
* _u : utiliteit
* _bu : bestaande utiliteit
* _nu : nieuwe utiliteit
* _uK: utiliteit klein
* _uG: utiliteit groot
* _t: glastuinbouw
* _bt : bestaande glastuinbouw
* _nt : nieuwe glastuinbouw
* _l: laagbouw
* _h: hoogbouw

### TODO
*woniningen_bag.csv
* R_dakopp: aandeel dakoppervlak dat gebruikt kan worden voor energieopwek
* R_stapel: gemiddeld aantal bouwlagen pe bouwtype

## Warmtetechnieken
### Gebouw installaties
* Zon_PV : zonnepanelen
* Zon_V: zonneboiler
* HR: Hoogrendementsketel
* mWKK : micro warmte kracht koppeling
* EWV: elektrische weerstandsverwarming
* eWP_lw: Lucht-water warmtepomp
* eWP_ww: Water-water warmtepomp
* eWP_bw: Bodem-water warmtepomp 
* hWP: hybride warmtepomp
* MTAS: middentemperatuurwarmte afgifte systeem
* LTAS: lagetemperatuurwarmte afgifte systeem

### Warmtenetten
* WOS: warmteoverdrachtstation
* OS: onderstation
* wpColl: collectieve warmtepomp
* buffer: seizoensbuffer

### Eigenschappen
* RVb: ruimteverwarming basislast
* RVp: ruimteverwarming pieklast
* TWb: tapwaterverwarming basislast
* TWp: tapwaterverwarming pieklast
* Kb: koude basislast
* Kp: koude pieklast
* P_vol: volume factor basislast
* P_cap: capaciteitsfactor basislast
* SPF_b: seasonal performance factor basislast
* SPF_p: seasonal performance factor pieklast
* eEffect_vol: additionele volumevraag elektriciteit als hulpenergie
* eEffect_cap: additionele capaciteitsvraag elektriciteit als hulpenergie
* COP: coefficient of performance

### Installatie specifieke kostencomponenten
* _asl_: vaste kosten per aansluiting
* _cap_: variabele kosten per vermogen (kW)
* _opp_: variabele kosten per oppervlark (m2)
* _min: minimale kosten inschatting
* _max: maximale kosten inschatting
* R_OH: ratio onderhoudskosten (ten opzichte van investeringskosten)
* R_Adm: ratio administratiekosten (ten opzichte van investeringskosten)
* AT30: ratio afschrijvingstermijn 30 jaar (ten behoeve van annualisering)
* AT20: ratio afschrijvingstermijn 20 jaar (ten behoeve van annualisering)

## Energieprijzen
### Actoren
* KG_: Kleingebruiker
* KMG_: Klein-Middelgroot gebruiker
* MMG_: Midden-Middelgroot gebruiker
* GG_: Grootgebruiker
* GLAST_: Glastuinbouw

### Kostenpost
Energiekostenposten worden in het model gevoerd met de eenheid EUR/kWh.
* _PC_COM_EXCL_CO2: Commodity prijs excl. CO2
* _PC_CO2: CO2-kosten per kWh energie (` = P_CO2_KWH`)
* _PC_DIS: Distributiekosten
* _PC_TRANS: Transmissiekosten
* _PC_NET: Totale net kosten (` = _PC_DIS + _PC_TRANS`)
* _PC_SDE: SDE-heffing
* _PC_BEL: Energiebelasting
* _PC_BTW: Belasting toegevoegde waarde (` = (_PC_COM_EXCL_CO2 + _PC_CO2 + _PC_NET + _PC_SDE +_PC_BEL) * 0.21`)
* _P: Totale energieprijs (` = _PC_COM_EXCL_CO2 + _PC_CO2 + _PC_NET + _PC_SDE +_PC_BEL_ + PC_BTW`)

### CO2 calculatie
* P_CO2: CO2-prijs
* RAT_CO2_KWH: CO2-uitsoot per kWh energie
* P_CO2_KWH: CO2-kosten per kWh energie

## Emissies
* CO2: koolstofdioxide
* NOx: stikstofoxiden
* SO2: zwaveldioxide
* VOS: vluchtige organische stoffen 
* TS:  totaalstof, een combinatie van verschillende vormen van fijnstof (voornamelijk PM 2.5 en PM 10)