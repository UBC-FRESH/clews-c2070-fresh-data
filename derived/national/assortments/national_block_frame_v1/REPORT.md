# National block frame v1

Generated 2026-12-08T14:31:53Z by `python scripts/national/build_national_block_frame.py --data-root /srv/shared-data/gep/jupyterhub16-projects/clews-c2070-fresh/data --workers 10 --strip-block-rows 16`.

Evidence label: `model_estimate`. This frame is not a supply estimate, not policy grade, and changes no WS4 or chain artifact.

## 1. Grid reconciliation

| grid | block rows | block cols | rule |
|---|---|---|---|
| WS4 estate (authoritative) | 3609 | 5406 | floor(raster / 33) with trailing edge pixels ignored |
| national area weights | 3610 | 5407 | ceil(raster / 33) with padded partial edge blocks |

Both grids share origin (-2341500.0, 9436500.0) and a 990 m block, so the estate grid is a strict subset of the area-weights grid. The area-weights grid adds 1 block row and 1 block column of partial blocks covering 773,394 edge pixels, of which 8 are forest (0.72 ha).

## 2. Counts and areas

| quantity | value |
|---|---|
| cells | 6,807,192 |
| blocks | 1,984,017 |
| provinces | 13 |
| tiles | 384 |
| nodes | 3,503 |
| ecodistricts | 672 |
| cell area (ha) | 411,250,630.32 |
| block area (ha) | 411,250,630.32 |
| estate area (ha) | 411,250,630.32 |
| species allocated area (ha) | 411,250,630.32 |
| UNSPECIFIED area (ha) | 0.00 |
| QA_OVER100 area (ha) | 0.00 |
| uncovered area (ha) | 0.000000 |

## 3. Species shares

| SCANFI class | species area (ha) | share of forest area | crown-closure area (ha) | cells with share > 0 |
|---|---|---|---|---|
| blackSpruce | 149,986,159.48 | 0.364707 | 68,427,141.55 | 6,370,077 |
| balsamFir | 17,291,687.91 | 0.042047 | 10,427,100.07 | 3,770,950 |
| jackPine | 36,777,652.55 | 0.089429 | 18,380,519.42 | 4,690,099 |
| lodgepolePine | 20,902,956.99 | 0.050828 | 9,390,346.77 | 2,076,864 |
| ponderosaPine | 208,042.57 | 0.000506 | 72,442.51 | 119,443 |
| douglasFir | 5,213,627.97 | 0.012677 | 2,301,844.92 | 565,020 |
| tamarack | 26,421,057.14 | 0.064246 | 11,200,047.32 | 5,992,094 |
| whiteRedPine | 1,896,616.35 | 0.004612 | 1,242,140.02 | 1,058,589 |
| broadleaf | 80,059,483.36 | 0.194673 | 45,465,089.08 | 6,481,071 |
| otherConiferous | 72,493,345.99 | 0.176275 | 33,708,726.43 | 6,632,663 |

## 4. Weight source and fallback

| weight source | cells | cell share | area (ha) | area share |
|---|---|---|---|---|
| species_area | 6,807,192 | 1.000000 | 411,250,630.32 | 1.000000 |

## 5. Ecodistrict assignment

| status | cells | area (ha) |
|---|---|---|
| unassigned | 535,929 | 8,392,121.46 |
| boundary | 258,135 | 17,189,200.71 |
| assigned | 6,013,128 | 385,669,308.15 |

Unassigned cells are never filled. The nearest ecodistrict block lies a median 39.1 blocks away (p90 101.0, max 198.5 blocks = 196 km); a nearest-neighbour fill would introduce 94 ecodistricts into 535,929 cells (8,392,121.46 ha).

## 6. Counts by province

| province | cells | area (ha) | species area (ha) | fallback area (ha) |
|---|---|---|---|---|
| QC | 1,351,409 | 81,424,141.47 | 81,424,141.47 | 0.00 |
| ON | 938,855 | 66,681,544.50 | 66,681,544.50 | 0.00 |
| BC | 875,576 | 65,698,051.50 | 65,698,051.50 | 0.00 |
| NT | 939,626 | 42,370,426.80 | 42,370,426.80 | 0.00 |
| AB | 547,659 | 37,550,227.95 | 37,550,227.95 | 0.00 |
| MB | 573,349 | 31,879,233.63 | 31,879,233.63 | 0.00 |
| YT | 425,308 | 25,808,643.72 | 25,808,643.72 | 0.00 |
| SK | 434,932 | 23,593,447.53 | 23,593,447.53 | 0.00 |
| NL | 382,414 | 23,342,376.96 | 23,342,376.96 | 0.00 |
| NB | 75,492 | 6,604,566.30 | 6,604,566.30 | 0.00 |
| NS | 58,287 | 4,673,782.53 | 4,673,782.53 | 0.00 |
| NU | 198,315 | 1,355,123.16 | 1,355,123.16 | 0.00 |
| PE | 5,970 | 269,064.27 | 269,064.27 | 0.00 |

