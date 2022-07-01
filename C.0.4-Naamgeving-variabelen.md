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

### Gebouweigenschappen
* type_str: variabele naam voor aanduiding bouwtype, bijvoorbeeld 2-onder-1-kap woning
* bouwjaar_str: variabele naam voor aanduiding bouwjaar, bijvoorbeeld 1975-1991
* defaultlabel: verwacht energielabel bij combinatie van type bebouwing en het bouwjaar
* Vrv_[label]: warmtevraag voor ruimteverwarming onder een bepaald schillabel (bijv. schillabel C)
* Vvent_: ventilatievraag
* Vww_: warmtevraag voor warmwater (tapwater)
* Ve_: elektriciteitsvraag voor elektrische apparatuur
* Vk_: koudevraag
* _asl: vaste warmtevraagcomponent per aansluiting
* _opp: variabele warmtevraagcomponent per vloeroppervlak
* R_dakopp: aandeel dakoppervlak dat gebruikt kan worden voor energieopwek
* R_stapel: gemiddeld aantal bouwlagen per bouwtype

### Gebouwspecifieke kostencomponenten
* Ki_S[labelX][labelY]: investeringskosten voor schillabelsprong van label X naar label Y. Bijvoorbeeld Ki_SGC presenteert de investeringskosten voor een sprong van schillabel G naar C.
* _max_: maximale kosteninschatting
* _min_: minimale kosteninschatting
* _asl: vaste kosten per aansluiting
* _opp: variabele kosten per vloeroppervlak

## Warmtetechnieken
### Gebouw installaties
* Zon_PV : zonnepanelen
* Zon_V: zonneboiler
* HR: googrendementsketel
* mWKK : micro warmte kracht koppeling
* EWV: elektrische weerstandsverwarming
* eWP_lw: lucht-water warmtepomp
* eWP_ww: water-water warmtepomp
* eWP_bw: bodem-water warmtepomp 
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

### Installatiespecifieke kostencomponenten
* _asl_: vaste kosten per aansluiting
* _cap_: variabele kosten per vermogen (kW)
* _opp_: variabele kosten per oppervlak (m2)
* _min: minimale kosten inschatting
* _max: maximale kosten inschatting
* R_OH: ratio onderhoudskosten (ten opzichte van investeringskosten)
* R_Adm: ratio administratiekosten (ten opzichte van investeringskosten)
* AT30: ratio afschrijvingstermijn 30 jaar (ten behoeve van annualisering)
* AT20: ratio afschrijvingstermijn 20 jaar (ten behoeve van annualisering)

## Energieprijzen
### Actoren
* KG_: kleingebruiker
* KMG_: klein-Middelgroot gebruiker
* MMG_: midden-Middelgroot gebruiker
* GG_: grootgebruiker
* GLAST_: glastuinbouw

### Kostenpost
Energiekostenposten worden in het model gevoerd met de eenheid EUR/kWh.
* _PC_COM_EXCL_CO2: commodity prijs excl. CO2
* _PC_CO2: CO2-kosten per kWh energie (` = P_CO2_KWH`)
* _PC_DIS: distributienetkosten
* _PC_TRANS: transmissienetkosten
* _PC_NET: totale net kosten (` = _PC_DIS + _PC_TRANS`)
* _PC_SDE: SDE-heffing
* _PC_BEL: energiebelasting
* _PC_BTW: belasting toegevoegde waarde (` = (_PC_COM_EXCL_CO2 + _PC_CO2 + _PC_NET + _PC_SDE +_PC_BEL) * 0.21`)
* _P: totale energieprijs (` = _PC_COM_EXCL_CO2 + _PC_CO2 + _PC_NET + _PC_SDE +_PC_BEL_ + PC_BTW`)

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