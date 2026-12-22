# nfldoinkeR (development version)

* `vignette("joining-nflverse")` gains a worked example that computes field-goal
  and extra-point attempts per doink by joining the release's doinks to
  nflverse kicking stats on `gsis_id`. The example needs nflreadr 1.5.0 or later.
  No data, columns or functions are added.
* `vignette("data-dictionary")` now documents the `contact_seq` column of the
  doinks table and is written against `format_revision` 7.

# nfldoinkeR 0.1.0

* First release.
* `load_doinks()`, `load_doink_kickers()` and `load_doink_teams()` read the
  doink, kicker and team tables from the `latest` release of
  nfldoinkeR-data, as `rds` (default), `parquet` or `csv`.
* `doink_release_info()` returns the release manifest without downloading data.
* `clear_doink_cache()` clears the nflreadr cache.
* Vignettes: joining to nflverse schedules and players, and a data dictionary.