## 7. Validation

| check | result | detail |
|---|---|---|
| scan.scan_counter_scanned_pixels | PASS | `{"expected": 21246666606, "observed": 21246666606}` |
| scan.scan_counter_landcover_nodata_pixels | PASS | `{"expected": 11237131830, "observed": 11237131830}` |
| scan.scan_counter_nonforest_pixels | PASS | `{"expected": 5315359661, "observed": 5315359661}` |
| scan.scan_counter_forest_class_age_nonpositive_pixels | PASS | `{"expected": 70567131, "observed": 70567131}` |
| scan.scan_counter_age_nodata_in_forest_class | PASS | `{"expected": 0, "observed": 0}` |
| scan.scan_counter_forest_pixels_in_scan | PASS | `{"expected": 4623607984, "observed": 4623607984}` |
| scan.scan_counter_partition | PASS | `{"parts": {"age_nodata_in_forest_class": 0, "forest_class_age_nonpositive_pixels": 70567131, "forest_class_pixels": 4694175115, "forest_pixels_in_scan": 4623...` |
| grid_reconciliation.area_weights_forest_pixels_reproduced | PASS | `{"area_weights_forest_pixels": 4694175123, "full_raster_forest_pixels": 4694175123}` |
| grid_reconciliation.area_weights_class_counts_reproduced | PASS | `{"bryoid": 0, "herbs": 0, "rock": 0, "shrub": 0, "treed_broadleaf": 0, "treed_conifer": 0, "treed_mixed": 0, "water": 0}` |
| grid_reconciliation.edge_pixels_match_estate_ignored_edge | PASS | `{"edge_pixels": 773394, "ignored_edge_columns": 2, "ignored_edge_rows": 3}` |
| frames.cell_area_matches_estate | PASS | `{"cell_area_ha": 411250630.32, "estate_area_ha": 411250630.32}` |
| frames.block_area_matches_estate | PASS | `{"block_area_ha": 411250630.32, "estate_area_ha": 411250630.32}` |
| frames.cell_count_matches_estate | PASS | `{"cells": 6807192}` |
| frames.block_count_matches_estate | PASS | `{"blocks": 1984017}` |
| frames.species_share_sums_match_positive_share | PASS | `{"max_abs_deviation": 3.3306690738754696e-16}` |
| frames.stored_species_share_sums_within_tolerance | PASS | `{"max_abs_deviation": 5.587935447692871e-08}` |
| frames.species_share_sums_sum_to_one_without_quarantine | PASS | `{"max_abs_deviation_from_one": 3.3306690738754696e-16, "quarantined_area_ha": 0.0}` |
| frames.block_species_share_sums_within_tolerance | PASS | `{"max_abs_deviation_from_one": 5.448237061500549e-08}` |
| frames.zero_uncovered_area | PASS | `{"qa_over100_area_ha": 0.0, "species_allocated_area_ha": 411250630.32, "uncovered_area_ha": 0.0, "unspecified_area_ha": 0.0}` |
| frames.no_missing_weight_source | PASS | `{"missing": 0}` |
| frames.no_missing_ecodistrict_flag | PASS | `{"missing": 0}` |
| frames.no_invented_ecodistrict | PASS | `{"unassigned_cells": 535929}` |
| ecodistrict.ecodistrict_centre_matches_block_raster | PASS | `{"mismatched_cells": 0}` |
| ecodistrict.ecodistrict_attribution_reconciles_with_area_weights_qa | PASS | `{"median_area_ratio": 0.9951350545904645, "p05_area_ratio": 0.6232356539506222, "pairs": 826, "pairs_only_in_area_weights_qa": 17, "pearson_r": 0.98551124790...` |

## 8. Caveats

- Species shares are crown-closure composition normalised inside each 990 m block; they are not plot-based species inventories.
- No supply estimate is produced and no national total is published as a supply figure.
- Ecodistrict assignment uses the block centre; boundary and unassigned cells are flagged, never filled.
- Tile assignment uses the per-cell tile_id of the estate frame, not an ecodistrict centroid.
