# Variables: Air Pollutants and Aerosols

Part of the [Variables Guide](Variables-Guide) (capture types, statistics and reading rules
are explained there). Every id is listed in the [Variables Index](Variables-Index).

Sources in `all_vars`: Giovanni (`M2T1NXAER`, `M2T1NXADG`, `OMSO2e`, `OMNO2d`, `OMHCHOd`,
`OMAERUVd`, `OMTO3d/e`, `OMDOAO3e`, `OMUVBd`, `OCO2_GEOS_L3CO2_DAY`),
`cmr_variables`/`harmony_variables M2TMNXAER` (103), `opendap_variables OMAERUVd` (15),
POWER (`AOD_*`, `TO3`).

---

## 1. The two main sources

### 1.1 MERRA-2 aerosols (`M2TMNXAER` monthly, `M2T1NXAER` hourly, `M2T1NXADG`)
- **Capture:** NASA's GEOS model with the GOCART aerosol module simulates five aerosol
  types (sulfate, black carbon, organic carbon, dust, sea salt) from emission inventories,
  winds, chemistry, rain-out and settling. Every 3 hours the model's **total** aerosol
  optical depth is corrected towards satellite and ground measurements (AVHRR over ocean,
  MODIS Terra/Aqua from 2000, MISR over bright deserts 2000–2014, AERONET stations).
  Grid 0.5° × 0.625°, 1980–present.
- **Statistics:** hourly values (`T1`); monthly products (`TM`) are the mean of all hours of
  the month. `Var_X` in the monthly file is the variance of the hourly `X` within the month.
- **Interpretation:** only the *total* optical depth is pinned to measurements. The split
  into species, the mass, and surface concentrations are **model estimates**. Their trends
  partly reflect the emission inventory (e.g. Chinese SO₂ cuts after 2006 are in the
  inventory). Steps around 2000 (start of MODIS assimilation) are system changes, not
  real trends. The tag `__ENSEMBLE__` in the long names of OC, SO₂, SO₄ and DMS is part of
  NASA's official name; it does not change meaning or unit.

### 1.2 OMI on Aura (`OM…` products)
- **Capture:** the Ozone Monitoring Instrument (Dutch–Finnish, on NASA's Aura satellite,
  since October 2004, overpass ~13:45 local) measures sunlight scattered back from Earth
  between 270 and 500 nm. Each gas has a fingerprint in this spectrum; algorithms fit the
  fingerprints to get a slant column, then convert it to a vertical column with an *air
  mass factor* (depends on clouds, surface brightness, gas height). Since 2007/2008 a
  blockage ("row anomaly") makes part of the swath unusable, so daily coverage dropped.
- **Statistics:** L3 daily grids (`d` = 1° or 0.25° mean, `e` = 0.25° "best pixel"
  selection); cloudy, high-angle and bad pixels are filtered before gridding.
- **Interpretation:** single days are noisy; monthly means are reliable. Negative values
  (noise around zero) are legitimate and must be kept when averaging.

---

## 2. Sulfur

### What it is
Sulfur reaches the air mainly as **sulfur dioxide (SO₂)**, a colourless, pungent gas.
- **Sources:** burning sulfur-containing coal and heavy oil (power plants, industry), metal
  smelting, ships (heavy fuel oil; since 2020 limited to 0.5 % sulfur), volcanoes
  (eruptions and continuous degassing), and the ocean via **DMS**.
- **Fate:** within 1–2 days SO₂ is oxidised (by OH in air, by H₂O₂/O₃ inside cloud droplets)
  to **sulfate (SO₄²⁻)**, i.e. sulfuric-acid particles. Sulfate lives about a week and
  travels 1000+ km. Both are removed by **dry deposition** (settling onto surfaces) and
  **wet deposition** (rain/snow) – the origin of *acid rain* that damaged forests and lakes
  in Europe and eastern North America.
- **Effects:** SO₂ irritates the airways; sulfate is a main part of PM2.5. Sulfate
  scatters sunlight and makes clouds brighter (more, smaller droplets) → **cooling**,
  partly masking greenhouse warming.
- **Trends to expect:** strong declines in Europe and North America since the 1980s (clean
  air laws, scrubbers); China falling since ~2007; India rising for most of the satellite era.

**DMS (dimethyl sulfide)** is made by marine phytoplankton. Over remote oceans it is the
main sulfur source; it oxidises to SO₂ and methanesulfonic acid and helps form clouds.

