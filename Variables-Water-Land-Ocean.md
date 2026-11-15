# Variables: Water, Land and Ocean

Part of the [Variables Guide](Variables-Guide). Every id is listed in the
[Variables Index](Variables-Index).

Sources in `all_vars`: Giovanni (`GPM_3IMERG*`, `TRMM_3B42_Daily`, `TRMM_3B43`, `GPCPDAY`,
`GLDAS_*`, `NLDAS_*`, `FLDAS_*`, `NCALDAS_*`, `GRACEDADM_*`, `SMERGE_*`, `M2T1NXLND`,
`NOBM_DAY`), `hydrocron_fields` (277), `appeears_layers MCD43A3.061` (30).

---

## 1. Precipitation

**What it is:** rain and snow reaching the ground. It is the main way the trail's
substances leave the air (**wet deposition**), and it drives soil water, rivers and
glaciers. Very variable in space and time, so short records rarely show significant trends.

| Product (ids) | Capture | Statistics | Interpretation |
|---|---|---|---|
| **GPM IMERG** `GPM_3IMERGHH` (half-hourly), `…HHE`/`…HHL` (Early/Late half-hourly), `…DE`/`…DL`/`…DF` (daily Early/Late/Final), `…M` (monthly), version 07 | microwave radiometers on ~10 satellites (GPM Core GMI as reference), gaps filled with geostationary infrared and motion "morphing"; 0.1°, 2000–present (TRMM era included) | **Final run** is calibrated with GPCC rain gauges (monthly); Early (~4 h latency) and Late (~14 h) are not gauge-adjusted | use **Final / monthly** for trends. `precipitation` mm h⁻¹ (half-hourly, monthly) or mm day⁻¹ (daily); `randomError` = uncertainty; `precipitationQualityIndex` = equivalent gauges per 2.5° box (higher = better); `probabilityLiquidPrecipitation` = chance it fell as rain not snow (%) |
| **TRMM TMPA** `TRMM_3B42_Daily_7_precipitation`, `TRMM_3B43_7_precipitation` | TRMM satellite radar + radiometers + other satellites, 50° N–50° S, 1998–2019 | 3B43 monthly gauge-adjusted | predecessor of IMERG; ended 2019 |
| **GPCP** `GPCPDAY_3_2_precip`, `…probability_liquid_phase` | merged satellite + gauge analysis, 0.5° daily | | longest consistent global record; coarse, smooths extremes |
| MERRA-2 `PRECTOT`, `PRECTOTCORR`; POWER `PRECTOTCORR`, `IMERG_PRECTOT` | see [Weather](Variables-Weather-Clouds-Radiation) | | |

Unit note: 1 kg m⁻² of water = 1 mm. The app converts rates to mm per month.

---

## 2. Land surface models (GLDAS, NLDAS, FLDAS, NCA-LDAS)

### Capture
None of these quantities (root-zone soil water, runoff, evapotranspiration, snow water) is
measured over whole regions. A **land surface model** computes them cell by cell, driven by
observed **forcing** (precipitation, radiation, temperature, humidity, wind, pressure):

| System | Coverage | Models | Forcing | Steps / versions |
|---|---|---|---|---|
| **GLDAS** (Global LDAS) | global land, 0.25° (`025`) or 1° (`10`) | Noah (`NOAH`), Catchment (`CLSM`) | v2.0: Princeton reanalysis forcing 1948–2014; v2.1: model + observation mix 2000–present; CLSM v2.2 `DA1` assimilates **GRACE** water storage | `3H` 3-hourly, `M` monthly, `D` daily |
| **NLDAS-2** (North America) | USA/southern Canada, 0.125° | Noah, Mosaic (`MOS`), VIC; `FORA` = the forcing itself | NARR reanalysis + CPC rain gauges + radar, GOES radiation | `H` hourly, `M` monthly, 1979– |
| **FLDAS** (Famine Early Warning) | `GL` global 0.1° monthly; `CA` Central Asia 0.01° daily (Noah-MP) | Noah 3.6, Noah-MP | rainfall **CHIRPS** (satellite + stations) with MERRA-2 (`C`) or GDAS and preliminary CHIRPS (`CP`, more recent) | drought/food-security monitoring |
| **NCA-LDAS** | USA 0.125°, daily | Noah 3.3 | NLDAS forcing + **assimilated** satellite soil moisture, snow, irrigation data | US National Climate Assessment |

