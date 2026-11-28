# Land strategic regions: a proposal (2026-11-28)

Not in the mod. The land regions were made from the nations on 2026-10-16 (`scripts/land_regions.py`); the
borders have moved since (Arovannea's and Zwintern's states, Usnistan's deserts, the Gazetteer's maps ...). This
makes them again from today's nations, keeping 29 regions as they are: every region holding a state
of ROU (Rouental's governorates, South and North Montvallée). Sea regions are Merlo's and
untouched. `before.png` is the regions now, `after.png` the proposal (nations' borders white, regions' black,
the kept ones darker).

| | now | proposed |
|---|---|---|
| land regions (besides the kept ones) | 135 | 133 |
| smallest, median, largest (px of land) | 5,843, 27,338, 59,191 | 7,993, 27,531, 45,790 |
| regions holding more than one nation | 54 | 50 |
| nations small enough for one region, cut across two or more | 6 | 4 |

**What changes**: 85 of the 133 regions stay exactly as they are; 243 states change region.

**Names**: 130 of the proposed regions are the same land as one now and keep its name (and colour);
3 are new and would need names (drafted by `region_map.py --draft` once applied, as on
2026-10-20). 5 names of today's regions go with the regions they named.

To apply it: `python3 scripts/land_regions.py --keep ROU`, rebuild, then
`python3 scripts/region_map.py --draft` for the new regions' names.

## The proposed regions

| # | name | land (px) | nations |
|---|---|---|---|
| 1 | Northern Cascadia | 23,500 | Cascadia |
| 2 | Southern Cascadia | 22,714 | Cascadia |
| 3 | Wersh | 27,096 | Wersh |
| 4 | Troc | 19,911 | Troc |
| 5 | Cardonia | 45,790 | Cardonia |
| 6 | North-Western Kurikia | 38,073 | Kurikia, Belekria |
| 7 | (new) | 32,632 | Kurikia |
| 8 | Southern Romanoddle | 31,722 | Romanoddle |
| 9 | Northern Romanoddle | 26,917 | Romanoddle |
| 10 | Vultuca, Coraliza and Merlgould | 21,445 | Vultuca, Coraliza, Merlgould |
| 11 | Volinovia and Rastava | 18,932 | Volinovia, Rastava |
| 12 | Lindreland and Selto | 20,949 | Lindreland, Selto |
| 13 | Estande | 38,760 | Estande |
| 14 | The Piscary Coast | 24,923 | Republican Illiricium, Entroterra, Côtefer, Mezzogiorno, Royalist Illiricium, Holy See |
| 15 | North-Western Fraxhemark | 32,410 | Fraxhemark, Locus |
| 16 | Southern Fraxhemark | 29,297 | Fraxhemark, Devlon |
| 17 | Eastern Fraxhemark | 32,877 | Fraxhemark, Terrabis-Seran |
| 18 | Thorian Dynamics and Cardonia | 9,570 | Thorian Dynamics, Cardonia |
| 19 | South-Eastern Kurikia | 34,101 | Kurikia |
| 20 | The Anglostian Coast | 26,987 | Anglost, Sicilianzo, Peatiktist, Normania |
| 21 | Western San Sierra | 23,974 | San Sierra |
| 22 | Danelaw | 25,160 | Danelaw |
| 23 | Eastern San Sierra | 25,643 | San Sierra, Dremaur |
| 24 | The Garfieldian Coast | 16,011 | Garfield Republics, Malvekia, South Pollana, North Pollana |
| 25 | Großlöwenburg | 36,020 | Großlöwenburg, Krionik |
| 26 | Transcainia, Leithanien and Serentia | 17,542 | Transcainia, Leithanien, Serentia |
| 27 | The Scealändisch Coast | 20,715 | Scealand, Artzen, Ostaria, Daravon |
| 28 | Anglost | 18,047 | Anglost |
| 29 | Peatiktist | 28,754 | Peatiktist |
| 30 | Zwintern, Merikaan and Terrabis-Seran | 12,992 | Zwintern, Merikaan |
| 31 | Terrabis-Seran and Vineta | 40,968 | Terrabis-Seran, Vineta |
| 32 | Großlöwenburg and Ungar | 40,481 | Großlöwenburg, Ungar |
| 33 | Eastern Terrabis-Seran | 32,963 | Terrabis-Seran |
| 34 | Western Terreich und Preußen | 35,600 | Terreich und Preußen |
| 35 | Western Kampfian Empire | 27,531 | Kampfian Empire |
| 36 | The Terreichisch Isles | 31,241 | Terreich und Preußen |
| 37 | South-Eastern Terreich und Preußen | 36,315 | Terreich und Preußen |
| 38 | Central Kampfian Empire | 31,649 | Kampfian Empire |
| 39 | Eastern Kampfian Empire | 35,613 | Kampfian Empire |
| 40 | Estande and Dumas | 19,009 | Estande, Dumas |
| 41 | Southern Terrabis-Seran | 31,695 | Terrabis-Seran |
| 42 | Gaellia, Schteirmark and Ostercoirasreich | 14,220 | Gaellia, Schteirmark, Ostercoirasreich |
| 43 | Kilkire-Foraois | 38,538 | Kilkire-Foraois, Harwick |
| 44 | South-Western Kampfian Empire | 24,899 | Kampfian Empire, Mahina |
| 45 | Someriania | 8,287 | Someriania |
| 46 | North-Eastern Merlovich | 21,362 | Merlovich |
| 47 | South-Western Merlovich | 25,499 | Merlovich |
| 48 | Gran Yucanoa, Texaria and Hoalepa | 25,360 | Gran Yucanoa, Texaria, Hoalepa |
| 49 | Recaxa | 19,401 | Recaxa |
| 50 | Surredia | 23,439 | Surredia |
| 51 | Arovannea | 31,600 | Arovannea |
| 52 | Atrocha | 31,365 | Atrocha |
| 53 | Arvorenia | 34,442 | Arvorenia |
| 54 | The Arovian Isles | 35,864 | Arvorenia |
| 55 | The Santa Fean Coast | 23,497 | Santa Fe, Las Anod, Silvamar, Bromé |
| 56 | Western Belekria | 34,393 | Belekria |
| 57 | Eastern Belekria | 37,831 | Belekria |
| 58 | North-Western Belka | 31,269 | Belka |
| 59 | South-Eastern Belka | 29,839 | Belka |
| 60 | Western Sanada | 27,080 | Sanada |
| 61 | Western Volstokn | 28,616 | Volstokn |
| 62 | Central Sanada | 42,452 | Sanada, Kamyachyn |
| 63 | Volstokn and Kamyachyn | 28,230 | Volstokn |
| 64 | Eastern Sanada | 30,299 | Sanada |
| 65 | Brethren | 26,218 | Brethren |
| 66 | The Sanadan Isles | 13,952 | Sanada, Sarkis |
| 67 | Sminishia, West Sminishia and Belekria | 21,613 | Sminishia, West Sminishia, Vilna |
| 68 | Western Krionik | 36,948 | Krionik |
| 69 | Gorbastan | 24,204 | Gorbastan |
| 70 | Zukchiva | 22,545 | Zukchiva |
| 71 | Northern Krionik | 33,809 | Krionik |
| 72 | (new) | 30,923 | Krionik |
| 73 | Krionik, Kieska and Belka | 32,796 | Krionik, Skillia |
| 74 | The Kieskan Coast | 29,880 | Kieska, Placeholdgrad, Zoluzeme, Sombor |
| 75 | Eastern Volstokn | 22,307 | Volstokn |
| 76 | Ryśny | 10,226 | Ryśny |
| 77 | Southern Krionik | 34,548 | Krionik |
| 78 | Sennheiser | 25,189 | Sennheiser |
| 79 | Muqadasa Salamat | 24,895 | Muqadasa Salamat, Krionik |
| 80 | Cultists | 20,817 | Cultists |
| 81 | Arcadia | 22,046 | Arcadia |
| 82 | The Solorianois Coast | 9,339 | Soloriania, Anglost, Kampfian Empire, Sarkis, Kilkire-Foraois |
| 83 | Sarza | 44,473 | Sarza, Meddacah |
| 84 | Lafari | 38,351 | Lafari, Khaleeya |
| 85 | Kyras | 41,221 | Kyras, Leviathan, Hulya, Chineasia |
| 86 | Western Utopian Republic | 30,610 | Utopian Republic, Arklen |
| 87 | The New Paradisian Coast | 29,287 | New Paradise, Hohenzburg, Kizimwe, Isigoriya |
| 88 | South-Eastern Utopian Republic | 30,171 | Utopian Republic |
| 89 | North-Eastern Utopian Republic | 29,277 | Utopian Republic |
| 90 | Levantinin, Zanzimibia and Koronista | 30,827 | Levantinin, Zanzimibia, Koronista |
| 91 | Royabad | 41,430 | Royabad |
| 92 | North Koronista | 22,856 | North Koronista |
| 93 | Mustawi and Al-Khabid | 23,722 | Mustawi, Al-Khabid |
| 94 | Humanist State | 29,279 | Humanist State |
| 95 | South Usnistan | 23,334 | South Usnistan |
| 96 | The South Menotius Coast | 27,071 | Almohavid, Al-Radiyaa, Kalaistan, Solaria, Mekele, Port Almohavid |
| 97 | North-Eastern Sarkis | 29,382 | Sarkis |
| 98 | Gorduchai | 8,011 | Gorduchai |
| 99 | (new) | 26,702 | Sarkis |
| 100 | South-Western Sarkis | 25,344 | Sarkis |
| 101 | Western Sarkis | 29,684 | Sarkis |
| 102 | Southern Sarkis | 26,218 | Sarkis |
| 103 | North-Western Sarkis | 37,738 | Sarkis |
| 104 | Xuè | 16,016 | Xuè |
| 105 | Northern Sarkis | 26,364 | Sarkis |
| 106 | Qinguo | 33,560 | Qinguo, Associated Cities |
| 107 | Sarkis and Hulinguo | 35,521 | Sarkis, Hulinguo |
| 108 | Western Kianhua | 25,123 | Kianhua |
| 109 | Red Path and Kuran | 10,466 | Red Path, Kuran |
| 110 | Eastern Sarkis | 25,455 | Sarkis, Haidao |
| 111 | Eastern Kianhua | 44,895 | Kianhua, Xugang |
| 112 | Estande, Wanea and Daihai | 15,780 | Estande, Wanea, Daihai |
| 113 | Kriosnik Orientalis | 19,987 | Krionik |
| 114 | Charity, Tsuruma and Tenkyoku | 41,357 | Charity, Tsuruma, Tenkyoku |
| 115 | Uyizar | 20,292 | Uyizar |
| 116 | Charity | 36,561 | Charity |
| 117 | North-Eastern Plaija | 34,858 | Plaija |
| 118 | Sho, Yatar and Kaizan | 31,879 | Sho, Yatar, Kaizan |
| 119 | Myehn | 44,353 | Myehn, Shinnokawa |
| 120 | North-Western Chineasia | 40,535 | Chineasia |
| 121 | South-Western Chineasia | 31,992 | Chineasia |
| 122 | Felter | 37,083 | Felter, Terrabis-Seran |
| 123 | The Chineasian Isles | 15,977 | Chineasia |
| 124 | North-Western Arpino | 42,808 | Arpino |
| 125 | Western Plaija | 29,496 | Plaija |
| 126 | Central Arpino | 27,338 | Arpino |
| 127 | Ganden | 8,160 | Ganden |
| 128 | South-Eastern Plaija | 20,602 | Plaija |
| 129 | North-Eastern Arpino | 19,158 | Arpino |
| 130 | Pinzahao | 7,993 | Pinzahao |
| 131 | Eastern Arpino | 23,466 | Arpino |
| 132 | The Myehnese Isles | 22,536 | Myehn, Ostercoirasreich |
| 133 | South-Western Arpino | 29,025 | Arpino |

## Names that would go

Belekria and Kurikia, Central Sarkis, Eastern Belka, Krionik and Skillia, North-Western Krionik

## Kept as they are

Avarre, Carcarelle, Caux-Gautier, Couronneterre, Crépuscule, Côte d'Ambre, Fourier, Gheso, Graisivaudan, La Recolt, Leclerc, Lyrié et Rivielle, Marais Verts, Nerié, Normarche, North Montvallée, Oramlitus, Oriflamme, Reliette, Rivage d'Argent, Sangterre, Shalquoir, South Montvallée, Spreivald, Sumarche, The Abalonese Coast, The Vale of Reibonne, Vair, Verdoyantes
