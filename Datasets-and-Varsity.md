# Hydrological Data APIs and Variables

**Prepared:** 2026-11-14  
**Scope:** NASA GES DISC/Giovanni/AppEEARS, Canadian RADARSAT Constellation Mission (RCM), NOAA NCEI, GEO.ca/Canadian services, and NASA/CNES/CSA SWOT.

## Important scope note

There is no single finite list of “all variables” for these services. Most expose many collections, products, versions, and granules, and variables change as products are added or retired. The authoritative workflow is therefore:

1. Discover the collection or dataset.
2. Read its metadata/schema.
3. Extract the variables, units, dimensions, valid ranges, quality flags, and fill values from that metadata.
4. Request only the selected variables.

The variable lists below identify the public metadata mechanism and concrete variables that can be requested from named products. They are not a replacement for the product-specific schema, especially when a product has multiple versions.

## At-a-glance comparison

| Service | Geographic emphasis | Main data types | Programmatic access | Variable discovery |
|---|---|---|---|---|
| [GES DISC](https://disc.gsfc.nasa.gov/) | Global | Gridded atmospheric, land, precipitation, water-cycle and model data | NASA CMR, HTTPS, OPeNDAP, Level 3/4 Subsetter and Regridder | CMR collection/granule metadata; OPeNDAP DMR/DAS; NetCDF headers |
| [Giovanni](https://giovanni.gsfc.nasa.gov/giovanni/) | Global | Interactive analysis of NASA Earth-science variables | Web application; generated downloads and plots | Giovanni variable search/catalog and selected product metadata |
| [AppEEARS](https://appeears.earthdatacloud.nasa.gov/) | Global | Spatial/temporal samples from analysis-ready raster products | REST API | `/api/product/{product}` returns layer metadata |
| [RCM/EODMS](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index_en.jsp) | Canada and global acquisitions | SAR imagery and derived ARD products | EODMS portal; RCM ARD STAC where available | STAC collection/item JSON; product XML; GeoTIFF/NITF metadata |
| [NOAA NCEI](https://www.ncei.noaa.gov/access) | Global, including Canada | Station, climate, ocean, atmospheric and environmental data | Access Data/Search/Support/Order APIs; CDO API | Dataset search/support metadata; dataset-specific `dataTypes` |
| [GEO.ca](https://geo.ca/) | Canada | Geospatial catalogue and linked services | Catalogue links to APIs, OGC services and downloads | Dataset/service metadata; service-specific schemas |
| [MSC GeoMet](https://api.weather.gc.ca/) | Canada | Weather, climate, hydrology, forecasts and water data | OGC API - Features/Coverages/Processes, WMS/WCS/WFS-compatible services | `/collections`, collection metadata, `/queryables`, feature properties |
| [SWOT/PO.DAAC](https://podaac.jpl.nasa.gov/swot) | Global, including Canadian waters | Surface-water elevation and vector/raster hydrology | CMR/Earthdata, PO.DAAC, HTTPS/S3, data subscriber | PO.DAAC collection pages, NetCDF/Shapefile schemas, product description documents |

---

## 1. NASA GES DISC

### Official resources

- Portal: <https://disc.gsfc.nasa.gov/>
- Data Access how-to collection: <https://disc.gsfc.nasa.gov/information/howto?keywords=data%20access&title=Data%20Access>
- Python tutorial: <https://github.com/nasa/gesdisc-tutorials/blob/main/notebooks/How_to_Access_GES_DISC_Data_Using_Python.ipynb>
- Earthdata CMR search API: <https://cmr.earthdata.nasa.gov/search/site/docs/search/api.html>
- GES DISC HTTPS data: <https://data.gesdisc.earthdata.nasa.gov/data/>
- Cloud OPeNDAP: <https://opendap.earthdata.nasa.gov/>
- GES DISC Level 3/4 Subsetter and Regridder documentation: <https://disc.gsfc.nasa.gov/information/documents?keywords=subsetter>

### APIs and access methods

| Purpose | Endpoint or method |
|---|---|
| Find collections | `https://cmr.earthdata.nasa.gov/search/collections.json?provider=GES_DISC&keyword=precipitation` |
| Find granules | `https://cmr.earthdata.nasa.gov/search/granules.json?collection_concept_id=...&temporal=...&bounding_box=...` |
| Download a granule | HTTPS URL under `https://data.gesdisc.earthdata.nasa.gov/data/` |
| Stream/subset a granule | OPeNDAP URL under `https://opendap.earthdata.nasa.gov/collections/{collection-id}/granules/{granule}` |
| Inspect variables | OPeNDAP `.dmr.html`, `.dds`, `.das`, or NetCDF/HDF metadata |
| Spatial/temporal subset | GES DISC Level 3/4 Subsetter and Regridder API, where supported by the product |
| Python access | `earthaccess.search_data`, `earthaccess.download`, `earthaccess.open`; `xarray`/`pydap` for OPeNDAP |

CMR discovery parameters commonly include `keyword`, `short_name`, `version`, `provider`, `temporal`, `bounding_box`, `polygon`, `point`, `page_size`, `page_num`, and `cloud_hosted`.

### Variables

Variables are collection-specific. Common GES DISC hydrology and water-cycle variables include:

- Precipitation: precipitation rate, accumulated precipitation, convective and non-convective precipitation.
- Soil and land water: soil moisture, soil wetness, soil temperature, evapotranspiration, runoff, snow water equivalent.
- Surface water/atmosphere: total precipitable water, humidity, temperature, pressure, wind, cloud liquid/ice water.
- Coordinates and dimensions: `time`, `lat`/`latitude`, `lon`/`longitude`, vertical levels, forecast/analysis time, and sometimes ensemble/member.
- Quality and provenance: quality flags, uncertainty/error estimates, source observation counts, scale/offset, fill value, valid range, units, standard name, and product version.

**Authoritative variable procedure:** obtain a granule URL from CMR, inspect its OPeNDAP DMR/DAS or open it with `xarray`, and enumerate `Dataset.data_vars` plus `Dataset.coords`. The NASA tutorial demonstrates this with MERRA-2 `M2T1NXSLV.5.12.4`; its example includes variables such as `CLDPRS`, `CLDTMP`, `DISPH`, `H1000`, `H250`, `H500`, `V250`, `V2M`, `V500`, `V50M`, `V850`, and `ZLCL`.

### Concrete fetchable variables

| Product | Variables |
|---|---|
| GPM IMERG Final Half-Hourly `GPM_3IMERGHH.07` | `precipitationCal`, `precipitationUncal`, `randomError`, `probabilityLiquidPrecipitation`, `precipitationQualityIndex`, `precipitationWeight`, `IRin`, `MWprecipitation`, `lat`, `lon`, `time` |
| GLDAS Noah `GLDAS_NOAH10_3H.2.1` | `Rainf_f_tavg`, `Evap_tavg`, `Qs_acc`, `Qsb_acc`, `SoilMoi0_10cm_inst`, `SoilMoi10_40cm_inst`, `SoilMoi40_100cm_inst`, `SoilMoi100_200cm_inst`, `SWE_inst`, `Tair_f_inst`, `Wind_f_inst`, `PotEvap_tavg` |
| MERRA-2 `M2T1NXSLV.5.12.4` | `T2M`, `QV2M`, `PS`, `SLP`, `U2M`, `V2M`, `PRECTOT`, `EVAP`, `CLDPRS`, `CLDTMP`, `DISPH`, `ZLCL`, `lat`, `lon`, `time` |

Example OPeNDAP constraint expression:

```text
...?dap4.ce=/precipitationCal;/lat;/lon;/time
```

The exact collection variable inventory can also be found through the CMR collection’s `associations.variables` links and the granule’s OPeNDAP DMR.

### Authentication

Many GES DISC data and OPeNDAP requests require NASA Earthdata Login. The Python tutorial requires Earthdata prerequisite files or `earthaccess.login()`. Do not hard-code credentials.

---

## 2. NASA Giovanni

### Official resources

- Giovanni: <https://giovanni.gsfc.nasa.gov/giovanni/>
- User manual: <https://giovanni.gsfc.nasa.gov/giovanni/doc/UsersManualworkingdocument.docx.html>
- NASA Earthdata Giovanni overview: <https://www.earthdata.nasa.gov/data/tools/giovanni>

### API status and access

Giovanni is primarily an interactive web analysis application, not a general-purpose public REST API with a stable, documented variable endpoint. A Giovanni session selects variables, time range, spatial extent, plot/analysis type, and output format; the application then creates result and download links.

Use Giovanni for:

- Variable and dataset discovery.
- Time-series, map, anomaly, correlation, histogram, and comparison analyses.
- Generated CSV, NetCDF, image, and other result downloads where offered.

For repeatable bulk or application integration, use the underlying GES DISC collection/granule APIs or the NASA Earthdata/CMR services instead of scraping the Giovanni interface.

### Giovanni variables

The available variables depend on the selected Giovanni data source. Common hydrology-related categories include:

- Precipitation and rainfall rate/accumulation.
- Evaporation and evapotranspiration.
- Soil moisture and soil wetness.
- Runoff and surface fluxes.
- Snow/ice variables.
- Surface temperature, humidity, pressure, wind, and total precipitable water.
- Derived statistics such as anomaly, climatology, trend, minimum, maximum, mean, standard deviation, and correlation.

The selected variable’s product metadata is the authority for exact names, units, dimensions, temporal resolution, spatial resolution, uncertainty, and missing-data conventions.

### Concrete Giovanni selections

Giovanni commonly exposes the underlying GES DISC names, including:

- IMERG: `precipitationCal`, `precipitationUncal`.
- MERRA-2: `PRECTOT`, `EVAP`, `T2M`, `QV2M`, `PS`, `U2M`, `V2M`.
- GLDAS: `Rainf_f_tavg`, `Evap_tavg`, `Qs_acc`, `Qsb_acc`, `SoilMoi0_10cm_inst`, `SWE_inst`.
- Derived Giovanni operations: time average, area average, anomaly, climatology, trend, minimum, maximum, standard deviation, and correlation of a selected source variable.

Giovanni may display a human-readable label while the downloadable result uses the source variable name. Record both the displayed label and the product short name/version.

---

## 3. NASA AppEEARS

### Official resources

- Portal/API: <https://appeears.earthdatacloud.nasa.gov/>
- API documentation: <https://appeears.earthdatacloud.nasa.gov/api/>
- Area tutorial: <https://github.com/nasa/AppEEARS-Data-Resources/blob/main/Python/tutorials/AppEEARS_API_Area.ipynb>
- Point tutorial: <https://github.com/nasa/AppEEARS-Data-Resources/blob/main/Python/tutorials/AppEEARS_API_Point.ipynb>

AppEEARS is a spatial/temporal extraction service for analysis-ready products. It is not a Giovanni API; it is a separate NASA/USGS/LP DAAC service.

### Base URL and endpoints

Base URL: `https://appeears.earthdatacloud.nasa.gov/api`

| Endpoint | Purpose | Authentication |
|---|---|---|
| `POST /login` | Obtain a Bearer token using NASA Earthdata Login | Yes |
| `POST /logout` | Revoke a token | Yes |
| `GET /product` | List products; supports `limit`, `offset`, `pretty` | No |
| `GET /product/{product}` | List layers and metadata for one product/version | No |
| `GET /quality/{product}` | List quality layers/decoding information where available | No |
| `POST /task` | Submit a point or area extraction task | Yes |
| `GET /task` | List the user’s tasks | Yes |
| `GET /task/{task-id}` | Inspect task status and metadata | Yes |
| `GET /task/{task-id}` | Retrieve task metadata/result references after completion | Yes |
| `GET /bundle/{bundle-id}` | Download a completed result bundle | Yes |

### Product/layer metadata fields

`GET /product/{product}` returns layer objects containing fields such as:

`Layer`, `Description`, `Units`, `DataType`, `OrigDataType`, `Dimensions`, `XSize`, `YSize`, `ScaleFactor`, `AddOffset`, `FillValue`, `ValidMin`, `ValidMax`, `OrigValidMin`, `OrigValidMax`, `Available`, `IsQA`, `QualityLayers`, and `QualityProductAndVersion`.

Example:

```bash
curl "https://appeears.earthdatacloud.nasa.gov/api/product/SRTMGL1_NC.003?pretty=true"
```

The documented example returns `SRTMGL1_DEM` (Elevation, meters) and the quality layer `SRTMGL1_NUM`.

### Task parameters

Common task fields:

- `task_type`: `area` or `point`.
- `task_name`.
- `params.dates.startDate`, `endDate`, optional `recurring`, `yearRange`.
- `params.layers[]`: `product` and `layer`.
- Area requests: GeoJSON `geo`, output format and projection.
- Point requests: point coordinates and output settings.
- Optional output format, filename date format, projection, and product-specific options.

### Variables

AppEEARS variables are the layers returned by `GET /product/{product}`. Across the catalog these may include:

- Elevation and terrain.
- Land cover and vegetation indices.
- Surface reflectance and spectral bands.
- Land-surface temperature and emissivity.
- Snow/ice and burned area.
- Soil moisture and other terrestrial hydrology layers.
- Population, climate, and ancillary layers.
- QA layers, uncertainty layers, observation counts, and masks.

Do not infer a layer’s physical units or scale from its name; read the layer metadata before decoding values.

### Concrete AppEEARS products and layers

These are requestable layer names for commonly used products; verify the current spelling with `GET /api/product/{product}` before submitting a task:

| Product | Fetchable layers |
|---|---|
| `SRTMGL1_NC.003` | `SRTMGL1_DEM`, `SRTMGL1_NUM` |
| `MOD13Q1.061` | `250m 16 days NDVI`, `250m 16 days EVI`, `250m 16 days VI Quality`, `250m 16 days pixel reliability` |
| `MOD11A1.061` | `LST_Day_1km`, `LST_Night_1km`, `QC_Day`, `QC_Night`, `Emis_31`, `Emis_32`, `Clear_day_cov`, `Clear_night_cov`, `Day_view_time`, `Night_view_time` |
| `MYD11A1.061` | `LST_Day_1km`, `LST_Night_1km`, `QC_Day`, `QC_Night`, `Emis_31`, `Emis_32` |
| `MCD15A3H.061` | `Fpar_500m`, `Lai_500m`, `FparLai_QC`, `FparExtra_QC`, `FparStdDev_500m`, `LaiStdDev_500m` |
| `MOD10A1.061` | `NDSI_Snow_Cover`, `NDSI_Snow_Cover_Basic_QA`, `NDSI_Snow_Cover_Algorithm_Flags_QA`, `NDSI_Snow_Cover_Additional_QA`, `Snow_Albedo_Daily_Tile` |

For water-cycle work, the most directly useful AppEEARS layers in this table are elevation, snow cover, snow albedo, vegetation state, and land-surface temperature; AppEEARS layer availability is product-specific.

---

## 4. RADARSAT Constellation Mission (RCM)

### Official resources

- Canadian open-data record: <https://donnees-data.asc-csa.gc.ca/en/dataset/rcm>
- EODMS archive: <https://www.eodms-sgdot.nrcan-rncan.gc.ca/index_en.jsp>
- RCM data directory: <https://donnees-data.asc-csa.gc.ca/users/OpenData_DonneesOuvertes/pub/RCM/>
- SAR tutorial: <https://github.com/asc-csa/Synthetic_Aperture_Radar_Tutorial>
- RCM technical characteristics: <https://www.asc-csa.gc.ca/eng/satellites/radarsat/technical-features/characteristics.asp>
- RCM product specification: [RCM-SP-52-9092 Product Specification](https://download-telecharger.services.geo.ca/pub/csa_asc/Space-technology_Technologie-spatiale/radarsat_constellation_mission_plan/RCM-SP-52-9092_Product_Spec_1-15_Public.pdf)
- RCM ARD/STAC collection, when available: <https://www.eodms-sgdot.nrcan-rncan.gc.ca/stac/collections/rcm-ard>

### Access APIs and formats

RCM’s main public access path is EODMS, not a CSA-wide variable REST API. RCM Analysis Ready Data (ARD) is exposed through a STAC catalogue/API where the service is available. Search and download may require an EODMS account or product-specific permissions.

| Access method | Returned information |
|---|---|
| EODMS search/download | Product search, acquisition metadata, image assets |
| STAC `/collections/rcm-ard` | Collection metadata, spatial/temporal extent, asset roles and fields |
| STAC `/items/{id}` | Geometry, acquisition time, product properties, asset URLs |
| Product XML (`product.xml`) | Full product specification, calibration/geolocation metadata and processing information |
| GeoTIFF/NITF | Raster SAR measurements and image metadata |

### RCM variables and metadata

The exact bands depend on acquisition mode and product. Common variables/attributes include:

- Backscatter/calibrated measurements: beta-nought (`β0`), sigma-nought (`σ0`), gamma-nought (`γ0`).
- Polarization: HH, VV, HV, VH; compact-pol channels may use right/left circular polarization fields.
- Acquisition metadata: satellite/platform, beam/mode, acquisition start/end time, orbit/pass direction, incidence angle, look direction, swath, resolution, pixel spacing, and coverage geometry.
- Geolocation: CRS, bounding box, corner coordinates, tie points, ground control/georeferencing information.
- Processing/calibration: calibration LUTs, noise floor, radiometric correction, terrain correction, orthorectification, processing level, product version.
- Quality/masks: layover, shadow, invalid/no-data, saturation, calibration and validity flags.
- Derived ARD fields where supplied: normalized polarimetric covariance/coherency terms, intensity/backscatter bands, data masks, and STAC EO/SAR extension properties.

For a complete variable list, parse the STAC item and product XML for the exact product rather than using a generic RCM list.

### Concrete RCM values that can be fetched

RCM raster requests return image bands rather than a universal list of hydrological columns. Common fetchable band/value identifiers include:

- Polarization channels: `HH`, `HV`, `VH`, `VV`.
- Compact-polarimetry channels, where supported: circular/linear compact-pol channels such as `RH`, `RV`, `CH`, and `CV` (the exact naming is product-specific).
- Calibrated backscatter products: `Beta0`, `Sigma0`, and `Gamma0`.
- Product metadata: acquisition start/end time, `incidenceAngle`, `orbitDirection`, `lookDirection`, `beam`, `swath`, `pixelSpacing`, `rangeResolution`, `azimuthResolution`, `polarization`, `processingLevel`, `calibration`, `crs`, `boundingBox`, and quality/mask fields.

For STAC, fetch the exact `assets` and `properties` from the item. For a standard image, fetch the GeoTIFF asset and read the band descriptions and XML calibration metadata; the band labels depend on the acquisition mode.

### Canada-centricity

RCM is Canadian and designed for frequent coverage of Canada, maritime approaches, and the Arctic, but its acquisitions and mission coverage are not limited to Canada.

---

## 5. NOAA National Centers for Environmental Information (NCEI)

### Official resources

- Portal: <https://www.ncei.noaa.gov/access>
- Data Service documentation: <https://www.ncei.noaa.gov/access/search/documentation/data-service/>
- Search Service documentation: <https://www.ncei.noaa.gov/access/search/documentation/search-service/>
- Support Service documentation: <https://www.ncei.noaa.gov/access/search/documentation/support-service/>
- Climate Data Online API: <https://www.ncei.noaa.gov/cdo-web/webservices/v2>

### APIs

| Service | Base endpoint | Purpose |
|---|---|---|
| Access Data Service | `https://www.ncei.noaa.gov/access/services/data/v1` | Retrieve/subset data |
| Access Search Service | `https://www.ncei.noaa.gov/access/services/search/v1/datasets` and `/data` | Discover datasets and matching data |
| Access Support Service | `https://www.ncei.noaa.gov/access/services/support/v1` | Dataset metadata and attributes; consult current support documentation |
| Access Order Service | See [Order Service docs](https://www.ncei.noaa.gov/access/search/documentation/order-service/) | Orders and fulfillment |
| CDO v2 | `https://www.ncei.noaa.gov/cdo-web/api/v2` | Station, location, dataset, datatype and observation queries; token required |
| NOAA OneStop | <https://data.noaa.gov/onestop/> | Broad collection/granule discovery |

### Access Data request parameters

The v1 Data Service uses GET parameters including:

`dataset`, `stations`, `startDate`, `endDate`, `dataTypes`, `bbox`, `format`, `includeAttributes`, `includeStationName`, `includeStationLocation`, `units`, `limit`, and dataset-specific options.

Supported output formats documented by NCEI include CSV, SSV, JSON, PDF, and NetCDF, depending on dataset.

Example:

```text
https://www.ncei.noaa.gov/access/services/data/v1?dataset=daily-summaries&stations=USW00094728&startDate=2020-01-01&endDate=2020-12-31&dataTypes=TMIN,TMAX,PRCP&format=json
```

### Dataset and variable discovery

Variables are called `dataTypes` by the Access Data API and are case-sensitive. They differ by dataset. Use Search Service dataset/data queries and the dataset’s metadata before constructing a request.

Common hydrological/environmental variables include:

| Dataset family | Example variables |
|---|---|
| GHCN-Daily / `daily-summaries` | `PRCP` precipitation, `SNOW` snowfall, `SNWD` snow depth, `TMAX`, `TMIN`, `TAVG`, degree-day and weather-extreme fields |
| Global Hourly / `global-hourly` | `TMP`, `DEW`, `SLP`, `WND`, `VIS`, present weather and cloud fields |
| Global Summary of the Year | precipitation, snowfall, snow depth, temperature extremes and degree-day summaries |
| Marine/ocean | wind direction/speed, pressure, air/sea temperature, wave and visibility fields, depending on dataset |
| CDO datasets | Dataset-specific `datatypeid` values such as precipitation, temperature, snow, wind, pressure and hydrology-related observations |

For each selected datatype, `includeAttributes=true` can expose attributes such as observation flags and source qualifiers. `units=metric` or `units=standard` can convert supported fields.

### Concrete NCEI variables

| Dataset | Fetchable `dataTypes` |
|---|---|
| `daily-summaries` (GHCN-Daily) | `PRCP`, `SNOW`, `SNWD`, `TMAX`, `TMIN`, `TAVG`, `AWND`, `WSF2`, `WSF5`, `WDF2`, `WDF5`, `WT01`-`WT11` where present |
| `global-hourly` | `TMP`, `DEW`, `SLP`, `WND`, `VIS`, `AA1`, `AA2`, `AA3`, `GA1`, `GA2`, `GA3`, `GF1`, `GF2`, `GF3` where present |
| `global-summary-of-the-year` | `PRCP`, `SNOW`, `SNWD`, `TAVG`, `TMAX`, `TMIN`, `DP01`, `DP05`, `DP10`, `DSND`, `DSNW`, `DT00`, `DT32`, `DX32`, `DX70`, `DX90` |
| `global-marine` | `WIND_DIR`, `WIND_SPEED`, plus dataset-specific pressure, temperature and wave fields |

Example:

```text
.../data/v1?dataset=daily-summaries&stations=USW00094728&
startDate=2020-01-01&endDate=2020-12-31&
dataTypes=PRCP,SNOW,SNWD,TMAX,TMIN&format=json&includeAttributes=true
```

### Canada-centricity

NCEI is a US NOAA service with global datasets. It is not Canada-centric, but it contains observations and climate records for Canada.

---

## 6. GEO.ca and Canadian geospatial services

### GEO.ca

- Portal: <https://geo.ca/home/>
- Getting started: <https://geo.ca/getting-started/>

GEO.ca is a catalogue and discovery portal rather than one data API. It links to federal, provincial, territorial, municipal, and partner datasets. API availability depends on the individual record and may be REST, OGC, ArcGIS REST, STAC, download, or another service.

For every GEO.ca record, inspect:

- Dataset title, abstract, publisher and licence.
- Spatial/temporal extent.
- Distribution links and service type.
- API or web-service URL.
- Layer/field schema, coordinate reference system, units, update frequency and limitations.

### Canadian Hydrospatial Network (CHN)

- Dataset: <https://open.canada.ca/data/en/dataset/ae385105-e48c-4b54-bd0f-dfb7303301cb>
- ArcGIS REST service: <https://maps-cartes.services.geo.ca/server_serveur/rest/services/NRCan/chn_en/MapServer>

CHN is a national hydrography resource. Its layers may include flowlines, waterbodies, catchments, watersheds, drainage structures and related hydrographic features. Exact fields are layer-specific; use the ArcGIS REST service’s layer metadata and `/fields` definitions.

The current CHN ArcGIS service exposes these fetchable feature layers: `Hydrolocation` (1), `Geonames` (3), `Flow direction` (4), `Flowline (large-scale)` (5), `Flowline (medium-scale)` (6), `Flowline (small-scale)` (7), `Flowline (smaller-scale)` (8), `Work Unit` (9), `Catchment Aggregate` (10), `Catchment` (11), and `Waterbody` (12). Query a layer’s `/query?outFields=*` to retrieve its current attribute names.

### MSC GeoMet-OGC-API

- Landing page: <https://api.weather.gc.ca/>
- OpenAPI description: <https://api.weather.gc.ca/openapi?f=json>
- Documentation: <https://eccc-msc.github.io/open-data/msc-geomet/readme_en/>

Base URL: `https://api.weather.gc.ca`

Core OGC API patterns:

| Endpoint | Purpose |
|---|---|
| `/` | API landing page |
| `/collections` | List collections |
| `/collections/{collectionId}` | Collection metadata and links |
| `/collections/{collectionId}/items` | Query features |
| `/collections/{collectionId}/items/{featureId}` | Fetch one feature |
| `/collections/{collectionId}/queryables` | Discover filterable fields |
| `/processes` | List available processing services, where enabled |

Common query parameters include `bbox`, `datetime`, `limit`, `offset`, `crs`, `bbox-crs`, `f`, `lang`, `properties`, `skipGeometry`, sorting, and collection-specific filters. Services also support on-demand clipping, reprojection, format conversion and visualization for supported data.

### Example GeoMet variables

The OpenAPI schema exposes collection-specific properties. The documented AHCCD annual collection includes fields such as:

`identifier`, `lat`, `lon`, `period_group`, `period_value`, `pressure_sea_level`, `pressure_sea_level_units`, `pressure_station`, `pressure_station_units`, `province`, `rain`, `rain_units`, `snow`, `snow_units`, `station_id`, `temp_max`, `temp_max_units`, `temp_mean`, `temp_mean_units`, `temp_min`, `temp_min_units`, `total_precip`, `total_precip_units`, `wind_speed`, `wind_speed_units`, and `year`.

Other GeoMet collections expose their own weather, climate, hydrometric, forecast, snow, ice, precipitation, streamflow, water-level, raster and warning variables. Always query the selected collection’s `/queryables` and metadata.

### Concrete Canadian water variables

For the `hydrometric-realtime` collection, request the current feature set and inspect its schema/queryables:

```text
https://api.weather.gc.ca/collections/hydrometric-realtime/items?f=json
https://api.weather.gc.ca/collections/hydrometric-realtime/schema?f=json
https://api.weather.gc.ca/collections/hydrometric-realtime/queryables?f=json
```

The hydrometric collections expose water-level and discharge observations. Common fields include `station_number`, `station_name`, `datetime`/`date`, `water_level`, `discharge`, `latitude`, `longitude`, `province`, `agency`, and observation/quality symbols; the exact property names are collection-version dependent.

For the documented `ahccd-annual` collection, exact fetchable properties include `rain`, `snow`, `total_precip`, `temp_min`, `temp_mean`, `temp_max`, `pressure_sea_level`, `pressure_station`, `wind_speed`, `year`, `station_id`, `lat`, and `lon`, together with the corresponding `*_units` fields.

### Canada-centricity

GEO.ca, CHN and MSC GeoMet are Canada-centric. GEO.ca also indexes datasets from outside Canada and partner organizations.

---

## 7. SWOT (Surface Water and Ocean Topography)

### Official resources

- CSA mission page: <https://www.asc-csa.gc.ca/eng/satellites/swot/>
- PO.DAAC SWOT portal: <https://podaac.jpl.nasa.gov/swot>
- PO.DAAC Cookbook: <https://podaac.github.io/tutorials/quarto_text/SWOT.html>
- User Handbook: [SWOT User Handbook](https://archive.podaac.earthdata.nasa.gov/podaac-ops-cumulus-docs/web-misc/swot_mission_docs/D-109532_SWOT_UserHandbook_RevA_20250311_sig-final.pdf)
- PO.DAAC RiverSP collection: <https://podaac.jpl.nasa.gov/dataset/SWOT_L2_HR_RiverSP_2.0>
- NASA Earthdata CMR: <https://cmr.earthdata.nasa.gov/search/>

SWOT is a joint NASA/CNES/Canadian Space Agency and international mission. The satellite observes global oceans and terrestrial surface water; it is not a Canada-only mission.

### Access methods

| Method | Use |
|---|---|
| PO.DAAC collection pages | Dataset description, DOI, coverage, documentation and access links |
| CMR collection/granule search | Discover collections and granules by time, geometry and collection ID |
| HTTPS/direct access | Download granules and documentation |
| `podaac-data-subscriber` | Recommended command-line bulk download workflow |
| S3 | In-region cloud access; protected science buckets require Earthdata credentials |
| NetCDF/Shapefile readers | Read raster/vector variables and attributes |

Example CMR pattern:

```text
https://cmr.earthdata.nasa.gov/search/granules.json?short_name=SWOT_L2_HR_RiverSP&version=2.0
```

### Hydrology products and variables

| Product family | Main variables |
|---|---|
| L2 HR Pixel Cloud (`L2_HR_PIXC`) | Water-pixel geolocation, water-surface elevation, classification/quality flags, pixel area, uncertainties and geophysical corrections |
| L2 HR Raster (`L2_HR_Raster`) | Gridded water-surface elevation, water classification, quality/uncertainty layers and geolocation coordinates |
| L2 HR River Single Pass (`L2_HR_RiverSP`) | River reach/node water-surface elevation, river width, slope, area, discharge, IDs, geolocation, observation counts, uncertainties and quality flags |
| L2 HR Lake Single Pass (`L2_HR_LakeSP`) | Lake water-surface elevation, area, storage/volume-related change, lake identifiers, geolocation, uncertainties and quality flags |
| Ocean products | Sea-surface height and related ocean variables; consult the PO.DAAC collection schema |

The RiverSP collection describes water-surface elevation, slope, width and discharge for river reaches of approximately 10 km and nodes at approximately 200 m spacing. Exact attribute names, units, flags and version-specific fields are defined in the product description document and the granule schema.

### Concrete SWOT variable names

Common RiverSP/LakeSP attribute names include:

- River reaches/nodes: `wse`, `wse_u`, `width`, `width_u`, `slope`, `slope_u`, `area`, `area_u`, `discharge`, `discharge_u`, `reach_id`, `node_id`, `time`, `geometry`.
- River discharge variants may include algorithm- or constraint-specific fields such as `q_cnf_*`, `q_b`, `q_g`, and consensus/uncertainty fields; the wildcard suffix is version-specific.
- Lake observations: `lake_id`, `wse`, `wse_u`, `area`, `area_u`, storage/volume-change fields, observation time, geolocation and quality flags.
- Pixel cloud/raster NetCDF: water-surface elevation, latitude/longitude, pixel area, classification, uncertainty and quality-flag variables.

For a versioned product, use the NetCDF variable list or Shapefile `.dbf` fields from the actual granule. Do not mix RiverSP Version C/D names with another collection version.

### Canada-centricity

SWOT has global coverage and includes Canada, but is not a Canadian-only data source. CSA is a mission partner; PO.DAAC is the principal public data archive for the products listed above.

---

## 8. Is the complete set Canada-centric?

No.

- **Canada-centric:** GEO.ca, Canadian Hydrospatial Network, MSC GeoMet, CSA RCM/EODMS.
- **Global with Canadian coverage:** NASA GES DISC, Giovanni, AppEEARS, SWOT, NOAA NCEI.
- **International/multi-agency:** SWOT is a joint mission; many NASA and NOAA products are global.

For a Canada-only workflow, a practical stack is:

1. MSC GeoMet for Canadian weather, climate and water service APIs.
2. CHN/GEO.ca for hydrography and linked Canadian geospatial layers.
3. EODMS/RCM for Canadian SAR imagery.
4. SWOT/PO.DAAC for globally consistent surface-water elevation, river and lake measurements.
5. NCEI or GES DISC for complementary global climate, precipitation and reanalysis context.

## 9. Recommended variable-inventory workflow

1. **Find a product:** use CMR, AppEEARS `/product`, NCEI Search, GEO.ca, EODMS/STAC, or PO.DAAC.
2. **Read metadata:** obtain the collection schema, product XML, STAC JSON, OGC `/queryables`, NetCDF header, or shapefile attribute table.
3. **Record fields:** name, description, units, dimensions, data type, valid range, fill value, scale/offset, quality flags and version.
4. **Query data:** pass only valid product-specific variables and spatial/temporal constraints.
5. **Preserve provenance:** save collection/product ID, version, DOI, request URL, access date, licence and processing settings.

This procedure is required for reproducible results because variable names, units, available dates, processing versions and quality flags differ across products and can change over time.