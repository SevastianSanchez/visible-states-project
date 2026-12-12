# Visible States Index (VSI) — version 1.4.1

Released 11 December 2026. Version DOI [10.5281/zenodo.25109572](https://doi.org/10.5281/zenodo.25109572). Concept DOI
[10.5281/zenodo.23997606](https://doi.org/10.5281/zenodo.23997606) resolves to the
latest version.

A correction release: it fixes one error in 1.4.0 and discloses a second. **No score changed**: `vsi`, `vsi_goal` and
`vsi_goal_relative`, and their standard errors, are identical to 1.4.0, value for
value.

## Corrections

### 1. Income groups — fixed in this release

**The `income_level` column was wrong in 1.4.0** for 337 of the 1,773
country–years (19%), in all three score files. The 1.4.0 bundle took income groups
from an older copy instead of the World Bank's own classification. In 1.4.1 the
column comes directly from the World Bank's historical income classification
(OGHIST, "Country Analytical History"), downloaded 17 November 2026.

- 198 country–years marked `Unclassified` in 1.4.0 now carry the World Bank's group.
- 135 country–years were in the wrong group and are corrected; for example,
  Angola 2016–2023 is lower-middle income, not upper-middle.
- Venezuela 2020–2023 is now `Unclassified`, as the World Bank publishes it: the
  World Bank stopped classifying Venezuela in 2021 for lack of reliable national
  accounts. 1.4.0 showed it as upper-middle income.

Anyone who grouped or filtered by `income_level` using 1.4.0 should rerun with 1.4.1.

### 2. Agency shares — identified, to be fixed in a later release

**`weight_agency_pct` in `goal_diagnostics.csv` overstates the agency share for
goals 2 and 6.** It records how much of a goal's score rests on series produced by
UN agencies rather than countries. It was computed from the raw UN exports, which
include regional and world totals that are mostly agency estimates; those totals
are not part of the scores. Counting country rows only, goal 2's share is about
38%, not 89–91%, and goal 6's about 67–68%, not 77–79% (the ranges cover the two
goal layers). Goals 5, 14 and 17 move by under
2 points; the others are unchanged. The scores are unaffected. The column is
shipped unchanged in 1.4.1 and will be recomputed from country rows in a later
release.

## Added

- **`grid_model_series.csv`**: the 1,773 × 524 grid of 1s and 0s all three models
  are fitted on (1 = the country published at least one value for that series that
  year). Published so anyone can see exactly what the scores were estimated from.

## Unchanged from 1.4.0

Everything else in the 1.4.0 notes still applies: the goal layers, the decisions
on goals 6, 7, 15 and 17, and the known limitations below. The 1.4.0 notes are in
that version's Zenodo record and at the `v1.4.0` tag.

## Known limitations

- **Every blank counts as "not reported"**, including blanks where a series does
  not apply to a country (for example, aid flows that only exist for donors or
  recipients). Handling non-applicable series is planned for version 2.
- **Choice and incapacity are not separated:** a blank may mean a government chose
  not to report or could not. Separating them is the aim of version 2.
- **Some goal scores rest heavily on agency-produced series**: goals 2, 3 and 14
  in both layers (over 70% of their weight), and goal 1 in `vsi_goal_relative`
  (72%). See `goal_diagnostics.csv`, and correction 2 above: for goals 2 and 6
  these shares are overstated.
- **14 series flagged as possible near-duplicates were kept separate**, as in
  1.3.0, pending review in version 2.

## Files

| File | What it is |
|---|---|
| `vsi_scores.csv` | The overall index, one row per country–year (1,773 rows) |
| `vsi_goal_scores.csv` | Reporting on each goal (28,368 rows) |
| `vsi_goal_relative_scores.csv` | Each goal relative to the country's overall level (28,368 rows) |
| `goal_diagnostics.csv` | Per goal and layer: series, reliability, SE, weight concentration, agency share, status |
| `grid_model_series.csv` | The 1,773 × 524 grid of 1s and 0s the models are fitted on |
| `DATA_DICTIONARY.md` | Every column of every file |
| `RELEASE_NOTES.md` | This file |
| `visible-states-project-v1.4.1.zip` | The full repository at tag `v1.4.1`, to rerun everything |

## How releases are packaged

From v1.4.0, each release contains this bundle plus a zip of the full repository.
Earlier releases were packaged differently; the full code for any earlier version
is available from its GitHub tag
([github.com/SevastianSanchez/visible-states-project/tags](https://github.com/SevastianSanchez/visible-states-project/tags)).

## Reproducing

Unzip the repository and see its README. `run_all.R` runs the quick stages; the
fits and checks are listed there with their run times. Every fit setting, and every
configuration that failed, is recorded in `METHODS_LOG.md`.

The repository is now `github.com/SevastianSanchez/visible-states-project`, and the
site is at
[sevastiansanchez.github.io/visible-states-project](https://sevastiansanchez.github.io/visible-states-project/).

## Citation

Sanchez, S. (2026). *Visible States: statistical reporting across countries,
policy sectors, and time* (Version 1.4.1) [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.25109572

Previously published as *The World on Record* (versions 1.0.0–1.2.1).