### Variables
| Id | Quantity | Unit | Capture | Interpretation |
|---|---|---|---|---|
| `SO2CMASS` | SO₂ column mass | kg m⁻² (app: mg m⁻²) | MERRA-2 model (emission inventory + chemistry) | total SO₂ above an area |
| `SO2SMASS` | SO₂ surface concentration | kg m⁻³ (app: µg m⁻³) | MERRA-2, lowest model layer | what people breathe; strongly local |
| `SO4CMASS` | sulfate column mass | kg m⁻² | MERRA-2 | regional sulfate load, includes transported sulfate |
| `SO4SMASS` | sulfate surface concentration | kg m⁻³ | MERRA-2 | PM2.5 sulfate |
| `SUEXTTAU` / `SUSCATAU` | sulfate extinction / scattering optical depth at 550 nm | 1 | MERRA-2 | how much sunlight sulfate removes (almost all by scattering → cooling) |
| `SUANGSTR` | sulfate Ångström exponent (470–870 nm) | 1 | MERRA-2 | particle size; sulfate is fine (≈ 1.5–2) |
| `SUFLUXU` / `SUFLUXV` | column sulfate transport, eastward / northward | kg m⁻¹ s⁻¹ | MERRA-2 winds × mass | positive = towards east / north; shows where sulfate is exported |
| `DMSCMASS` / `DMSSMASS` | DMS column / surface | kg m⁻² / kg m⁻³ | MERRA-2 (ocean emission model) | natural marine sulfur; high over productive oceans |
| `OMSO2e_003_ColumnAmountSO2` | SO₂ column in the planetary boundary layer | DU (1 DU = 2.69·10¹⁶ molecules cm⁻²) | **OMI measurement**, principal-component algorithm, 0.25° best pixel | real observation of near-surface SO₂ pollution; noise ≈ 0.5 DU per pixel, so use monthly means; large point sources and volcanoes stand out |

---

## 3. Black carbon (soot)

### What it is
Tiny particles of almost pure carbon from **incomplete combustion**: diesel engines,
coal and wood stoves, open biomass burning, gas flaring, shipping. Lifetime about a week.
Black carbon **absorbs** sunlight and warms the air layer it sits in. Deposited on snow and
ice it darkens the surface (lower albedo) and accelerates melt – a key mechanism for
Himalayan and Alpine glaciers and the Arctic. Part of PM2.5; strongly linked to heart and
lung disease.

### Variables
| Id | Quantity | Unit | Interpretation |
|---|---|---|---|
| `BCCMASS` | BC column mass | kg m⁻² | soot load of the whole column |
| `BCSMASS` | BC surface concentration | kg m⁻³ | soot exposure near ground |
| `BCEXTTAU` / `BCSCATAU` | extinction / scattering AOD 550 nm | 1 | the difference (extinction − scattering) is the **absorption** → warming |
| `BCANGSTR` | Ångström exponent | 1 | fine particles (≈ 1) |
| `BCFLUXU` / `BCFLUXV` | column transport east / north | kg m⁻¹ s⁻¹ | e.g. transport from the Indo-Gangetic Plain towards the Himalaya |

All from MERRA-2 (model + total-AOD assimilation). There is no direct satellite
measurement of BC mass; OMI's absorption optical depth (§7) is the closest observation.

---

## 4. Organic carbon

### What it is
Carbon-containing particles: **primary** from biomass burning, cooking, traffic,
and **secondary organic aerosol** formed when gases (VOCs) from trees (isoprene,
terpenes) and from human sources oxidise. Mostly scatters light; a part ("brown carbon")
absorbs in the UV. Major component of wildfire smoke.

### Variables
`OCCMASS` column mass · `OCSMASS` surface concentration · `OCEXTTAU`/`OCSCATAU`
extinction/scattering AOD 550 nm · `OCANGSTR` Ångström exponent · `OCFLUXU`/`OCFLUXV`
transport. MERRA-2; units and reading as for black carbon. Seasonal peaks follow fire
seasons (e.g. Amazon Aug–Oct, boreal summer, Southeast Asia March–April).

---

## 5. Dust

