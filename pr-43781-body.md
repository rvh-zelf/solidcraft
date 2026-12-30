## Change

Sheet metal edge flanges: when you put a flange on the straight edge between two rounded outside corners, the bend used to run onto the rounds (and on the inside position it chewed the corner metal with almost no bend relief). Now the flange stays on the straight stretch, the corner rounds stay whole, and the rule's rectangular (slot) bend relief is cut at both ends — inside and outside. Fixes the plate in #28979 (300×200, R5 corners, t=2, bend radius 2, K 0.33, 10 mm flange on the bottom edge).

Changes a default: no

Test change: `a_flange_bent_inside_keeps_the_base_sketchs_arcs_in_the_flat_pattern_and_the_dxf` — the flange used to run onto the R8 rounds, so inside/middle DXF counts and flat area assumed the bend cut through the arcs; it now stays on the 184 mm straight edge with rectangular relief at each end, so the outline gains four relief lines and the area drops by the two R8-clipped notches.
Test change: `a_flange_on_a_short_rounded_tab_is_as_wide_as_the_tab` — the flange used to run onto the rounds (length 80); it now stays on the tab's straight tip (79) with the rounds kept for relief.
Test change: `a_flange_beside_a_rounded_outside_corner_is_as_wide_as_the_plate_at_the_bend` (renamed `…_stays_on_the_straight_edge`) — the flange used to run onto the R5 round (length 139); it now stops at the straight edge (135) and keeps the round for relief. The shallow-slant case is unchanged: only square sides and outside arcs are clamped.
Test change: `a_side_moved_beside_a_rounded_corner_stays_part_of_the_sheet` — the flange used to run onto the top round (~900+ weight); on the 44 mm straight edge it weighs about 830, so the old `more > 900` gate was wrong.
Test change: `a_saved_flange_after_a_side_moved_beside_a_rounded_corner_keeps_the_move` — 0.70.0's saved flange ran onto the round; rebuilt under #28979 it stays on the straight edge, so rebuilt volume matches a fresh build, not the old saved body.
Test change: `flanges_at_a_cut_end_saved_by_0_72_0_open_as_saved_and_are_right_when_rebuilt` — the rounded-end file's second flange used to run past the round onto the old plate end; rebuilt it stays on the straight edge beside the round, so the rebuilt expect is the fresh #28979 geometry (still opens as saved).

## Validation

Repro (#28979): 300×200 plate, R5 outside corners, t=2, bend radius 2, K 0.33, 10 mm flange on the bottom edge.

| Case | Expected | Measured |
|---|---|---|
| Inside before | bend X ≈ 0.101…299.899; corner face ≈ 2.014 mm²; no relief | same (upstream main) |
| Inside after | bend X 5…295; corner face ≈ 15.708 mm² (π·5·2/2); Slot relief both ends | same |
| Outside before | bend X 5…295; no relief | same (upstream main) |
| Outside after | bend X 5…295; Slot relief both ends | same |
| 10 mm setbacks | wall 15…285; reliefs at 13…15 and 285…287 | unchanged |

Post-merge on this branch (after merging `upstream/main` @ `d3300277489`, head `486234b4593`):
- doc `an_edge_flange_between_rounded_outside_corners_stays_on_the_edge_and_cuts_relief`: pass
- engine (touched): `a_flange_bent_inside_keeps…`, `a_flange_beside_a_rounded_outside_corner_stays…`, `a_flange_on_a_short_rounded_tab…`, `a_side_moved_beside_a_rounded_corner…`, `a_saved_flange_after_a_side_moved…`, `flanges_at_a_cut_end_saved…`: pass

Mac full engine run at `e4e5056` (before the `a_side_moved` weight fix in `69cfbcc`):
- Lib: 15942 passed / 2 failed / 56 ignored — failures: `tests::fillet_fit_taper_closes_to_a_point` (known upstream) and `a_side_moved_beside_a_rounded_corner_stays_part_of_the_sheet` (fixed in `69cfbcc`)
- Integration `sheet_3d_first` binary: 3693 passed / 9 failed / 10 ignored — all nine `sheet_3d_first::check_*` are on upstream's known-failure list (`tests/KNOWN_FAILING_TESTS`):
  - `check_1_two_free_form_panels_build_and_part_along_their_curved_edge`
  - `check_1_two_panels_curved_both_ways_build_and_part_along_their_curved_edge`
  - `check_2_a_closed_tube_is_whole_with_a_warning_and_unfolds_once_slit`
  - `check_3_perforation_stays_on_its_panel_and_moves_past_a_bend_by_the_bends_length`
  - `check_4_a_rip_against_a_curved_wall_leaves_the_gap_metal_to_metal`
  - `check_5_walls_that_run_through_each_other_are_refused_naming_both`
  - `check_6_a_flat_that_runs_over_itself_is_a_note_that_goes_once_it_does_not`
  - `check_7_the_masters_are_faces_and_edges_in_space`
  - `check_8_every_part_builds_with_the_flat_failing`
- Other binaries: 3/0, 14/0, 1/0 (9 ignored)
- Doc sheet tests on the Mac: 320 passed / 0 failed / 6 ignored

## Screenshots of the behavior (when observable)

Repro captured with `solidcraft-cli snapshot` (before = `upstream/main` @ `d3300277489`, after = this branch @ `486234b4593`). 300×200 plate, R5 sketched corner arcs, t=2, bend radius 2, K 0.33, 10 mm flange on the bottom edge. CPU rasterizer (no GPU in this environment).

**Inside position** — before the flange ran onto the rounds; after it stays on X 5…295 with Slot relief at both ends.

| Before (main) | After (this branch) |
|---|---|
| ![before inside iso](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/before-inside-iso.png) | ![after inside iso](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/after-inside-iso.png) |
| ![before inside corner](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/before-inside-corner.png) | ![after inside corner](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/after-inside-corner.png) |
| ![before inside flat](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/before-inside-flat.png) | ![after inside flat](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/after-inside-flat.png) |

**Outside position** — bend already on X 5…295 on main; Slot relief at both ends is asserted by the #28979 doc regression (corner face ≈ 15.708 mm², Slot width = t).

| Before (main) | After (this branch) |
|---|---|
| ![before outside iso](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/before-outside-iso.png) | ![after outside iso](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/after-outside-iso.png) |
| ![before outside corner](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/before-outside-corner.png) | ![after outside corner](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/after-outside-corner.png) |
| ![before outside flat](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/before-outside-flat.png) | ![after outside flat](https://raw.githubusercontent.com/rvh-zelf/solidcraft/pr-assets-28979/after-outside-flat.png) |

## Integration status

Merged latest `tangency-labs/solidcraft` `main` into this branch (merge, no rebase / no force-push). Branch head after merge: `486234b4593`. Upstream tip merged: `d3300277489` (`Merge #43253: Capture Position…`). Earlier intermediate merge of `ff7c49578b5` is in history. No conflicts in our sheet-metal files. Re-ran the #28979 doc regression and the six touched engine tests after the merge; all passed. Upstream PR #43781 stays a draft until this body is applied from Ruan's Mac (agent cannot edit the upstream PR description). Fork claim PR remains rvh-zelf/solidcraft#2.

Fixes #28979
