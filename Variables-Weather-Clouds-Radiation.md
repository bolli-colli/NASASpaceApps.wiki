# Variables: Weather, Clouds and Radiation

Part of the [Variables Guide](Variables-Guide). Every id is listed in the
[Variables Index](Variables-Index).

Sources in `all_vars`: Giovanni (`AIRS3STD`, `AIRS3STM`, `AIRX3STD`, `AIRX3STM`,
`M2T1NXSLV`, `M2T1NXRAD`, `M2T1NXFLX`, `M2IMNXASM`, `M2I1NXLFO`, `M2T1NXLFO`, `M2SDNXSLV`,
`M2IMNPASM`), POWER (1388 parameters), NCEI `global-summary-of-the-month` (133 data types).

---

## 1. AIRS – infrared sounder on Aqua (112 + 105 ids)

### Capture
AIRS (Atmospheric Infrared Sounder, on NASA's Aqua satellite since May 2002) measures the
infrared spectrum in 2378 channels. Each channel "sees" a different height, so the
spectrum gives profiles of temperature, water vapour, ozone and cloud properties. Clouds
are removed statistically with "cloud clearing" over 3 × 3 footprints (~45 km).
- **`AIRS3…` = AIRS-only** retrieval; **`AIRX3…` = AIRS + AMSU** (microwave sounder that
  helps in cloudy scenes; AMSU channels degraded over time, so the AIRS-only product
  carries the long record). Versions `006` and the newer `7_0` (AIRS-only).
- **`_A` ascending = day (~13:30 local), `_D` descending = night (~01:30 local).**

### Statistics
L3 standard product: all good-quality L2 retrievals of a day falling into a 1° × 1° cell
are averaged, separately for day and night orbits (`STD` = daily). `STM` = monthly mean of
the daily grids. Cells with too few good retrievals stay empty, so very cloudy regions have
gaps and a **clear-sky bias** (values describe the cloud-free part of the cell).

### Variables
| Variable | Meaning | Unit | Interpretation |
|---|---|---|---|
| `SurfAirTemp` | air temperature just above the surface | K | day − night difference shows diurnal range; trend = warming |
| `SurfSkinTemp` | temperature of the surface itself (land, sea, ice) | K | hotter than air on sunny days |
| `RelHumSurf` | relative humidity at the surface | % | |
| `H2O_MMR_Surf` | water vapour mass mixing ratio at the surface | g kg⁻¹ | absolute humidity |
| `TotH2OVap` | total column water vapour (precipitable water) | kg m⁻² (= mm) | rises ≈ 7 % per °C warming |
| `TotO3` | total ozone column | DU | see [Air Pollutants](Variables-Air-Pollutants-and-Aerosols#10-ozone-o-total-column) |
| `CloudFrc` | fraction of the cell covered by cloud | 0–1 | |
| `CloudTopPres` / `CloudTopTemp` | pressure / temperature at the cloud top | hPa / K | low pressure & cold top = high, deep cloud |
| `OLR` | outgoing longwave radiation at the top of atmosphere | W m⁻² | Earth's heat loss to space; low OLR = high cold clouds (tropical convection) |
| `ClrOLR` | OLR the scene would have without clouds | W m⁻² | OLR − ClrOLR = cloud longwave effect |
| `TropPres` / `TropTemp` / `TropHeight` | pressure / temperature / height of the tropopause | hPa / K / m | rising tropopause is a fingerprint of warming |

---

## 2. MERRA-2 meteorology (reanalysis)

### Capture and statistics
NASA's GEOS model, corrected every 6 hours with radiosondes, aircraft, satellite radiances,
winds etc. 0.5° × 0.625°, hourly, 1980–present. Product letters: `T1` hourly time
averages, `I1` hourly instantaneous, `IM` monthly mean of instantaneous fields, `SD` daily
statistics (max/mean/min of the hours). See the
[Guide](Variables-Guide#4-reading-an-id) for the naming scheme.

**Interpretation:** temperature, wind, humidity and pressure are tightly constrained by
observations → reliable trends. Clouds, precipitation and surface fluxes are more model
dependent. `PRECTOTCORR` is corrected with gauge-based precipitation and is the one to use.

| Id | Product | Meaning | Unit |
|---|---|---|---|
| `T2M`, `T10M` | SLV, ASM | air temperature at 2 m / 10 m | K |
| `T2MMAX`, `T2MMEAN`, `T2MMIN` | SDNXSLV | daily max / mean / min of hourly 2 m temperature | K |
| `TS` | SLV | surface skin temperature | K |
| `TLML`, `QLML`, `SPEEDLML` | I1NXLFO | temperature, specific humidity, wind speed in the lowest model layer over land | K, 1, m s⁻¹ |
| `QV2M`, `QV10M` | ASM | specific humidity at 2 / 10 m | kg kg⁻¹ |
| `TQV` | SLV | total precipitable water vapour | kg m⁻² |
| `PS` | SLV | surface pressure | Pa |
| `U10M`, `V10M`, `U50M`, `V50M` | SLV | east / north wind at 10 / 50 m | m s⁻¹ |
| `ULML`, `VLML`, `SPEED`, `SPEEDMAX` | FLX | surface wind components, mean and max. speed | m s⁻¹ |
| `CLDTMP` | SLV | cloud top temperature | K |
| `CLDTOT`, `CLDLOW`, `CLDMID`, `CLDHGH` | RAD | total / low / middle / high cloud fraction | 0–1 |
| `SWGDN`, `SWGDNCLR` | RAD, LFO | sunlight reaching the surface (all-sky / clear-sky) | W m⁻² |
| `SWGNT`, `LWGNT`, `LWGAB` | RAD, LFO | net shortwave, net longwave, absorbed longwave at surface | W m⁻² |
| `ALBEDO`, `ALBVISDF`, `ALBNIRDF` | RAD | surface albedo (total, visible diffuse, near-IR diffuse) | 0–1 |
| `EMIS` | RAD | surface emissivity | 0–1 |
| `EFLUX`, `HFLUX` | FLX | latent (evaporation) and sensible heat flux | W m⁻² |
| `EVAP` | FLX | evaporation | kg m⁻² s⁻¹ |
| `PRECTOT`, `PRECTOTCORR` | FLX | total precipitation (model / gauge-corrected) | kg m⁻² s⁻¹ (app: mm month⁻¹) |
| `TO3` | SLV, ASM | total ozone | DU |
| `TROPT`, `TROPQ` | ASM | tropopause temperature and humidity | K, kg kg⁻¹ |
| `DISPH` | ASM | zero-plane displacement height (effective height of the "floor" for wind over vegetation/buildings) | m |
| `PHIS` | IMNPASM | surface geopotential (÷ 9.81 = terrain height); constant | m² s⁻² |

---

## 3. NASA POWER – 1388 parameters (113 base quantities)

### Capture
POWER (Prediction Of Worldwide Energy Resources) repackages NASA data for agriculture
(`AG`), renewable energy (`RE`) and buildings (`SB`). **Meteorology** comes from MERRA-2
(0.5° × 0.625°); **solar and longwave radiation and clouds** from CERES (SYN1deg, 1°) and,
for earlier years, GEWEX SRB. Point values are the containing grid cell. Times are local
solar time by default.

### Statistics (suffixes)
| Suffix | Meaning |
|---|---|
| none | mean of the period (day, month, year, or long-term climatology) |
| `_00` … `_23` | mean value at that hour of the day (diurnal cycle) |
| `_HR` | request name for the whole 24-hour set |
| `_MAX`, `_MIN` | highest / lowest value of the period |
| `_MAX_AVG`, `_MIN_AVG` | mean of the daily maxima / minima |
| `_RANGE` | maximum − minimum (hourly) |
| `_SD` | standard deviation |
| `_DAY`, `_NIGHT` | daytime / night-time mean |
| `_ADJ` | adjusted using CERES source data |

### Base quantities
| Group | Parameters | Meaning / interpretation |
|---|---|---|
| Temperature | `T2M`, `T10M`, `TS`, `TS_ADJ`, `TSURF`, `T2MDEW`, `T2MWET`, `TSOIL1`–`TSOIL6` | air at 2/10 m, earth skin, land/snow surface, dew/frost point, wet-bulb (heat-stress), soil layers 1–6 (°C) |
| Humidity | `QV2M`, `QV10M`, `RH2M`, `PW`, `TQV` | specific humidity (g kg⁻¹), relative humidity (%), precipitable water (cm, kg m⁻²) |
| Pressure, density | `PS`, `PSC`, `SLP`, `RHOA`, `PBLTOP` | surface, elevation-corrected, sea-level pressure (kPa); air density (kg m⁻³); boundary-layer top pressure – a low PBL traps pollution |
| Wind | `WS2M`, `WS10M`, `WS50M`, `WSC`, `U2M/V2M`, `U10M/V10M`, `U50M/V50M`, `WD2M`, `WD10M`, `WD50M` | speed, elevation-corrected speed, east/north components, direction (°, from) |
| Surface | `Z0M`, `DISPH`, `FRSNO`, `FRSEAICE`, `SNODP` | roughness length, displacement height, snow cover fraction, sea-ice fraction, snow depth (cm) |
| Precipitation | `PRECTOTCORR` (+`_SUM`, extremes), `IMERG_PRECTOT`, `PRECSNO`, `PRECSNOLAND` | gauge-corrected MERRA-2 total, GPM IMERG total, snowfall (mm day⁻¹) |
| Soil water, evaporation | `GWETTOP`, `GWETROOT`, `GWETPROF`, `SFMC`, `RZMC`, `PRMC`, `EVLAND`, `EVPTRNS` | soil wetness 0–1 (top, root zone, profile), volumetric moisture (m³ m⁻³), land evaporation (mm day⁻¹), evapotranspiration energy (W m⁻²) |
| Solar, all-sky | `ALLSKY_SFC_SW_DWN` (global horizontal), `_SW_DNI` (direct normal), `_SW_DIFF` (diffuse), `_SW_DIRH` (direct horizontal), `_SW_UP` | sunlight at the surface incl. clouds (W m⁻²); basis for solar energy |
| Solar, clear-sky | `CLRSKY_SFC_SW_*` | same if there were no clouds; all-sky ÷ clear-sky = cloud effect |
| Longwave | `ALLSKY_SFC_LW_DWN/UP`, `CLRSKY_SFC_LW_DWN/UP`, `LWLAND`, `SWLAND` | thermal radiation from the sky / emitted by the ground |
| Plant light (PAR) | `ALLSKY_SFC_PAR_TOT/DIFF/DIRH`, `CLRSKY_SFC_PAR_*` | photosynthetically active radiation 400–700 nm |
| UV | `ALLSKY_SFC_UVA`, `_UVB`, `_UV_INDEX` | UV irradiance (W m⁻²) and UV index (W m⁻² × 40) |
| Clearness | `ALLSKY_KT`, `CLRSKY_KT`, `ALLSKY_NKT`, `CLRSKY_NKT` | fraction of top-of-atmosphere sunlight that reaches the ground (0–1); `NKT` sun-angle-independent |
| Top of atmosphere | `TOA_SW_DWN`, `TOA_SW_DNI` | incoming sunlight above the atmosphere (astronomical) |
| Albedo | `ALLSKY_SRF_ALB`, `CLRSKY_SRF_ALB`, `SRF_ALB_ADJ` | reflected ÷ incoming sunlight (0–1) |
| Clouds | `CLOUD_AMT` (+`_DAY`, `_NIGHT`), `CLOUD_OD` | cloud cover (%), cloud optical depth |
| Sun geometry | `SG_SZA_*`, `SG_SAA_*`, `AIRMASS`, `MIDDAY_INSOL`, `PSH` | solar zenith / azimuth angle per hour, relative air mass, insolation at solar noon, peak sun hours |
| Aerosol, ozone | `AOD_55`, `AOD_84`, `AOD_55_ADJ`, `TO3` | see [Air Pollutants](Variables-Air-Pollutants-and-Aerosols) |
| Tropopause | `TROPPB`, `TROPT`, `TROPQ` | pressure, temperature, humidity |
| Degree days | `CDD0`, `CDD10`, `CDD18_3`, `HDD0`, `HDD10`, `HDD18_3`, `GDD4_4`, `GDD7_2`, `GDD10`, `GDD13_3`, `GDD15_6` | cooling / heating degree days above / below the base (°C), growing degree days for crops |
| Day counts | `FROST`, `CLRSKY` | frost days, clear-sky days |

**Interpretation:** POWER is convenient (point CSV, no login) but it is the same MERRA-2 /
CERES data; do not treat it as independent confirmation of MERRA-2.

---

## 4. NOAA Global Summary of the Month (GSOM) – 133 data types

### Capture
Weather stations of GHCN-Daily (global, from 1763) measure daily maximum/minimum
temperature, precipitation, snow, wind, sunshine, soil temperature, pan evaporation.
NOAA quality-controls the daily values and computes monthly summaries per station.

### Statistics
A monthly value is **missing if more than 5 days are missing or flagged, or more than 3
consecutive days** (the `_ATTRIBUTES` column gives the number of missing days, 1–5). Means
are means of daily values; totals are sums; "number of days" counts days above/below a
threshold; extremes are the highest/lowest daily value. Not homogenised – station moves or
instrument changes can create steps (GHCN-Monthly is the bias-corrected product for
temperature and precipitation).

### Data types
| Id | Meaning |
|---|---|
| `TAVG`, `TMAX`, `TMIN` | monthly mean of daily mean / max / min temperature (°C) |
| `EMXT`, `EMNT` | highest max. / lowest min. temperature of the month |
| `DX90`, `DX70`, `DX32` | days with max. > 32.2 °C (90 °F), > 21.1 °C (70 °F), < 0 °C (32 °F) |
| `DT32`, `DT00` | days with min. < 0 °C, < −17.8 °C (0 °F) |
| `PRCP`, `EMXP` | monthly precipitation (mm), highest daily precipitation |
| `DP01`, `DP10`, `DP05`, `DP1X` | days with ≥ 0.25 / 2.54 / 12.7 / 25.4 mm precipitation |
| `SNOW`, `EMSN`, `DSNW` | snowfall total, max. daily snowfall, days with ≥ 25.4 mm snowfall |
| `EMSD`, `DSND` | max. snow depth, days with ≥ 25.4 mm snow depth |
| `HTDD`, `CLDD`, `HDSD`, `CDSD` | heating / cooling degree days (base 18.3 °C), and season-to-date totals |
| `AWND` | mean wind speed (m s⁻¹) |
| `WSF1`, `WSF2`, `WSF5`, `WSFG`, `WSFM` + `WDF*` | highest 1-min, 2-min, 5-s, gust, fastest-mile wind speed + its direction |
| `PSUN`, `TSUN` | percent of possible sunshine, total sunshine minutes |
| `EVAP`, `MNPN`, `MXPN`, `WDMV` | pan evaporation (mm), mean min./max. pan water temperature, wind run over the pan (km) |
| `HNyz`, `HXyz`, `LNyz`, `LXyz`, `MNyz`, `MXyz` | soil temperature: highest min., highest max., lowest min., lowest max., mean min., mean max. – **y** = ground cover (0 unknown, 1 grass, 2 fallow, 3 bare ground, 4 brome grass, 5 sod, 6 straw mulch, 7 grass muck, 8 bare muck), **z** = depth (1 = 5 cm, 2 = 10, 3 = 20, 4 = 50, 5 = 100, 6 = 150, 7 = 180 cm). Example: `MX13` = mean daily max. under grass at 20 cm |
| `TIME` | time of observation |

**Interpretation:** a station is a point – compare with gridded data only as a plausibility
check. Counts of threshold days (`DX90`, `DP1X`) are good indicators of extremes and change
faster than means.