### What it is
Mineral particles lifted by strong winds from dry, bare ground: Sahara (about half of the
world's dust), Middle East, Thar, Taklamakan/Gobi, Australia, and agricultural land.
Particles are large (coarse); big ones fall out within hours, small ones travel thousands of
km (Sahara → Amazon, Caribbean, Alps). Dust scatters and absorbs sunlight, seeds ice in
clouds, fertilises oceans (iron) and the Amazon (phosphorus), and darkens snow
(Saharan-dust events turn Alpine snow orange). Lifetime days to weeks.

### Variables
| Id | Quantity | Note |
|---|---|---|
| `DUCMASS`, `DUSMASS` | column mass, surface concentration | all sizes |
| `DUCMASS25`, `DUSMASS25` | same, particles < 2.5 µm (PM2.5) | health-relevant fraction |
| `DUEXTTAU`, `DUSCATAU` | extinction, scattering AOD 550 nm | |
| `DUEXTT25`, `DUSCAT25` | same for PM2.5 dust | |
| `DUSCATFM` (`M2T1NXADG`) | scattering AOD of dust < 1 µm (PM1.0) | finest fraction |
| `DUANGSTR` | Ångström exponent | ≈ 0–0.5: coarse particles → a low value means dust |
| `DUFLUXU`, `DUFLUXV` | column transport east / north | direction of dust export |

MERRA-2 model; dust emission depends on modelled wind and soil wetness, so single
storms may be misplaced, while seasons and years are robust.

---

## 6. Sea salt

Salt particles from bursting bubbles of breaking waves; amount rises steeply with wind
speed. Large and short-lived; dominant aerosol over remote oceans and important cloud
condensation nuclei. Variables: `SSCMASS`, `SSSMASS` (all sizes), `SSCMASS25`,
`SSSMASS25` (PM2.5), `SSEXTTAU`, `SSSCATAU`, `SSEXTT25`, `SSSCAT25`, `SSANGSTR`,
`SSFLUXU`, `SSFLUXV`. MERRA-2; read like dust. Mainly a background term for coastal
regions.

---

## 7. Aerosol optics – total and observed

### Concepts
- **Aerosol optical depth (AOD, τ)** – how much a vertical beam of light is weakened by
  particles: transmission = e^(−τ). τ < 0.1 very clean, 0.1–0.3 normal, > 0.5 hazy,
  > 1 heavy smoke/dust. Dimensionless.
- **Extinction = scattering + absorption.** **Single-scattering albedo (SSA)** =
  scattering / extinction: 1 = purely scattering (sulfate, sea salt), < 0.9 = strongly
  absorbing (soot, smoke, dust in UV).
- **Ångström exponent** – how fast AOD falls with wavelength: ≈ 0 coarse (dust, sea salt),
  > 1.5 fine (pollution, smoke).
- **UV Aerosol Index (UVAI)** – compares measured UV brightness at 354/388 nm with that of a
  clean atmosphere. **Positive = UV-absorbing particles** (smoke, dust), increasingly so the
  higher they are; ≈ 0 for clouds and non-absorbing particles; works over clouds and bright
  deserts where AOD retrievals fail. Not a concentration: the same smoke gives a higher
  UVAI when lifted higher.

### Variables
| Id | Source | Unit | Capture / statistics | Interpretation |
|---|---|---|---|---|
| `TOTEXTTAU`, `TOTSCATAU` | MERRA-2 | 1 | sum of the five species; assimilated with satellite + AERONET AOD | best long, gap-free AOD record (1980–) |
| `TOTANGSTR` | MERRA-2 | 1 | | fine vs coarse mix |
| `OMAERUVd_003_UVAerosolIndex` | OMI | 1 | OMAERUV algorithm, 1° daily | smoke and dust plumes; > 1 notable, > 3 heavy |
| `OMTO3d_003_UVAerosolIndex` | OMI | 1 | by-product of the TOMS ozone algorithm (360/331 nm) | same idea, older algorithm; use OMAERUVd for aerosol |
| `OMAERUVd_003_FinalAerosolOpticalDepth354/388/500` | OMI | 1 | retrieved at 354/388 nm with assumed aerosol type and height; 500 nm extrapolated | UV-based AOD; larger uncertainty than visible AOD |
| `OMAERUVd_003_FinalAerosolAbsOpticalDepth354/388/500` | OMI | 1 | absorption part of AOD | observed proxy for soot/smoke/dust absorption |
| `OMAERUVd_003_FinalAerosolSingleScattAlb354/388/500` | OMI | 1 | SSA | < 0.9 absorbing |
| `CloudFraction`, `CloudOpticalDepth` (OMAERUVd file) | OMI | 1 | ancillary | use to reject cloudy days |
| `AOD_55`, `AOD_84` (POWER) | MERRA-2 via POWER | 1 | AOD at 0.55 / 0.84 µm | |
| `AOD_55_ADJ` (POWER) | | 1 | adjusted for POWER's solar calculation | |

Ground truth: AERONET sun photometers (`aeronet_sites.py`, ~1700 sites) measure AOD
directly; use them to check a region.

---

## 8. Nitrogen dioxide (NO₂)

**What:** brown, toxic gas from high-temperature combustion (traffic, power plants,
industry, ships), plus lightning and soils. Lifetime only hours, so it marks emission
sources sharply (cities, highways, power plants). It produces ozone and nitrate particles
and contributes to acid deposition.

| Id | Quantity | Capture | Interpretation |
|---|---|---|---|
| `OMNO2d_003_ColumnAmountNO2TropCloudScreened` | tropospheric NO₂ column, molecules cm⁻² | OMI, 0.25° daily, pixels with cloud fraction < 30 % only | the pollution signal (~10¹⁵ clean, > 10¹⁶ polluted); COVID-19 lockdown dips are visible |
| `OMNO2d_003_ColumnAmountNO2CloudScreened` | total column (troposphere + stratosphere) | same | includes a smooth stratospheric background; use the tropospheric one for pollution |

---

## 9. Formaldehyde (HCHO)

**What:** short-lived (hours) intermediate of the oxidation of volatile organic
compounds – mostly isoprene from trees, plus fires and industry. It is the satellite
proxy for VOC emissions and helps decide whether ozone formation is NOx- or VOC-limited.

`OMHCHOd_003_key_science_data_column_amount` – HCHO column, molecules cm⁻²; OMI (SAO
algorithm), daily, weighted mean on 0.1°. Noisy; use monthly or seasonal means.

---

## 10. Ozone (O₃) – total column

**What:** ~90 % of ozone is in the stratosphere (the "ozone layer", 15–35 km), which absorbs
harmful UV-B. Near the ground ozone is a pollutant formed from NOx and VOCs in sunlight. A
total column cannot separate the two. **Dobson Unit (DU):** 1 DU = 0.01 mm of pure ozone at
standard conditions; global mean ≈ 300 DU, "ozone hole" < 220 DU. The ozone layer is
slowly recovering after the Montreal Protocol.

| Id | Capture | Note |
|---|---|---|
| `OMTO3d_003_ColumnAmountO3` (1°), `OMTO3e_003_ColumnAmountO3` (0.25°) | OMI, TOMS v8 algorithm (continues the TOMS record since 1978) | standard; `RadiativeCloudFraction` = cloud fraction used by the retrieval |
| `OMDOAO3e_003_ColumnAmountO3` | OMI, DOAS algorithm (KNMI) | independent second retrieval; differences of a few DU are normal |
| `AIRS3STD/STM…TotO3_A/_D`, `AIRX3…TotO3_*` | AIRS infrared (9.6 µm band), day/night | works at night and in polar winter, less accurate than UV |
| `M2T1NXSLV_5_12_4_TO3`, `M2IMNXASM_5_12_4_TO3` | MERRA-2 (assimilates satellite ozone) | gap-free |
| `TO3` (POWER) | MERRA-2 via POWER | |

---

## 11. Carbon dioxide (CO₂)

**What:** long-lived greenhouse gas (centuries). Sources: fossil fuels, cement, land-use
change; sinks: ocean and vegetation. Rises ≈ 2–2.5 ppm per year; a seasonal cycle comes
from plant growth (northern maximum in May, minimum in September/October).

`OCO2_GEOS_L3CO2_DAY_10r_XCO2` – column-averaged dry-air mole fraction of CO₂ (mol mol⁻¹;
app: ppm). **Capture:** OCO-2 (since 2014) measures oxygen and CO₂ absorption lines in
reflected sunlight; these soundings are **assimilated** into the GEOS model, giving
gap-free daily maps at 0.5° × 0.625°. **Interpretation:** the app's positive control (demo
V) – a correct tool must find the well-known rise. Regional differences are small (a few
ppm) compared with the trend.

---

## 12. Surface UV (OMUVBd)

**What:** ultraviolet radiation reaching the ground at local noon, computed from OMI ozone,
clouds and surface reflectivity with a radiative transfer model.

| Id | Quantity | Unit |
|---|---|---|
| `OMUVBd_003_UVindex` | UV index (WHO scale: 0–2 low … ≥ 11 extreme) | 1 |
| `OMUVBd_003_ErythemalDoseRate` | sunburn-weighted irradiance at noon | mW m⁻² |
| `OMUVBd_003_ErythemalDailyDose` | sunburn-weighted daily dose | J m⁻² |
| `OMUVBd_003_Irradiance305/310/324/380` | spectral irradiance at 305/310/324/380 nm | mW m⁻² nm⁻¹ |

**Interpretation:** OMI UV is biased **high** where absorbing aerosol sits near the ground
(polluted cities, smoke), because that aerosol is not fully accounted for. Shorter
wavelengths (305 nm) react most to ozone. POWER's all-sky UVA/UVB/UV-index parameters are
on the [Weather, Clouds and Radiation](Variables-Weather-Clouds-Radiation) page.
