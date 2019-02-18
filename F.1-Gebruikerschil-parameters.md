Gebruikerschil parameters zijn model parameters die gedefinieerd worden in de in te lezen run script file zelf (en niet in een door verschillende run files geincludeerde model component scripts).

Alle Gebruikerschil parameters zijn te vinden in de `container Parameters`. Eventueel kunnen in geincludeerde script files gedefineerde parameters of constanten ook vervangen worden door een verwijzing naar een hier toe te voegen schil parameter.

	container Parameters : using = Vesta/Units
	{
		// parameter: prijzenbron
		//
		// moet verwijzen naar een geldige .csv quartet  in %projdir%/data
		// dwz: *_Elek.csv, *_Gas.csv, *_OverigeKosten.csv, *_TypeInfo.csv
		//
		// vooalsnog beschikbaar:
		// - 20160528_Vesta_energieprijzen_WLO_hoog
		// - 20160528_Vesta_energieprijzen_WLO_hoog_Verhoging50cent
		// - 20160528_Vesta_energieprijzen_WLO_laag

		parameter<string> prijzenbron := '20160528_Vesta_energieprijzen_WLO_hoog'; 
		
		// parameter: WloScenarioFolder
		//
		// moet verwijzen naar een folder met nieuwbouw en sloop projecties t/m 2050
		//
		// vooalsnog beschikbaar: van 2 WLO scenario's afgeleide resultaten, te weten
		// - %SourceDataDir%/Vesta/WLO2Energy/Run1/_NotBBGa_loc_/hoog_concentratie_231115
		// - %SourceDataDir%/Vesta/WLO2Energy/Run1/_NotBBGa_loc_/laag_spreiding_231115
		
		parameter<String> WloScenarioFolder := '%SourceDataDir%/Vesta/WLO2Energy/Run1/_NotBBGa_loc_/hoog_concentratie_231115';
		container Bijstook
		{
			container vermogensaandelen {
				parameter<Float64> Hulpketel := 0.85; // capaciteit hulpketels per eenheid piekvraag
				parameter<Float64> Hoofdbron := 0.30; // capaciteit PrimairNet per eenheid piekvraag
			}
		}
		container Discontovoeten {
			parameter<Percent_yr> DiscontoVoet_mr  := 4.0 [Percent_yr], Descr = "Maatschappelijke discontovoet";
			parameter<Percent_yr> DiscontoVoet_ow  := 6.0 [Percent_yr], Descr = "Discontovoet voor opwekking door energieproducenten; kan per aanbod-technologie worden overruled";
			parameter<Percent_yr> DiscontoVoet_wd  := 6.0 [Percent_yr], Descr = "Discontovoet voor wijkdistributeurs";
			parameter<Percent_yr> DiscontoVoet_pt  := 6.0 [Percent_yr], Descr = "Discontovoet voor primaire transporteurs";
			parameter<Percent_yr> DiscontoVoet_id  := 6.0 [Percent_yr], Descr = "Discontovoet voor inpandige distributeurs";
			parameter<Percent_yr> DiscontoVoet_ebw := 5.5 [Percent_yr], Descr = "Discontovoet voor eigenaars van bestaande woningen";
			parameter<Percent_yr> DiscontoVoet_enw := 5.5 [Percent_yr], Descr = "Discontovoet voor eigenaars van nieuwe woningen";
			parameter<Percent_yr> DiscontoVoet_ebu := 8.0 [Percent_yr], Descr = "Discontovoet voor eigenaars van bestaande utiliteiten";
			parameter<Percent_yr> DiscontoVoet_enu := 8.0 [Percent_yr], Descr = "Discontovoet voor eigenaars van nieuwe utiliteiten";
			parameter<Percent_yr> DiscontoVoet_ebt := 8.0 [Percent_yr], Descr = "Discontovoet voor eigenaars van bestaande gtb";
			parameter<Percent_yr> DiscontoVoet_ent := 8.0 [Percent_yr], Descr = "Discontovoet voor eigenaars van nieuwe gtb";
		}
		container NMDA_Prijzen {
			parameter<Percent> CPI_2013_08_31 := 115.39[Percent];
			parameter<Percent> CPI_2010       := 106.72[Percent];
			
			container Aansluitbijdrage
			{
				parameter<EUR_aansl> Maximum2014 := 753.53[EUR_aansl]; // excl BTW in EURO's van 31-08-2013
				parameter<EUR_aansl> Maximum2016 := 795.83[EUR_aansl]; // excl BTW in EURO's van 31-08-2015.
				parameter<EUR_aansl> Maximum2010 := Maximum2014 * CPI_2010 / CPI_2013_08_31;
			}
			container Vastrecht
			{
				parameter<EUR_Yr_Aansl> Maximum2014 := 209.92[EUR_Yr_Aansl]; // excl BTW in EURO's van 31-08-2013.
				parameter<EUR_Yr_Aansl> Maximum2016 := 228.21[EUR_Yr_Aansl]; // excl BTW in EURO's van 31-08-2015.
				parameter<EUR_Yr_Aansl> Maximum2010 := Maximum2014 * CPI_2010 / CPI_2013_08_31;
			}
		}
		container CollectieveOpwekking {
			container Woning_bestaand {
				attribute<Ratio> Deelname(Classifications/WoningtypeGeoHoogte ):= const(1[Units/Ratio],Classifications/WoningtypeGeoHoogte); // fractie deelnemers
			}
			container Woning_nieuw {
				attribute<Ratio> Deelname(Classifications/woningtype2006):= const(1[Units/Ratio],Classifications/woningtype2006); // fractie deelnemers
			}
			container Utiliteit_bestaand {
				attribute<Ratio> Deelname(Classifications/utiliteitBAG):= const(1[Units/Ratio],Classifications/utiliteitBAG); // fractie deelnemers
			}
			container Utiliteit_nieuw {
				attribute<Ratio> Deelname(Classifications/UitlegUtil):= const(1[Units/Ratio],Classifications/UitlegUtil); // fractie deelnemers
			}
			container Glastuinbouw_bestaand {
				attribute<Ratio> Deelname(Classifications/GLTB):= const(1.0, Classifications/GLTB);
			}
			container Glastuinbouw_nieuw {
				attribute<Ratio> Deelname(Classifications/GLTB):= const(1.0, Classifications/GLTB);
			}
		}
		container LokaleOpwekking {
			//Descr = "Hoeveelheid beschikbaar dakoppervlak voor de aanleg van PV-panelen";
			unit<Float64> m2_Dak       := m2 / (nrWoningen / Bouwlaag);
			
			container Woning_bestaand {
				parameter<KWh_Yr_m2> Zon_PV_opbrengst  := 150[KWh_Yr_m2];
				attribute<m2_Dak> Zon_PV_dakopp            (Classifications/WoningtypeGeoHoogte ) := const(30[m2_Dak],Classifications/WoningtypeGeoHoogte);
				attribute<m2_woning > ZonneBoiler_Oppervlak(Classifications/WoningtypeGeoHoogte ) := const(3.0[m2_woning],Classifications/WoningtypeGeoHoogte);
			}
			container Woning_nieuw {
				attribute<m2_woning> ZonneBoiler_Oppervlak(Classifications/woningtype2006) := const(3.0[m2_Woning],Classifications/woningtype2006);
			}
			container Utiliteit_bestaand {
				attribute<Bouwlaag> Zon_PV_dakopp     (Classifications/utiliteitBAG ) := const(0.8[Bouwlaag],Classifications/utiliteitBAG);
				attribute<Ratio> ZonneBoiler_Oppervlak(Classifications/utiliteitBAG): [
					0.001421186,0.001421186,0.014425039,
					0.014093429,0.001737005,0.001421186,
					0.012601184,0.001421186,0.001421186,
					0.001421186
				];
			}
			container Utiliteit_nieuw {
				attribute<Ratio> ZonneBoiler_Oppervlak(Classifications/UitlegUtil): [
					0.001413423, 0.001413423, 0.001413423,
					0.001413423, 0.009422819, 0.03533557,
					0.001727517, 0.015312081, 0.001413423
				];
			}
			container Glastuinbouw_bestaand {
				attribute<Ratio> ZonneBoiler_Oppervlak(Classifications/GLTB) := const(0[Ratio], Classifications/GLTB); // m2 per ModelUnit
			}
			container Glastuinbouw_nieuw {
				attribute<Ratio> ZonneBoiler_Oppervlak(Classifications/GLTB) := const(0[Ratio], Classifications/GLTB); // m2 per ModelUnit
			}
		}
	}