### Statistics
`_tavg` time average over the output step, `_inst` value at the end of the step, `_acc`
accumulated over the 3-hour step (the app multiplies by 8 × days for a monthly total).
Monthly products are means of the 3-hourly/hourly output. Fluxes in kg m⁻² s⁻¹ (= mm s⁻¹),
energy fluxes in W m⁻², NLDAS hourly/monthly water amounts in kg m⁻² per step.

### Interpretation
Good for **seasonal cycles and inter-annual anomalies**; long-term trends are sensitive to
changes in the forcing (e.g. GLDAS 2.1 switches data sources) – prefer one consistent
version, and GLDAS 2.0 or NLDAS for long records. Values are model output, not
observations.

### Variables (same names across the systems; spelling varies)
| Group | Variables | Meaning | Unit |
|---|---|---|---|
| Forcing (input) | `Rainf_f`, `Tair_f`, `Qair_f`, `Psurf_f`, `Wind_f`, `SWdown_f`, `LWdown_f`, `Tair_f_max/min`; NLDAS FORA: `Rainf`, `CRainf`(`_frac`), `Tair`, `Qair`, `PSurf`, `Wind_E`, `Wind_N`, `SWdown`, `LWdown`, `CAPE`, `PotEvap` | total precipitation, air temperature, specific humidity, pressure, wind, incoming solar and thermal radiation, convective rain (fraction), convective available potential energy (storm energy) | kg m⁻² s⁻¹, K, kg kg⁻¹, Pa, m s⁻¹, W m⁻², J kg⁻¹ |
| Precipitation split | `Rainf`, `Snowf` | rain / snowfall | kg m⁻² s⁻¹ |
| Evaporation | `Evap` (total evapotranspiration), `ECanop` (from wet leaves), `TVeg`/`Tveg` (plant transpiration), `ESoil` (bare soil), `EvapSnow`, `SubSnow` (sublimation), `PotEvap` (potential = if water were unlimited) | how much water returns to the air; Evap ≪ PotEvap means water stress | kg m⁻² s⁻¹ or W m⁻² |
| Runoff | `Qs` (surface/storm runoff), `Qsb` (baseflow from groundwater), `Qsm` (snowmelt), `Streamflow` (routed river flow, m³ s⁻¹) | where rain goes when it does not evaporate – the trail's step "River" | kg m⁻² s⁻¹ (`_acc`: kg m⁻² per 3 h) |
| Soil moisture | `SoilMoi0_10cm`…`SoilMoi100_200cm`, `SoilM_*`, `SoilMoist*`, `SMLiq_*` (liquid only), `RootMoist`, `SoilMoist_S/RZ/P` (surface / root zone / profile), `SMAvail_*` (% of plant-available capacity), VIC `SoilM_layer1–3`, `SoilM_total` | water stored in soil layers | kg m⁻² (= mm in that layer) or m³ m⁻³ |
| Soil temperature | `SoilTMP*`, `SoilTemp*`, `SoilT_*`, `SoilT_layer*` | per depth layer | K |
| Snow | `SWE` (snow water equivalent), `SnowDepth`, `SnowCover`/`SnowFrac`, `SnowT` | water stored as snow – feeds rivers in spring | kg m⁻², m, 0–1, K |
| Water storage | `CanopInt` (water on leaves), `GWS` (groundwater, CLSM), `TWS` (terrestrial water storage = soil + snow + canopy + groundwater) | TWS is what GRACE measures | kg m⁻², mm |
| Energy | `Swnet`/`SWnet`, `Lwnet`/`LWnet` (net radiation), `Qh` (sensible heat), `Qle` (latent heat = evaporation energy), `Qg` (ground heat), `Qf` (snow phase change), `AvgSurfT`, `RadT` (+`_max`/`_min`), `Albedo` | surface energy balance | W m⁻², K, % |
| Human/flood (NCA-LDAS) | `IrrigatedWater`, `FloodedArea`, `FloodedFrac` | irrigation water applied; flooded area / fraction | kg m⁻² s⁻¹, m², 0–1 |

