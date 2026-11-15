# Variables: Soil (SoilGrids and WoSIS)

Part of the [Variables Guide](Variables-Guide). Every id is listed in the
[Variables Index](Variables-Index).

Sources in `all_vars`: `soilgrids_coverages` (only the first property arrived before the
server answered 503; the script now retries – all 14 properties are described here) and
`wosis_fields` (106). Both are by ISRIC – World Soil Information. Soil is the trail step
where deposited sulfur, soot and dust end up; soil properties decide whether it is
buffered, stored or washed out.

---

## 1. WoSIS – measured soil profiles

### Capture
**Soil profiles** (a pit or core, described layer by layer) from about 200 national and
international datasets are standardised by ISRIC. Samples were analysed in laboratories
with many different methods; WoSIS records the method of every value. The "latest" snapshot
holds ~200 000 profiles worldwide, unevenly spread (dense in Europe/USA, sparse in Africa
and Asia). Each profile has a date – but most sites were sampled only once.

### Statistics
None beyond harmonising units and methods: values are single lab measurements per layer
(`…Values` holds the value(s), method and unit).

### Fields
| Type | Fields | Meaning |
|---|---|---|
| `site` | `siteId`, `geom`, `longitude`, `latitude`, `positionalUncertainty`, `countryName`, `region`, `continent`, `profiles` | the location (uncertainty in m) |
| `profile` | `profileId`, `profileCode`, `datasetCode`, `year`, `month`, `day`, `siteId`, `geom`, coordinates, `wrb…`, `fao…`, `usda…`, `site`, `layers` | one sampled pit; soil classification in three systems: **WRB** (World Reference Base, e.g. Cambisol), **FAO** 1974/1988, **USDA** Soil Taxonomy (order, suborder, great group, subgroup) |
| `layer` | `layerId`, `layerName`, `upperDepth`, `lowerDepth`, `layerNumber`, `organicSurface`, `datasetId`, `date`, `licence`, `profile` | one horizon (depth in cm) |
| `layer` – measured properties | see table below | |
| `observation` | `code`, `property`, `procedure`, `unit`, `accuracy`, `profiles`, `layers` | metadata of each property: lab procedure and unit |

| Property code | Measured | Why it matters for the trail |
|---|---|---|
| `orgcValues`, `totcValues`, `orgmValues` | organic carbon, total carbon, organic matter | binds pollutants; soot carbon ends up here |
| `nitkjdValues` | total nitrogen (Kjeldahl) | fertility; N deposition |
| `phaqValues`, `phcaValues`, `phkcValues`, `phnfValues` | pH in water, CaCl₂, KCl, NaF | **acidity** – acid rain lowers pH |
| `tceqValues` | calcium carbonate equivalent | lime **buffers** acid deposition |
| `cecph7Values`, `cecph8Values`, `ececValues` | cation exchange capacity at pH 7 / 8.2, effective CEC | capacity to hold nutrients and buffer acids |
| `elco20/25/50/spValues` | electrical conductivity (1:2, 1:2.5, 1:5 extract, saturated paste) | salinity |
| `phetb1Values`, `phetm3Values`, `phetolValues`, `phptotValues`, `phpwslValues`, `phprtnValues` | phosphorus: Bray-1, Mehlich-3, Olsen, total, water-soluble, P retention | nutrient status (dust brings P) |
| `clayValues`, `siltValues`, `sandValues` | texture (mass %) | fine soils hold water and pollutants |
| `cfgrValues`, `cfvoValues` | coarse fragments (gravimetric / volumetric) | stones |
| `bdfi33lValues`, `bdfiadlValues`, `bdfifmValues`, `bdfiodValues`, `bdwsodValues` | bulk density of the fine earth (at 33 kPa, air-dry, field-moist, oven-dry) and of the whole soil | needed to turn % into stocks (kg m⁻²) |
| `wg0006`…`wg1500Values`, `wv0010`…`wv1500Values` | water retained at 6, 10, 33, 100, 200, 500, 1500 kPa suction (gravimetric / volumetric) | 33 kPa ≈ field capacity, 1500 kPa ≈ wilting point; the difference is plant-available water |

**Interpretation:** real measurements, but one sample is one point at one time; different
lab methods are not fully comparable (check `procedure`). Not a time series.

---

## 2. SoilGrids – global soil maps

### Capture
SoilGrids 2.0 (2020) predicts soil properties on a 250 m grid worldwide with **machine
learning** (quantile random forests): the WoSIS profiles are the training data; about 400
environmental covariates (climate, terrain, satellite land cover, geology) are the
predictors. Six standard depths: `0-5cm`, `5-15cm`, `15-30cm`, `30-60cm`, `60-100cm`,
`100-200cm` (`ocs`: `0-30cm` only).

### Statistics
For every cell the model gives a probability distribution; published are
`mean`, `Q0.05`, `Q0.5` (median), `Q0.95` and `uncertainty` = (Q0.95 − Q0.05) / Q0.5 (a
90 % prediction interval relative to the median; > 1 means very uncertain). Coverage id =
`<property>_<depth>_<statistic>`, e.g. `soc_0-5cm_mean`.

### Properties (stored as integers – divide by the factor)
| Property | Meaning | Stored unit | ÷ | Common unit |
|---|---|---|---|---|
| `bdod` | bulk density of the fine earth | cg cm⁻³ | 100 | kg dm⁻³ |
| `cec` | cation exchange capacity at pH 7 | mmol(c) kg⁻¹ | 10 | cmol(c) kg⁻¹ |
| `cfvo` | coarse fragments (> 2 mm), volume | cm³ dm⁻³ | 10 | vol % |
| `clay`, `silt`, `sand` | texture fractions (< 0.002, 0.002–0.05, 0.05–2 mm) | g kg⁻¹ | 10 | % |
| `nitrogen` | total nitrogen | cg kg⁻¹ | 100 | g kg⁻¹ |
| `phh2o` | pH in water | pH × 10 | 10 | pH |
| `soc` | soil organic carbon content | dg kg⁻¹ | 10 | g kg⁻¹ |
| `ocd` | organic carbon density | hg m⁻³ | 10 | kg m⁻³ |
| `ocs` | organic carbon stock 0–30 cm | t ha⁻¹ | 10 | kg m⁻² |
| `wv0010`, `wv0033`, `wv1500` | volumetric water content at 10, 33, 1500 kPa | 10⁻³ cm³ cm⁻³ | 10 | vol % |

**Interpretation:** a **static** best estimate (no years, no trend). Use it as context
(e.g. low pH and low CEC = acid-sensitive soils, high carbonate = buffered), not as a time
series. In areas without training profiles, check `uncertainty` before trusting a value.
