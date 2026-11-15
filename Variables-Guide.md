# Variables Guide – how the data is made and how to read it

This page and its four topic pages explain **every variable** in `research/all_vars`,
the output of `scripts/catalogs/run_all.py` (2026-11-15). About 2 950 of its ~13 700 lines
are variables (the index has 3 314 ids, because it adds the complete SoilGrids set); the
rest are catalogues (collections, products, map layers, stations; see
[§5](#5-lists-in-all_vars-that-are-not-variables)).

Many ids are the same physical quantity in another product, version, time step or orbit
(e.g. `AIRS3STD_006_SurfAirTemp_A` and `AIRS3STM_7_0_SurfAirTemp_D`). So each quantity is
explained **once** in a topic page, and the [Variables Index](Variables-Index) lists
every single id with its long name, unit and a link to its explanation.

| Page | Contents |
|---|---|
| [Air Pollutants and Aerosols](Variables-Air-Pollutants-and-Aerosols) | sulfur (SO₂, SO₄, DMS), soot, organic carbon, dust, sea salt, aerosol optics, NO₂, formaldehyde, ozone, CO₂, UV |
| [Weather, Clouds and Radiation](Variables-Weather-Clouds-Radiation) | AIRS, MERRA-2 meteorology, NASA POWER, NOAA station summaries (GSOM) |
| [Water, Land and Ocean](Variables-Water-Land-Ocean) | precipitation (GPM, TRMM, GPCP), land models (GLDAS, NLDAS, FLDAS, NCA-LDAS), groundwater (GRACE), soil moisture, SWOT rivers and lakes, ocean biology, snow/surface albedo |
| [Soil](Variables-Soil) | SoilGrids maps, WoSIS soil profiles |
| [Variables Index](Variables-Index) | every id → long name, unit, topic |

Every entry answers four questions: **What is it** (the substance or quantity, where it
comes from), **How was it captured**, **Which statistics were applied** (by the producer,
and by our app), **How to interpret it**.

---

## 1. How the values are captured – six kinds of data

| Kind | How | Examples | Strength | Weakness |
|---|---|---|---|---|
| **Satellite retrieval** | A sensor measures radiation (UV, visible, infrared, microwave, radar). An algorithm *retrieves* the quantity by fitting a physical model to the measured spectrum. | OMI (SO₂, NO₂, aerosol index), AIRS (temperature, clouds), MODIS (albedo), SWOT (water height), GPM (rain) | real observation, global | only when the satellite passes over; clouds, snow and bright ground disturb many retrievals; sensor ageing |
| **Reanalysis** | A weather/chemistry model is run forward and continuously corrected with millions of observations (data assimilation). Every grid cell and hour gets a value. | MERRA-2, OCO-2 GEOS, POWER (meteorology from MERRA-2) | complete, consistent, long (1980–) | values not observed directly are model output (e.g. aerosol species split); jumps when the observing system changes |
| **Land surface model (offline)** | A land model (Noah, Catchment, VIC, Mosaic) is driven by observed rain, radiation, temperature and computes soil water, runoff, snow, evaporation. Some versions also assimilate satellite data (GRACE, soil moisture). | GLDAS, NLDAS, FLDAS, NCA-LDAS, GRACE-DA-DM, SMERGE | quantities nobody measures over large areas (root-zone water, runoff) | as good as the forcing and the model physics |
| **Merged satellite + gauge product** | Several satellites are combined and calibrated with rain gauges. | GPM IMERG, TRMM TMPA, GPCP | best area precipitation | few gauges in mountains, oceans, Africa |
| **Station measurement** | Instrument at one point (thermometer, rain gauge, sun photometer). | NOAA GSOM, AERONET | most direct | one point, not an area; station changes |
| **Statistical map / lab data** | Soil samples measured in labs; machine learning spreads them over the globe. | WoSIS (lab), SoilGrids (map) | only global soil data | soil changes slowly – maps are a static picture, not a time series |

**Processing levels** (NASA): **L1** calibrated radiances · **L2** retrieved quantity per
satellite footprint · **L3** L2 averaged on a regular grid (per day/month) · **L4** model
output or analysis using the observations (reanalysis, land models). The app uses L3/L4,
because they give a regular grid in time and space.

---

## 2. Statistics – what has already been done to a number

### 2.1 By the producer

| Term in the id/long name | Meaning |
|---|---|
| `tavg`, "time average" | mean over the output interval (hour, 3 h, day, month) |
| `inst`, "Instantaneous" | value at one moment (end of the interval) |
| `acc`, "accumulated" | sum over the interval (e.g. GLDAS 3-hour runoff in kg m⁻² = mm) |
| `_A` / `_D` (AIRS) | ascending (daytime, ~13:30 local) / descending (night, ~01:30 local) orbit, averaged separately |
| `M`, `MO` in a product name | monthly mean of the daily/hourly values |
| `D`, `DAY`, `_D` | daily value; `H`/`HH`/`3H` hourly, half-hourly, 3-hourly |
| `Var_X` (MERRA-2 monthly) | variance of the hourly values of `X` within the month (unit²) – how much `X` fluctuated |
| `_MAX`, `_MIN`, `_SD`, `_RANGE`, `_MAX_AVG` (POWER) | extreme, standard deviation, max − min, mean of daily maxima of the period |
| `_00` … `_23` (POWER) | mean for that hour of the day (diurnal cycle) |
| `Q0.05`, `Q0.5`, `Q0.95`, `mean`, `uncertainty` (SoilGrids) | 5 %, 50 % (median), 95 % quantile of the prediction, its mean, and (Q0.95 − Q0.05)/Q0.5 |
| "percentile" (GRACE-DA-DM) | rank of today's value among all values of the same week in the climatology (0 = driest ever, 100 = wettest) |
| `_u`, `_r_u`, `randomError` | uncertainty (total / random part) of a single value |
| "L3 grid" | L2 footprints falling into a grid cell are averaged, usually weighted by quality and footprint area; cells without good data stay empty |

### 2.2 By our app (Earth Trail Detective)

The app turns every series into **monthly area means** and tests for a trend
(see `docs/DOCUMENTATION.md` §3):

1. **Area mean** over the region box, each grid cell weighted by cos(latitude) – cells are
   smaller towards the poles. Empty cells are ignored, missing months stay missing
   (never interpolated).
2. **Units** harmonised (kg m⁻² → mg m⁻², kg m⁻³ → µg m⁻³, kg m⁻² s⁻¹ → mm month⁻¹, mol mol⁻¹ → ppm).
3. **Anomalies**: the mean of each calendar month (climatology) is subtracted, so the
   seasonal cycle does not hide or fake a trend.
4. **Trend**: Sen's slope (median of all pairwise slopes, robust) and an OLS line with
   confidence band; reported per year, per decade, and % of the mean per decade.
5. **Significance**: Mann-Kendall test with Hamed-Rao autocorrelation correction (p never
   smaller than the classic test); optional Benjamini-Hochberg across cards.
6. **Evidence label**: *strong* (MK significant **and** OLS interval excludes 0 **and**
   ≥ 15 years), *weak* (one criterion, or short record), *no evidence*.

---

## 3. How to interpret any variable – seven rules

1. **Column vs surface.** A *column* value (kg m⁻², DU, molecules cm⁻², AOD) is everything
   in the air above the ground, from the surface to space. A *surface* value
   (kg m⁻³, µg m⁻³) is what you breathe. Long-range transport (dust, smoke) can raise the
   column while the surface stays clean.
2. **Observation vs model.** If a quantity is not measured from space (e.g. black carbon
   *mass*, sulfate at the surface, runoff), it is a model estimate constrained by other
   measurements. Trends then also reflect the model's emission inventory.
3. **Product changes are not trends.** Satellites age (OMI row anomaly since 2007/2008),
   instruments fail (AMSU on Aqua), reanalyses add new observations (MERRA-2 adds MODIS AOD
   in 2000). A step in the series is a warning sign, not a discovery.
4. **Area mean of a box.** A regional mean mixes mountains and valleys, land and sea.
   Glaciers are smaller than most grid cells.
5. **Seasonality first.** Use anomalies (the app's default) before reading a trend.
6. **Significance ≠ importance.** A tiny but steady change can be significant; a large but
   noisy one may not be. Always read the size (Sen's slope in % per decade) too.
7. **Correlation ≠ cause.** Two trends next to each other on the trail are hypotheses, not
   proof of a link.

---

## 4. Reading an id

| Source | Pattern | Example → meaning |
|---|---|---|
| Giovanni | `<PRODUCT>_<VERSION>_<VARIABLE>` | `M2T1NXAER_5_12_4_SO4SMASS` → MERRA-2 hourly aerosol product v5.12.4, sulfate surface mass |
| MERRA-2 product | `M2` + `T`/`I`/`S` (time-averaged/instantaneous/statistics) + `1`/`M`/`D` (hourly/monthly/daily) + `NX`/`NP` (2-D/pressure levels) + group (`AER`, `SLV`, `FLX`, `RAD`, `LND`, `LFO`, `ADG`, `ASM`) | `M2TMNXAER` = monthly mean 2-D aerosol diagnostics |
| GLDAS/NLDAS/FLDAS | `<SYSTEM>_<MODEL><RES>_<STEP>_<VERSION>_<VARIABLE>` | `GLDAS_NOAH025_M_2_1_Evap_tavg` → Noah model, 0.25°, monthly, v2.1, evapotranspiration, time average |
| GPM | `GPM_3IMERG` + `HH`/`D`/`M` + `E`/`L`/`F` | `GPM_3IMERGDL` = daily, Late run |
| POWER | `<PARAMETER>[_suffix]` | `T2M_MAX_AVG` → mean of daily max. 2 m temperature |
| NCEI GSOM | 4 letters | `DX90` → days with max. temperature > 32.2 °C |
| SoilGrids | `<property>_<depth>_<statistic>` | `soc_0-5cm_Q0.95` → soil organic carbon, 0–5 cm, 95 % quantile |
| Hydrocron | SWOT shapefile field | `wse_r_u` → random uncertainty of water surface elevation |
| WoSIS | `<type>`, `<field>` | `layer orgcValues` → measured organic carbon of a soil layer |

---

## 5. Lists in `all_vars` that are not variables

These lists name *where* data is, not *what* is measured. They are explained here once;
every entry is listed in the [Catalogues Index](Catalogues-Index) and its four pages.

| Section | What it is | How to use it |
|---|---|---|
| `cmr_providers` (58) | NASA and partner data centres in CMR (GES_DISC, LAADS, OB_CLOUD, NSIDC_ECS, POCLOUD, ...) | choose the provider for `cmr_collections.py` |
| `cmr_collections GES_DISC/LAADS/OB_CLOUD`, `cmr_stac_collections GES_DISC` (2052/196/478) | products (`SHORT_NAME.VERSION` + title) of a data centre | the title states sensor, level, time step and grid; the variables are listed with `harmony_variables.py`/`cmr_variables.py` |
| `cmr_granules`, `obdaac_files`, `ncei_files` | single files (granules) of one product | download or open one file |
| `harmony_variables MOD08_M3 --services` | processing services Harmony offers for a product | `giovanni-averaging-service` = area means on NASA's side |
| `appeears_products` (193) | land products AppEEARS can sample (MODIS, VIIRS, Landsat-derived, SMAP, ECOSTRESS, …) | layers with `appeears_layers.py` |
| `laads_products` (1003) | MODIS/VIIRS products of LAADS (e.g. `MOD08_M3` clouds/aerosol monthly) | |
| `obdaac_datatypes` (1234) | OB.DAAC data type ids (`dtid`) | needed by `obdaac_files.py` |
| `gibs_layers` (1330) | ready-made map images (WMTS tiles) for Worldview-style maps | pictures, not numbers – good for the UI, not for statistics |
| `eonet_categories` (13) | categories of natural events (wildfires, dust and haze, volcanoes, floods, …) | event dates to mark on a time series |
| `aeronet_sites` (1676) | AERONET sun-photometer stations with coordinates | ground truth for aerosol optical depth (§ AOD) |
| `cds_datasets`, `geomet_collections`, `usgs_collections`, `ncei_datasets` | datasets of Copernicus, Environment Canada, USGS, NOAA | |
| `eodms_collections` (10) | Canadian radar/air-photo archives | |

`soilgrids_coverages` in `all_vars` stopped after the first property (the map server
answered 503); the script now retries and continues. All 14 properties are explained in
[Soil](Variables-Soil).