### Related soil-water products
| Id | Capture | Meaning / interpretation |
|---|---|---|
| `GRACEDADM_CLSM025GL_7D` / `…0125US_7D`: `gws_inst`, `rtzsm_inst`, `sfsm_inst` | GRACE/GRACE-FO satellites measure Earth's gravity changes = changes of total water mass; assimilated into the Catchment model; weekly | **percentiles** (0–100 %) of groundwater, root-zone and surface soil moisture relative to the long-term record of the same week. Drought monitor scale: ≤ 2 % exceptional, ≤ 5 % extreme, ≤ 10 % severe, ≤ 20 % moderate, ≤ 30 % abnormally dry |
| `SMERGE_RZSM0_40CM_2_0_RZSM`, `…_CCI_ano` | NLDAS Noah root-zone moisture merged with ESA CCI satellite surface soil moisture; daily 0.125° (USA) | 0–40 cm soil moisture (m³ m⁻³) and its anomaly from the CCI record |
| `M2T1NXLND_5_12_4_GWETTOP` | MERRA-2 land model | surface soil wetness 0 (dry) – 1 (saturated) |

---

## 3. SWOT rivers and lakes (Hydrocron, 277 fields)

### Capture
SWOT (Surface Water and Ocean Topography, NASA/CNES, launched December 2022, science orbit
since July 2023, 21-day repeat) carries **KaRIn**, a Ka-band radar interferometer: two
antennas 10 m apart measure the water surface height across a 120 km swath. Rivers wider
than about 100 m and lakes larger than about 6 ha are observed. Data are aggregated to
**reaches** (~10 km river sections), **nodes** (every ~200 m) of the SWORD river database
and **lakes** of the Prior Lake Database (PLD). Hydrocron turns the per-pass shapefiles
into time series.

### Statistics
Each value is one overpass (one point in time): pixel heights are averaged over the
node/reach/lake with outlier rejection. Uncertainties: `_u` total, `_r_u` random part.
Discharge is not measured; it is **estimated** by flow-law algorithms from height, width
and slope.

### Fields
| Group | Fields | Meaning |
|---|---|---|
| Identity & time | `reach_id`, `node_id`, `lake_id`, `obs_id`, `time`, `time_tai`, `time_str`, `cycle_id`, `pass_id`, `continent_id`, `range_start_time`, `range_end_time`, `river_name`, `lake_name` | which feature, when (`no_data` = no valid pass) |
| Water surface | `wse` (+`_u`, `_r_u`, `_c` constrained, `_sm` smoothed node, `_std`) | water surface elevation above the geoid (m) – the core measurement |
| Slope | `slope`, `slope2` (+`_u`, `_r_u`) | water surface slope along the reach (m m⁻¹); `slope2` enhanced estimate |
| Size | `width`, `width_c`, `area_total`, `area_detct`, `area_wse`, `d_x_area` (+`_u`) | river width (m), water area (m²), area change vs. reference |
| Discharge (L2) | `dschg_c` consensus, `dschg_m` MetroMan, `dschg_b` BAM, `dschg_h` HiVDI, `dschg_o` MOMMA, `dschg_s` SADS, `dschg_i` SIC4DVar; `dschg_g*` = gauge-constrained versions; each with `_u` (uncertainty), `sf` (fractional systematic uncertainty), `_q` (quality) | river discharge estimates (m³ s⁻¹); spread between algorithms shows uncertainty |
| Discharge (L4 SoS) | `sos_consensus_q`, `sos_hivdi_q`, `sos_metroman_q`, `sos_momma_q`, `sos_sad_q`, `sos_sic4dvar_q`, `sos_lakeflow_q`, `swot_discharge_reanalysis` | improved discharge from the "Sword of Science" processing (collection `SWOT_L2_HR_RiverSP_2.0`) |
| Lake storage | `ds1_l`, `ds1_q`, `ds2_l`, `ds2_q` (+`_u`) | storage change by two methods (linear / quadratic) (m³) |
| Quality | `reach_q`, `node_q`, `quality_f`, `qual_f_b`, `*_q_b` (bitwise flags), `dark_frac` (dark water fraction), `ice_clim_f`, `ice_dyn_f` (ice flags), `partial_f`, `xovr_cal_q`, `n_good_nod`, `n_good_pix`, `obs_frac_n`, `layovr_val`, `rdr_sig0` (radar backscatter) | **always filter**: quality 0 = good, 1 = suspect, 2 = degraded, 3 = bad |
| Geometry | `p_lat`, `p_lon`, `lat`, `lon` (+`_u`), `node_dist`, `loc_offset`, `xtrk_dist` (distance from nadir), `flow_angle`, `geometry` | position |
| Corrections applied | `geoid_hght`, `geoid_slop`, `solid_tide`, `load_tidef`, `load_tideg`, `pole_tide`, `dry_trop_c`, `wet_trop_c`, `iono_c`, `xovr_cal_c` | geoid height, tides, troposphere, ionosphere, crossover calibration (m) – for experts |
| Prior database | `p_*` (e.g. `p_wse`, `p_width`, `p_length`, `p_maf` mean annual flow, `p_dam_id`, `p_n_ch_max`, `p_ref_area`, `p_storage`, `p_res_id`), `n_reach_up/dn`, `rch_id_up/dn`, `overlap`, `n_overlap` | static reference values from SWORD / PLD |
| Provenance | `crid`, `sword_version`, `PLD_version`, `collection_shortname`, `collection_version`, `granuleUR`, `ingest_time` | product version |

