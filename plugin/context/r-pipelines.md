# Peskas R pipelines

## R pipeline conventions

Shared by `peskas.coasts` and the four active country pipelines.

- **Shared code lives in coasts.** Storage, Mongo, KoBo, Airtable and PDS helpers are called as `coasts::fn()`. Several country repos still carry local copies of coasts helpers (Airtable and KoBo validation-status functions); prefer the coasts version and flag the duplicate.
- **Config**: the `config` package with `default` and `production` profiles, values from env vars via `!expr Sys.getenv()`, `.env` loaded by `read_config()`. The file is `inst/config.yml` in country repos and `inst/conf.yml` in coasts. `production` runs only in CI on `main`; any other branch runs against `-dev` buckets and databases, which is the integration test.
- **Secrets**: the resolved config holds credentials. Log individual values you need, never the whole config object. `.env` files stay local.
- **Function shape**: `ingest_*`, `preprocess_*`, `validate_*`, `merge_*`, `export_*`. Body pattern: `read_config()` → auth → download latest → process → `logger::log_info()` → `add_version()` → upload. Each workflow step is one exported function called from `.github/workflows/data-pipeline.yaml`.
- **Column names**: refer to columns as `.data$col` or `"col"` in dplyr/tidyr code, never bare, so `R/globals.R` declares only `"."`.
- **Logging**: `logger` package. Pass `log_threshold = logger::INFO` to every `coasts::` workflow call in CI.
- **coasts reads country config**: coasts helpers read each country's `inst/config.yml` via `read_config(package = ...)`. Search `../peskas.coasts/R/` as well as the local `R/` before removing a config key.
- **Storage config**: address a provider directly (`conf$storage$google`) or use `coasts::resolve_storage_opts(conf, type)`; iterating over `conf$storage` children breaks when a provider is added.
- **Listing objects**: `coasts::cloud_object_name()` returns one name; `coasts::cloud_object_names()` enumerates. List once per function and pass the vector down; PDS buckets hold ~100k objects.
- **Taxa**: pin the FishBase/SeaLifeBase release in config and pass `conf` to `coasts::get_taxa_morphometrics()` (without it, "latest" overrides the pin). Set `metadata.fishbase.fao_areas` in every country that converts lengths to weights (all but Kenya, which needs none); coasts silently falls back to `c(51, 57)`. Names FishBase spells or files differently get a row in `coasts::taxa_search_aliases()`, the one list every pipeline searches (>= 4.29.0); never a per-country copy.
- **PDS device selection**: prefer `select_by: community` or `exclude_customers`; a customer allowlist drops the history of trackers later reassigned. `pds.customers` also names the fleet for `coasts::generate_fleet_analysis()`; a pipeline that selects trips with `exclude_customers` names its fleet in `pds.fleet_customers` instead (coasts >= 4.18.0). With `pds.fleet_location: landing` (Kenya, Zanzibar and Mozambique, coasts >= 4.18.0) neither is used: the fleet is the country's trips, each placed by where its track lands (`pds-tracks-descriptors`, written by `coasts::describe_pds_tracks()`), and the Airtable `gaul 2` link is ignored.
- **Catch raising**: `coasts::generate_fleet_analysis()` (the GPS tracker method) leaves a district-month with fewer than 10 surveyed trips unraised. With `fao.surveys` in the country config (the validated survey file holding the "days fished last week" answer) it also raises catch and revenue with the FAO ARTFISH method (coasts >= 4.19.0) and catch by species (coasts >= 4.22.0), stored as `fao` (one row per district, fishing unit and month, with each unit's relative error) and `fao_species` in `<country>-aggregated`, beside the GPS tracker method's tables. `export_portal()` publishes them as `*_fao` metrics, the species one in `taxa_summaries` (coasts >= 4.23.0), and writes the API's district-months with each district's ARTFISH relative error (coasts >= 4.24.0). Timor (>= 5.11.0) does not run it: its own model writes `timor-aggregated` (see its CLAUDE.md). `surveys.summaries.dashboard_districts` (coasts >= 4.30.0) sets the districts a dashboard shows, municipalities in Timor.
- **District names and codes**: `summarize_data()` stops when a district's name and GAUL code are not one to one: the summaries and the GPS tracker method join districts by name, while the API's district-months are keyed by code.
- **coasts version floor**: country pipelines install `coasts` from GitHub (`Remotes:` in DESCRIPTION, `COASTS_REF` build arg in CI). A breaking change in coasts ships as a coasts release first, then each pipeline bumps to it.
- **Env values**: JSON-valued env vars (e.g. `GCP_SA_KEY`) are minified to one line, since dotenv parses line by line. `AIRTABLE_TOKEN` is the bare `pat…` value; coasts adds `Bearer `.
- **Docs**: roxygen, with `man/` committed. Run `devtools::document()` after changing roxygen comments.
- **Releases**: the top block of `NEWS.md` becomes the GitHub release. Bump `Version:` in DESCRIPTION and add a block written for non-technical readers (rule 3):
  ```
  # <pkg> X.Y.Z
  ## <one-line headline>
  * **NEW** Portal now shows monthly revenue per district.
  * **FIXED** Empty trips no longer stop the track processing.
  ```
- **CI**: each pipeline builds a GHCR image `r-runner-peskas-<country>` in a `build-container` job; every other job runs inside it. Crons differ per repo; read the workflow file rather than trusting prose.
