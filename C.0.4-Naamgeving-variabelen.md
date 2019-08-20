Deze pagina geeft een overzicht van afkortingen en terminologie die veelvuldig terugkomt om variabelen te duiden in de code van het model. Deze pagina is bedoeld als naslagwerk.

*Nota bene: Het overzicht is op dit moment nog niet volledig en daarom nog in ontwikkeling.*

## Algemeen
* Ki_: incidentele uitgave
* Kj_: jaarlijkse uitgave.
* O: opbrengsten
* P: Vermogen
* V: energievraag (in Gj, kWh of m^3 gas)
* R: ratio
* L: lengte
* E: eigenaar
* D: deelnemer
* SF: schalingsfactor
* _i: initieel
* m: maatschappelijk
* _tr: transport (gas/electriciteit)
* _di: distributie (gas/electriciteit)
* R_: relatieve fractie
* Rj_: groeifactor (eenheid is yr^-1)
* Rs_: ratio subsidie
* _lo: lokale opwekking
* PR: planregio
* ASW: aansluitwaarde
* GTF: gelijktijdigheidsfactor
* T: Temperatuur

## Kostensoorten
* _adm: administratiekosten
* _oh: onderhoudskosten
* _pm: projectmanagement
* _ov: ongeriefsvergoeding
* _hv: huurverlaging


## Kostenplaatsen
* _lv_: leverancier
* _id_: inpandige distributie 
* _wd_: wijk distributie
* _pt_: primair transport
* _gv_: gebouwverbetering
* _ow_: opwekking energieproducenten

## suffixen ter eenheidsaanduiding van kentallen
* _len: gegeven per lengte
* _opp: gegeven per oppervlakte-eenheid (bijvoorbeeld functionele vraag of investeringskosten), gerelateerde eenheid: per m2
* _asl: gegeven per aansluiting (bijvoorbeeld functionele vraag of investeringskosten), gerelateerde eenheid: per aansluiting, unit Woning wordt merendeels vervangen door unit Aansluiting.
* _p: gegeven per capaciteits-eenheid (bijvoorbeeld investeringskosten voor een eEP), gerelateerde eenheid: per kW of per MW
* _msr: gegeven per MiddenSpanningsRuimte

## Bebouwingscomponenten:
* BC: bebouwings component
* _w : woningen
* _bw : bestaande woningen
* _nw : nieuwe woningen
* _w : woningen
* _bu : bestaande utiliteit
* _nu : nieuwe utiliteit
* _t: glastuinbouw
* _bt : bestaande glastuinbouw
* _nt : nieuwe glastuinbouw

## Opwekking:
* Zon_PV : zonnepanelen
* mWKK : micro warmte kracht koppeling
* EWV: elektrische weerstandsverwarming
* eWP: elektrische warmtepomp
* hWP: hybride warmtepomp
* COP: coefficient of performance

## Energiedragers
* _g: gas
* _e: elektricteit

## Financieel
* Ki_: incidentele uitgave, tbv een eenmalige of periodieke (>10 jaar) investering, grootschalig onderhoud, of verwijdering.
* Kji_: annualisering investering tegen rentevoet actor
* Kmi_: annualisering investering tegen maatschappelijk rendement
* Kj_: jaarlijkse kosten
* Kj_xx_oh: jaarlijkse kosten onderhoud tbv xx
* Kj_xx_adm: jaarlijkse administratiekosten tbv xx
* _excl: exclusief BTW
* _incl: inclusief BTW
* O_net: netto opbrengsten
* NCW: netto contante waarde
* EIA: energie investerings aftrek
* EEA: energie exploitatie aftrek

## Energielabels en sprongen:
* A..G: Label A..G
* AP: A+
* H: Huidig
* T: Tussenlabel
* EWV: A+ met Elektrische Weerstandsverwarming
* BeWV: label B met elektrische WarmtePomp
* AeWV: A+ met elektrische WarmtePomp
* S_x_y: Labelsprong van x naar y.

## Emissies
* CO2: koolstofdioxide
* NOx: stikstofoxiden
* SO2: zwaveldioxide
* VOS: vluchtige organische stoffen 
* TS:  totaalstof, een combinatie van verschillende vormen van fijnstof (voornamelijk PM 2.5 en PM 10).

## Warmtenetten
* WOS: Warmteoverdrachtstation

## Eenheden
* MU: modelunit
* JU: jointunit

## Leercurves
* Cx: Curve x

## Obsolete
* _a -> _adm
* _vast -> _asl
* _var -> _opp of _p
* _won -> _w
* _util -> _u
* _gltb -> _t

## PlanRegio
De in Vesta onderscheiden clustering tbv. toewijzing van de meeste gebiedsopties. Default is PlanRegio gedefinieerd als  CBS buurten. PlanRegio is ook in te stellen op: PC4, 2km blok en 500m blok.