**Interpretation:** the record starts mid-2023 – far too short for climate trends, but good
for seasonal water level and discharge. Missing values are `-999999999999.0`.

---

## 4. Ocean biology (NOBM)

**Capture:** the NASA Ocean Biogeochemical Model (circulation + nutrients + four
phytoplankton groups) assimilates satellite chlorophyll (SeaWiFS, MODIS-Aqua, VIIRS);
daily global fields, version R2017.

| Id (`NOBM_DAY_R2017_…`) | Meaning | Unit |
|---|---|---|
| `tot` | total chlorophyll (proxy for phytoplankton biomass) | mg m⁻³ |
| `dia`, `coc`, `cya`, `chl` | diatoms, coccolithophores, cyanobacteria, chlorophytes | mg m⁻³ chlorophyll |
| `rno` | nitrate | µmol L⁻¹ |
| `irn` | dissolved iron (partly delivered by **dust** deposition) | nmol L⁻¹ |
| `h` | ocean mixed-layer depth | m |

**Interpretation:** the end of the trail ("River & sea"): iron from dust can fertilise
plankton in iron-limited oceans (Southern Ocean, Pacific). Model output – check against
OB.DAAC satellite chlorophyll (`cmr_collections.py OB_CLOUD`).

---

## 5. Surface and snow albedo (MODIS MCD43A3, AppEEARS, 30 layers)

### What it is
**Albedo** = fraction of sunlight a surface reflects (0 = black, 1 = white). Fresh snow
≈ 0.8–0.9, old or dirty snow 0.4–0.6, forest ≈ 0.1, desert ≈ 0.3. Soot and dust deposited on
snow lower its albedo → more absorbed sunlight → faster melt (the glacier step of the trail).

### Capture
MODIS on Terra and Aqua observe each spot from many angles over 16 days. A BRDF model
(how reflection depends on sun and view angle) is fitted to these observations and
integrated to albedo. 500 m, daily product (16-day window weighted towards the 9th day).
Scale factor 0.001 (AppEEARS usually applies it); fill value 32767.

### Layers
| Layer | Meaning |
|---|---|
| `Albedo_BSA_Band1`–`Band7` | **black-sky** albedo (direct sunlight only, sun at local noon) for MODIS bands 1–7 (red, NIR, blue, green, 1.2, 1.6, 2.1 µm) |
| `Albedo_WSA_Band1`–`Band7` | **white-sky** albedo (completely diffuse light, e.g. overcast) |
| `Albedo_BSA/WSA_vis`, `_nir`, `_shortwave` | broadband albedo: visible 0.3–0.7 µm, near-infrared 0.7–5 µm, shortwave 0.3–5 µm |
| `BRDF_Albedo_Band_Mandatory_Quality_*` | 0 = full BRDF inversion (best), 1 = magnitude inversion (backup), 255 = fill |

**Interpretation:** real albedo ("blue-sky") lies between black- and white-sky, depending
on the share of diffuse light. For snow darkening use `Albedo_WSA_shortwave` (or `_vis`,
where soot acts most) over glacier pixels, quality 0 only, and compare the same months each
year. Cloud and polar night cause gaps.
