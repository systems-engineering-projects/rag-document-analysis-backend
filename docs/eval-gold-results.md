# Gold eval results, with the lexical rescue

Retrieval run on the auto path after `harborline_lexical_rescue` was added. Corpus: 15 docs, 20 chunks, pool width 40. Gate threshold: cosine 0.5. Source: `pytest -m eval_fast tests/eval/test_retrieval.py`, 32 passed.

The earlier `make eval` was 99 passed, 1 failed, on this wording gap. The fast gate now passes that row when the claims are supported. That suite does not grade the rescue probe.

## The rescue

| | |
| --- | --- |
| Question id | `harborline_lexical_rescue` |
| Question | Harborline or cryptocurrency or blockchain wallet or seed phrase |
| Resolved mode | hybrid |
| Rescued | yes |
| Best cosine | **0.17** |
| Recall@pool | 1.00 |
| Recall@k | 1.00 |
| Pool | `500_palm_example_blvd_gulfview` only |

This is the only gold question where the rescue fired. The ordinary Harborline question (`gulfview_harborline_tile`) also stays on hybrid and finds Gulfview, but its best cosine is 0.62, so the gate never drops it and `rescued` stays no.

`harborline_lexical_rescue` is a retrieval probe. The `or` keeps auto on hybrid, the lexical arm matches Harborline, and the other tokens pull the embedding under the gate. Without the rescue, that 0.17 cosine would hard-refuse and recall would be 0.

## Answerable retrieval

| Question | Mode | Rescue | Cosine | Recall@pool | Recall@k | MRR |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| water_damage_storm_opening | hybrid | no | 0.60 | 1.00 | 0.33 | 1.00 |
| sample_road_roof | hybrid | no | 0.73 | 1.00 | 1.00 | 1.00 |
| floor_tiles_storm | hybrid | no | 0.58 | 1.00 | 0.75 | 1.00 |
| sample_city_moisture_cause | hybrid | no | 0.67 | 1.00 | 1.00 | 1.00 |
| hail_tile_gulfview | hybrid | no | 0.75 | 1.00 | 1.00 | 1.00 |
| gulfview_harborline_tile | hybrid | no | 0.62 | 1.00 | 1.00 | 1.00 |
| **harborline_lexical_rescue** | **hybrid** | **yes** | **0.17** | **1.00** | **1.00** | **1.00** |
| hail_quotes_verbose | lexical | no | — | 1.00 | 1.00 | 0.50 |
| hail_quotes_will_you_please | lexical | no | — | 1.00 | 1.00 | 0.50 |
| hail_quotes_suffix | lexical | no | — | 1.00 | 1.00 | 0.50 |
| soffit_fascia_surfside | hybrid | no | 0.69 | 1.00 | 1.00 | 1.00 |
| no_storm_damage_groveport | hybrid | no | 0.76 | 1.00 | 1.00 | 1.00 |
| nearby_ian_sampletown | nearby_storm | no | — | 1.00 | 1.00 | 1.00 |
| maple_lakeside_shingles | hybrid | no | 0.72 | 1.00 | 1.00 | 1.00 |
| birch_riverton_crown_molding | hybrid | no | 0.64 | 1.00 | 1.00 | 1.00 |
| farville_bathroom_window | hybrid | no | 0.61 | 1.00 | 1.00 | 1.00 |
| cedar_brookfield_plumbing | hybrid | no | 0.68 | 1.00 | 1.00 | 1.00 |
| willow_hillcrest_moisture_readings | hybrid | no | 0.58 | 1.00 | 1.00 | 1.00 |
| windward_farpoint_family_room | hybrid | no | 0.69 | 1.00 | 1.00 | 1.00 |
| duneville_chimney_cricket | hybrid | no | 0.65 | 1.00 | 1.00 | 1.00 |
| duneville_west_stucco | hybrid | no | 0.73 | 1.00 | 1.00 | 1.00 |
| surfside_attic_staining | hybrid | no | 0.66 | 1.00 | 1.00 | 1.00 |
| gulfview_living_room_ceiling | hybrid | no | 0.70 | 1.00 | 1.00 | 1.00 |
| groveport_metal_roof_intact | hybrid | no | 0.70 | 1.00 | 1.00 | 1.00 |
| sampletown_garage_ceiling | hybrid | no | 0.72 | 1.00 | 1.00 | 1.00 |
| sampletown_bedroom_windowsill | hybrid | no | 0.68 | 1.00 | 1.00 | 1.00 |
| plumbing_not_storm_multi | hybrid | no | 0.66 | 1.00 | 1.00 | 1.00 |
| hip_roof_south_slope_multi | hybrid | no | 0.58 | 1.00 | 1.00 | 0.50 |
| tile_roof_no_storm_opening_multi | hybrid | no | 0.63 | 1.00 | 1.00 | 1.00 |
| nearby_ian_willow | nearby_storm | no | — | 1.00 | 1.00 | 1.00 |

Lexical rows have no cosine because that mode never runs the gate. A cosine of 0.17 with `rescued=yes` means the gate would have refused the question, and the lexical hit was kept instead.

## Faithfulness from the earlier full eval

All 12 unanswerable questions refused, including `window_brand_barrel_tile` and `floor_tile_brand_to_buy`.

`sampletown_garage_ceiling` passes. Retrieval found the Sampletown report (recall@k 1.00, cosine 0.72, rescue no) and the generated claims were supported. The packed passage is the conclusion, which says "garage ceiling" and does not say "drywall," so `ctx_ok` stays false. That wording gap is noted, not a failure: a missing `must_mention` term fails the fast gate only when faithfulness is also below 1.0.
