# Hydrological Data APIs and Variables

**Prepared:** 2026-11-14 · **Revised/extended:** 2026-11-14
**Scope:** NASA GES DISC/Giovanni/AppEEARS, Canadian RADARSAT Constellation Mission (RCM), NOAA NCEI, GEO.ca/Canadian services, NASA/CNES/CSA SWOT, plus the sources needed for the project goals listed below: NSIDC (ice and snow), cloud-composition missions, GRACE/GRACE-FO (groundwater), SMAP (soil water and freeze/thaw), USGS Water Data, OB.DAAC (water quality) and Copernicus ERA5/ERA5-Land.

### Project measurement goals

| Goal | What we need to quantify |
|---|---|
| **G1 Ice** | Sea ice, lake/river ice, glaciers/ice sheets, snow, frozen ground |
| **G2 Liquid water** | Precipitation, surface-water extent/elevation, river discharge, lake storage, evapotranspiration, water quality |
| **G3 Cloud composition** | Cloud fraction, liquid vs ice phase, liquid/ice water path and content, effective radius, cloud-top height/pressure/temperature, water vapour |
| **G4 Groundwater absorption** | Infiltration, soil moisture by depth, recharge/baseflow, groundwater storage and level, terrestrial water storage |
| **G5 Water-related trends** | Long, consistent, quality-controlled time series; anomalies; significance testing |

### Verification legend

- ✔ = checked against the live service (NASA CMR UMM-Var associations, AppEEARS `/product`, MSC GeoMet `/queryables`, NCEI support service, PO.DAAC Hydrocron, ISRIC SoilGrids) on 2026-11-14.
- Unmarked = taken from product documentation. Confirm it against the granule or schema before hard-coding it.
- *(verify)* = name or endpoint is known to vary by version or could not be checked without credentials.

## Important scope note

There is no single finite list of “all variables” for these services. Most expose many collections, products, versions, and granules, and variables change as products are added or retired. The authoritative workflow is therefore:

1. Discover the collection or dataset.
2. Read its metadata/schema.
3. Extract the variables, units, dimensions, valid ranges, quality flags, and fill values from that metadata.
4. Request only the selected variables.

The variable lists below identify the public metadata mechanism and concrete variables that can be requested from named products. They are not a replacement for the product-specific schema, especially when a product has multiple versions.

## Corrections made in this revision

| # | Original statement | Correction (✔ verified) |
|---|---|---|
| 1 | IMERG `GPM_3IMERGHH.07` has `precipitationCal`, `IRin`, `precipitationWeight` | V07 renamed `precipitationCal` → `precipitation`; variables live in group `Grid/`. `IRin` and `precipitationWeight` do not exist. V07 list: `precipitation`, `precipitationUncal`, `randomError`, `probabilityLiquidPrecipitation`, `precipitationQualityIndex`, `MWprecipitation`, `MWprecipSource`, `MWobservationTime`, `IRprecipitation`, `IRinfluence` ✔ |
| 2 | MERRA-2 `M2T1NXSLV` contains `PRECTOT`, `EVAP` | These are in `M2T1NXFLX` (surface flux). SLV instead carries the column water/cloud variables `TQV`, `TQL`, `TQI` ✔ |
| 3 | AppEEARS `GET /task/{task-id}` listed twice; bundle downloaded by `bundle-id` | Files are listed with `GET /bundle/{task_id}` and downloaded with `GET /bundle/{task_id}/{file_id}` |
| 4 | `MOD10A1.061` has `NDSI_Snow_Cover_Additional_QA` | Not a layer. AppEEARS exposes `NDSI_Snow_Cover`, `NDSI_Snow_Cover_Basic_QA`, `NDSI_Snow_Cover_Algorithm_Flags_QA`, `Snow_Albedo_Daily_Tile`, `orbit_pnt`, `granule_pnt` ✔ |
| 5 | GeoMet hydrometric fields `station_number`, `water_level`, `discharge` | Real fields are upper-case: `STATION_NUMBER`, `STATION_NAME`, `PROV_TERR_STATE_LOC`, `DATETIME`, `DATETIME_LST`, `LEVEL`, `DISCHARGE`, `LEVEL_SYMBOL_EN`, `DISCHARGE_SYMBOL_EN` ✔ |
| 6 | GeoMet `ahccd-annual` fields `rain`, `snow`, `temp_mean` … | Fields are bilingual: `rain__pluie`, `snow__neige`, `total_precip__precip_totale`, `temp_mean__temp_moyenne`, `station_id__id_station`, `year__annee`, … ✔ |
| 7 | SWOT CMR example `short_name=SWOT_L2_HR_RiverSP&version=2.0`; fields `discharge`, `q_cnf_*`, `area` | PO.DAAC short names carry the version: `SWOT_L2_HR_RiverSP_2.0` or `SWOT_L2_HR_RiverSP_D` (Version D, current) ✔. Discharge fields are `dschg_c` (consensus), `dschg_c_u`, `dschg_gc`, algorithm-specific `dschg_m/_b/_h/_o/_s/_i`; area is `area_total`/`area_detct` (`dschg_c`, `wse`, `width`, `ice_clim_f` ✔ via Hydrocron) |
| 8 | RCM compact-pol channels `RH`, `RV`, `CH`, `CV` | RCM compact polarimetry transmits right-circular and receives H and V: channels `RH`, `RV`. `CH`/`CV` are not RCM channel names |
| 9 | (not covered) GES DISC Hydrology Data Rods `timeseries.cgi` | Discontinued. The URL now redirects to a GES DISC discontinuation notice ✔. Use the Giovanni time-series API (§2a) or OPeNDAP/Harmony |
| 10 | Giovanni has no REST API | Giovanni now has an authenticated time-series API at `https://api.giovanni.earthdata.nasa.gov/timeseries` (endpoint ✔; requires an Earthdata bearer token) |

---

## 0. Goal → variable matrix (recommended primary sources)

Use this as the selection sheet for the application. Variable names are the requestable names; the section number points to endpoints and details.

### G1 Ice and snow

| Quantity | Best product(s) | Variable(s) | Resolution / record | § |
|---|---|---|---|---|
| Sea-ice concentration (long CDR) | NSIDC-0051 (NASA Team, SMMR/SSMI/SSMIS) ✔; NOAA/NSIDC CDR G02202 | `N07_ICECON`/`F17_ICECON`-style per-sensor fields *(verify)*; CDR `cdr_seaice_conc` | 25 km, daily/monthly, 1978– | 8 |
| Sea-ice concentration (high res) | `AU_SI12` AMSR-E/AMSR2 Unified ✔ | `SI_12km_NH_ICECON_DAY`, `SI_12km_SH_ICECON_DAY` *(verify)* | 12.5 km daily, 2002– | 8 |
| Sea-ice fraction in reanalysis | MERRA-2 `M2TMNXFLX` / `M2TMNXOCN` ✔ | `FRSEAICE` | 0.5°×0.625°, 1980– | 1, 8 |
| Sea-ice thickness/freeboard | ICESat-2 `ATL07` (height) ✔, `ATL10` (freeboard) ✔ | `height_segment_height`, `beam_fb_height` *(verify)* | along-track, 2018– | 8 |
| Land-ice elevation / change | ICESat-2 `ATL06` ✔, `ATL15` (gridded dh/dt) ✔ | ATL06: `h_li`, `h_li_sigma`, `atl06_quality_summary`, `latitude`, `longitude`, `delta_time` ✔; ATL15: `delta_h`, `dhdt` *(verify)* | 2018– | 8 |
| Land-ice mass change | GRACE/GRACE-FO JPL mascon ✔ | `lwe_thickness`, `uncertainty` | ~3° native (0.5° grid), monthly, 2002– | 10 |
| Lake/river ice | SWOT RiverSP/LakeSP | `ice_clim_f` ✔, `ice_dyn_f` | per pass, 2023– | 7 |
| Lake ice (model) | ERA5-Land | `lake_ice_depth`, `lake_ice_temperature` | 0.1°, hourly, 1950– | 11 |
| Lake/river ice (station) | NCEI GHCN-Daily ✔ | `THIC` (ice thickness on water), `GAHT` (river gauge height) | station | 5 |
| Snow cover | MODIS `MOD10A1.061` ✔, VIIRS `VNP10A1F` ✔ (cloud-gap-filled) | `NDSI_Snow_Cover`, `Snow_Albedo_Daily_Tile`; VIIRS `CGF_NDSI_Snow_Cover` *(verify)* | 500 m / 375 m daily | 3, 8 |
| Snow water equivalent | AMSR `AU_DySno` ✔; GLDAS ✔; SMAP L4 ✔; CMC `NSIDC-0447` (snow depth) ✔ | `SWE_NorthernDaily` *(verify)*; `SWE_inst`; `snow_mass`; `snow_depth` | 25 km / 0.25° / 9 km | 1, 8, 10 |
| Snow (station) | GHCN-Daily ✔; GeoMet `climate-daily` ✔ | `SNOW`, `SNWD`, `WESD`, `WESF`; `TOTAL_SNOW`, `SNOW_ON_GROUND` | station | 5, 6 |
| Glacier/land-ice runoff | MERRA-2 `M2TMNXGLC` ✔ | `RUNOFF`, `SNOMAS_GL`, `SNOWDP_GL`, `SNICEALB` | 1980– | 1 |
| Frozen ground / freeze-thaw | SMAP `SPL3FTP.004` ✔; GHCN-D ✔ | `freeze_thaw`, `retrieval_qual_flag`; `FRGT`, `FRGB` (frozen-ground top/base) | 36 km daily, 2015– | 5, 10 |
| SAR ice/flood mapping (Canada) | RCM | `Sigma0` in `HH`, `HV`, `VV`, `VH`, `RH`, `RV` | 3–100 m | 4 |

### G2 Liquid water (precipitation, surface water, flow, ET, quality)

| Quantity | Best product(s) | Variable(s) | § |
|---|---|---|---|
| Precipitation (satellite) | IMERG V07 ✔ | `precipitation`, `probabilityLiquidPrecipitation`, `randomError`, `precipitationQualityIndex` | 1 |
| Precipitation (reanalysis) | MERRA-2 FLX ✔ | `PRECTOTCORR` (bias-corrected, preferred over land), `PRECTOT`, `PRECSNO`, `PRECCON`, `PRECLSC` | 1 |
| Precipitation (Canada analysis) | GeoMet `weather:rdpa:10km:24f` ✔ | RDPA 24 h accumulation (coverage) | 6 |
| Precipitation (station) | GHCN-D `PRCP` ✔; GeoMet `TOTAL_PRECIPITATION`, `TOTAL_RAIN` ✔ | | 5, 6 |
| Evapotranspiration | MOD16A2GF.061 ✔; ECOSTRESS `ECO_L3T_JET.002` ✔; GLDAS `Evap_tavg` ✔; SMAP L4 `land_evapotranspiration_flux` ✔ | `ET_500m`, `PET_500m`, `ET_QC_500m`; `ETdaily` | 1, 3 |
| Runoff | GLDAS `Qs_acc`, `Qsb_acc` ✔; MERRA-2 LND `RUNOFF`, `BASEFLOW` ✔ | | 1 |
| River discharge / level (gauges) | GeoMet hydrometric ✔ (Canada); USGS Water Data ✔ (US) | `DISCHARGE`, `LEVEL`; USGS parameter `00060`, `00065` | 6, 10 |
| River discharge / WSE (satellite) | SWOT RiverSP via Hydrocron ✔ | `wse`, `width`, `slope`, `dschg_c` | 7 |
| Lake level / storage | SWOT LakeSP; ICESat-2 `ATL13` ✔ | `wse`, `area_total`, `ds1_q` *(verify)*; ATL13 `ht_water_surf` *(verify)* | 7, 8 |
| Surface-water extent | OPERA `OPERA_L3_DSWX-HLS_V1` ✔, `OPERA_L3_DSWX-S1_V1` ✔; `MCDWD_L3_NRT` ✔ (floods); `MOD44W.061` ✔ | DSWx `WTR`, `BWTR`, `CONF` (GeoTIFF layers); MOD44W `water_mask` ✔ | 9 |
| Water quality (chlorophyll) | OB.DAAC `MODISA_L3m_CHL` ✔ (ties to the Acker et al. SeaWiFS chl-a trend paper in this folder) | `chlor_a` | 9 |
| Water vapour transport context | MERRA-2 SLV `TQV` ✔; AIRS `TotH2OVap_A` ✔ | | 1, 9a |

### G3 Cloud composition

| Quantity | Product | Variable(s) | § |
|---|---|---|---|
| Column cloud liquid / ice / vapour | MERRA-2 `M2T1NXSLV` ✔ | `TQL` (liquid), `TQI` (ice), `TQV` (vapour) [kg m⁻²] | 9a |
| Cloud fraction by level, optical depth | MERRA-2 `M2T1NXRAD` ✔ | `CLDTOT`, `CLDLOW`, `CLDMID`, `CLDHGH`, `TAUTOT`, `TAULOW`, `TAUMID`, `TAUHGH` | 9a |
| 3-D cloud water/ice content | MERRA-2 `M2T3NPCLD` ✔ | `QL`, `QI`, `CLOUD`, `INCLOUDQL`, `INCLOUDQI`, `TAUCLW`, `TAUCLI`, `RH` | 9a |
| Cloud top | MERRA-2 SLV ✔ | `CLDPRS`, `CLDTMP` | 9a |
| Observed phase / water path / Re | MODIS `MOD08_M3`/`MYD08_M3` v6.1 ✔ | `Cloud_Fraction_Mean_Mean`, `Cloud_Water_Path_Liquid_Mean_Mean`, `Cloud_Water_Path_Ice_Mean_Mean`, `Cloud_Effective_Radius_Liquid_Mean_Mean`, `Cloud_Effective_Radius_Ice_Mean_Mean`, `Cloud_Optical_Thickness_Liquid_Mean_Mean`, `Cloud_Optical_Thickness_Ice_Mean_Mean`, `Cloud_Retrieval_Fraction_Liquid_FMean`, `Cloud_Retrieval_Fraction_Ice_FMean`, `Cloud_Top_Pressure_Mean_Mean`, `Cloud_Top_Temperature_Mean_Mean`, `Atmospheric_Water_Vapor_Mean_Mean` | 9a |
| IR sounder clouds & humidity | AIRS `AIRS3STM.7.0` ✔ | `CloudFrc_A`, `CloudTopPres_A`, `CloudTopTemp_A`, `TotH2OVap_A`, `H2O_MMR_A`, `RelHum_A`, `RelHum_liquid_A` (+ `_D` descending) | 9a |
| Vertical cloud phase (profiles) | CALIPSO `CAL_LID_L2_VFM-Standard-V4-51` ✔; CloudSat `2B-CWC-RO`; EarthCARE | `Feature_Classification_Flags`; `RO_liq_water_content`, `RO_ice_water_content` *(verify)* | 9a |
| Geostationary (Americas), near-real-time | GOES-19/18 ABI L2 | `Phase` (ACTP), `HT` (ACHA), `COD`, `PSD` (CPS), `BCM` (ACM), `TPW` | 9a |
| Reanalysis long record | ERA5 | `total_column_cloud_liquid_water`, `total_column_cloud_ice_water`, `total_column_water_vapour`, `total_cloud_cover`, `specific_cloud_liquid_water_content`, `specific_cloud_ice_water_content` | 11 |
| Precipitation phase | IMERG ✔ | `probabilityLiquidPrecipitation` | 1 |

### G4 Groundwater absorption (infiltration → soil → recharge → aquifer)

| Quantity | Product | Variable(s) | § |
|---|---|---|---|
| **Infiltration (direct)** | MERRA-2 `M2TMNXLND` / `M2T1NXLND` ✔ | `QINFIL` (soil water infiltration rate) | 10 |
| Infiltration (water-balance proxy) | GLDAS Noah ✔ | `Rainf_f_tavg − Qs_acc/Δt − ECanop` (see §10 formula) | 10 |
| Surface runoff (non-infiltrating) | GLDAS `Qs_acc` ✔; NLDAS `Qs` ✔; SMAP L4 `overland_runoff_flux` ✔ | | 1, 10 |
| Recharge / baseflow | GLDAS `Qsb_acc` ✔; MERRA-2 `BASEFLOW` ✔; SMAP L4 `baseflow_flux` ✔; NLDAS `Qsb` ✔ | | 10 |
| Soil moisture by depth | GLDAS `SoilMoi0_10cm_inst` … `SoilMoi100_200cm_inst` ✔; NLDAS `SoilM_*` ✔; SMAP L4 `sm_surface`, `sm_rootzone`, `sm_profile` ✔; SMAP L3 `soil_moisture` ✔; SMERGE `RZSM` ✔ | | 1, 10 |
| Water-table depth | SMAP L4 `depth_to_water_table_from_surface` ✔ (model-based) | | 10 |
| Groundwater storage | GLDAS CLSM GRACE-DA `GWS_tavg` ✔; GRACE-DA-DM `gws_inst` ✔ (percentile) | | 10 |
| Terrestrial water storage | GRACE/GRACE-FO mascon `lwe_thickness` ✔; GLDAS CLSM `TWS_tavg` ✔; MERRA-2 `TWLAND` ✔ | | 10 |
| Well water levels (US) | USGS parameter `72019` (depth to water below land surface), `62610`/`62611` (GW elevation) | | 10 |
| Well water levels (Canada) | NRCan Groundwater Information Network (GIN); provincial observation-well networks | | 10 |
| Soil hydraulic properties | ISRIC SoilGrids ✔ | `wv0010`, `wv0033`, `wv1500` (water content at 10/33/1500 kPa), `sand`, `silt`, `clay`, `bdod`, `soc` | 10 |
| Saturated / wilting fractions | SMAP L4 ✔; MERRA-2 LND ✔ | `land_fraction_saturated`, `land_fraction_wilting`; `FRSAT`, `FRWLT`, `GWETROOT`, `GWETPROF` | 10 |

### G5 Trends: long-record anchors

| Record start | Product |
|---|---|
| 1940/1950 | ERA5 / ERA5-Land |
| 1948 / 1979 | GLDAS-2.0 (Princeton forcing, 1948–2014) / NLDAS-2 (1979–) |
| 1978 | NSIDC-0051 sea ice; AHCCD homogenised station records (GeoMet `ahccd-*`, often 19th century–) |
| 1980 | MERRA-2 |
| 1998 | IMERG V07 (full TRMM-era record) |
| 2000/2002 | MODIS Terra/Aqua; GRACE (2002-04) |
| 2015 | SMAP |
| 2018 | ICESat-2, GRACE-FO |
| 2023 | SWOT |

See §13 for trend-analysis methods and known record discontinuities.

---

## At-a-glance comparison

| Service | Geographic emphasis | Main data types | Programmatic access | Variable discovery |
|---|---|---|---|---|
| [GES DISC](https://disc.gsfc.nasa.gov/) | Global | Gridded atmospheric, land, precipitation, water-cycle and model data | NASA CMR, HTTPS, OPeNDAP, Harmony, Level 3/4 Subsetter | CMR UMM-Var; OPeNDAP DMR/DAS; NetCDF headers |
| [Giovanni](https://giovanni.gsfc.nasa.gov/giovanni/) | Global | Interactive analysis; time-series API | Web app; `api.giovanni.earthdata.nasa.gov/timeseries` | Giovanni variable catalog |
| [AppEEARS](https://appeears.earthdatacloud.nasa.gov/) | Global | Point/area samples from raster products | REST API (async tasks) | `/api/product/{product}` |
| [RCM/EODMS](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index_en.jsp) | Canada + global | SAR imagery, ARD | EODMS REST API (RAPI), STAC | STAC JSON; product XML |
| [NOAA NCEI](https://www.ncei.noaa.gov/access) | Global incl. Canada | Station, climate, ocean | Access Data/Search/Support APIs; CDO v2 | Support service `dataTypes` |
| [GEO.ca](https://geo.ca/) | Canada | Catalogue + linked services | Per-record APIs (OGC, ArcGIS REST, STAC) | Per-service schemas |
| [MSC GeoMet](https://api.weather.gc.ca/) | Canada | Weather, climate, hydrometric, RDPA, SPEI | OGC API Features/Coverages | `/collections/{id}/queryables` |
| [SWOT/PO.DAAC](https://podaac.jpl.nasa.gov/swot) | Global | Water-surface elevation, rivers, lakes | CMR, HTTPS/S3, **Hydrocron REST** | Hydrocron fields; PDDs |
| [NSIDC DAAC](https://nsidc.org/data) | Polar/global | Sea ice, land ice, snow, SMAP, ICESat-2 | CMR + earthaccess, Harmony, HTTPS | CMR UMM-Var; HDF5 headers |
| [PO.DAAC GRACE](https://podaac.jpl.nasa.gov/GRACE) | Global | Terrestrial water storage | CMR + earthaccess | NetCDF header |
| [LAADS DAAC](https://ladsweb.modaps.eosdis.nasa.gov/) | Global | MODIS/VIIRS atmosphere (clouds) | CMR + earthaccess, HTTPS archive | CMR UMM-Var |
| [ASDC (LaRC)](https://asdc.larc.nasa.gov/) | Global | CALIPSO, CERES | CMR + earthaccess | HDF headers |
| [OB.DAAC](https://oceancolor.gsfc.nasa.gov/) | Global ocean/coasts/lakes | Ocean colour (chl-a) | `file_search` API, CMR | NetCDF header |
| [USGS Water Data](https://api.waterdata.usgs.gov/) | USA | Streamflow, groundwater levels | OGC API Features | `/collections/parameter-codes` |
| [Copernicus CDS](https://cds.climate.copernicus.eu/) | Global | ERA5, ERA5-Land | `cdsapi` (REST) | Dataset catalogue pages |
| [ISRIC SoilGrids](https://rest.isric.org/) | Global | Soil properties, water retention | REST, WCS | `/properties/layers` |

---

## Application integration: endpoint quick reference

This is the single table to build connectors from. Every row has a discovery call, a schema call and a data call.

| Source | Discovery | Schema / variables | Data retrieval | Auth | Output |
|---|---|---|---|---|---|
| NASA CMR (all NASA DAACs) | `GET https://cmr.earthdata.nasa.gov/search/collections.umm_json?short_name=X&version=Y` | `GET https://cmr.earthdata.nasa.gov/search/variables.json?concept_id[]=V…` (IDs from `meta.associations.variables`) ✔ | `GET https://cmr.earthdata.nasa.gov/search/granules.json?short_name=X&temporal=a,b&bounding_box=W,S,E,N` → `links[].href` | none for search | JSON |
| Harmony (subset/reformat any CMR collection) | — | — | `GET https://harmony.earthdata.nasa.gov/{collectionConceptId}/ogc-api-coverages/1.0.0/collections/{variable}/coverage/rangeset?subset=lat(S:N)&subset=lon(W:E)&subset=time("t0":"t1")&format=application/x-netcdf4` → job at `/jobs/{jobId}` | EDL bearer | NetCDF4, Zarr, GeoTIFF |
| OPeNDAP (cloud) | — | `…/granules/{granuleUR}.dmr.xml` | `https://opendap.earthdata.nasa.gov/collections/{collectionConceptId}/granules/{granuleUR}.dap.nc4?dap4.ce=/var1;/lat;/lon;/time` | EDL bearer | NetCDF4 |
| Giovanni time series | Giovanni UI catalog | — | `GET https://api.giovanni.earthdata.nasa.gov/timeseries?data={GiovanniVarId}&location=[lat,lon]&time={t0}/{t1}` ✔(route) | EDL bearer | CSV |
| AppEEARS | `GET /api/product` ✔ | `GET /api/product/{product}` ✔ | `POST /api/task` → `GET /api/task/{id}` → `GET /api/bundle/{id}` → `GET /api/bundle/{id}/{file_id}` | AppEEARS token from `POST /api/login` (EDL basic) | CSV, GeoTIFF, NetCDF4 |
| PO.DAAC Hydrocron (SWOT) | — | fields documented per feature | `GET https://soto.podaac.earthdatacloud.nasa.gov/hydrocron/v1/timeseries?feature=Reach&feature_id={id}&start_time=…&end_time=…&output=csv&fields=reach_id,time_str,wse,width,dschg_c,ice_clim_f` ✔ | none | CSV, GeoJSON |
| OB.DAAC | `GET https://oceandata.sci.gsfc.nasa.gov/api/file_search?…&format=json` ✔ | NetCDF header | `GET https://oceandata.sci.gsfc.nasa.gov/getfile/{filename}` | EDL | NetCDF |
| NCEI Access | `GET https://www.ncei.noaa.gov/access/services/search/v1/datasets?…` | `GET https://www.ncei.noaa.gov/access/services/support/v3/datasets/{dataset}.json` ✔ | `GET https://www.ncei.noaa.gov/access/services/data/v1?dataset=…&stations=…&dataTypes=…&startDate=…&endDate=…&format=json` | none | JSON, CSV, NetCDF |
| NCEI CDO v2 | `GET https://www.ncei.noaa.gov/cdo-web/api/v2/datasets` | `…/datatypes?datasetid=GHCND` | `…/data?datasetid=GHCND&stationid=…&startdate=…&enddate=…` | header `token: <CDO token>` | JSON |
| MSC GeoMet | `GET https://api.weather.gc.ca/collections?f=json` ✔ | `GET /collections/{id}/queryables?f=json` ✔ | `GET /collections/{id}/items?f=json&bbox=…&datetime=a/b&limit=…&offset=…` (features); `/collections/{id}/coverage` (rasters, e.g. RDPA) | none | GeoJSON, CSV, GeoTIFF/NetCDF |
| CHN (NRCan ArcGIS) | `GET …/chn_en/MapServer?f=json` | `GET …/MapServer/{layer}?f=json` | `GET …/MapServer/{layer}/query?where=1=1&outFields=*&geometry=…&f=geojson` | none | GeoJSON |
| EODMS (RCM) | `GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/collections` ✔ | `…/wes/rapi/search?collection=RCMImageProducts&…` | order via RAPI `POST …/wes/rapi/order`; ARD via STAC `…/stac/collections/rcm-ard/items` | EODMS account (basic) | GeoTIFF, XML |
| USGS Water Data | `GET https://api.waterdata.usgs.gov/ogcapi/v0/collections` ✔ | `…/collections/parameter-codes/items?f=json` | `…/collections/daily/items?monitoring_location_id=USGS-{site}&parameter_code=72019&datetime=a/b&f=json` | optional API key (api.data.gov) *(verify)* | GeoJSON, CSV |
| Copernicus CDS | `https://cds.climate.copernicus.eu/datasets` | `GET https://cds.climate.copernicus.eu/api/catalogue/v1/collections/{dataset}` ✔ | `cdsapi.Client().retrieve("reanalysis-era5-land", {...})` (API root `https://cds.climate.copernicus.eu/api`) | CDS personal access token + licence acceptance | NetCDF, GRIB |
| ISRIC SoilGrids | `GET https://rest.isric.org/soilgrids/v2.0/properties/layers` ✔ | same | `GET https://rest.isric.org/soilgrids/v2.0/properties/query?lon=…&lat=…&property=wv0033&depth=0-5cm&value=mean` | none (rate-limited, beta) | JSON |
| GOES ABI (NOAA NODD) | `https://noaa-goes19.s3.amazonaws.com/?prefix=ABI-L2-ACTPF/2026/` | NetCDF header | anonymous S3 `s3://noaa-goes19/ABI-L2-…/{yyyy}/{ddd}/{hh}/…nc` | none | NetCDF |

### Authentication for the application

| Credential | How the app obtains it | Header / use | Lifetime |
|---|---|---|---|
| NASA Earthdata Login (EDL) user token | Log in at <https://urs.earthdata.nasa.gov/> → *Generate Token* → *Generate Token* → *Show Token*, or `POST https://urs.earthdata.nasa.gov/api/users/token` with HTTP basic auth. Step-by-step: [§1 Authentication](#authentication-getting-an-earthdata-bearer-token) | `Authorization: Bearer <token>` (GES DISC, NSIDC, PO.DAAC, LAADS, LP DAAC, OB.DAAC, Harmony, Giovanni API) | 60 days; max 2 valid tokens; rotate |
| EDL application approvals | EDL profile → *Applications → Authorized Apps → Approve More Applications* → approve *NASA GESDISC DATA ARCHIVE* (and the other DAAC apps you use) once | Without approval, data URLs return 401/403 even with a valid token | one-time |
| AppEEARS token | `POST https://appeears.earthdatacloud.nasa.gov/api/login` with EDL basic auth | `Authorization: Bearer <token>` | ~48 h |
| NCEI CDO token | Request by email at <https://www.ncei.noaa.gov/cdo-web/token> | `token: <value>` | long-lived; 5 req/s, 10,000/day |
| CDS PAT | CDS profile page; accept each dataset licence | `~/.cdsapirc`: `url: https://cds.climate.copernicus.eu/api` and `key: <PAT>` | long-lived |
| EODMS | EODMS account | HTTP basic on RAPI | account |
| GeoMet, Hydrocron, NCEI Access, SoilGrids, CMR search, NOAA NODD S3 | none | — | — |

Store all credentials in a secrets manager or environment variables (`EARTHDATA_TOKEN`, `CDO_TOKEN`, `CDSAPI_KEY`, `EODMS_USER/EODMS_PASS`). Never ship them to a browser client.

### Ingestion architecture recommendations

1. **Use server-side connectors, not browser calls**, for every EDL-protected source. EDL redirects and cookies do not work from a browser front-end. Proxy them through the backend. GeoMet, Hydrocron and CMR search are open and can be called directly. Check CORS for each before relying on it.
2. **Point time series → API; maps/areas → subset then cache.** Use the Giovanni time-series API, Hydrocron, GeoMet items, NCEI Access and USGS for point series. Use Harmony/OPeNDAP subsetting or AppEEARS area tasks for grids, then store the result as Zarr/NetCDF or Cloud-Optimized GeoTIFF.
3. **Asynchronous jobs**: AppEEARS tasks and Harmony jobs are asynchronous. Poll `GET /task/{id}` or `/jobs/{id}` with back-off, or run them as queued worker jobs.
4. **Pagination**: in CMR, use the `CMR-Search-After` response header (max `page_size=2000`). In GeoMet, use `limit` plus `offset` and follow `links[rel=next]`. In NCEI CDO, use `limit≤1000` plus `offset`.
5. **Store provenance per value**: product short name, version, variable, units, request URL, access timestamp and quality flag. Without it, trend results cannot be reproduced (§13).
6. **Normalise units at ingestion**. For example, GLDAS `Rainf_f_tavg` is kg m⁻² s⁻¹, which is ×3600 for mm h⁻¹. GLDAS `Qs_acc` is kg m⁻² per 3 h. GRACE `lwe_thickness` is in cm. MERRA-2 `SLP` is in Pa (Giovanni shows hPa).
7. **Python clients**: `earthaccess` (NASA auth, search, open), `harmony-py`, `xarray` + `h5netcdf`/`pydap`, `cdsapi`, `owslib`/`requests` for OGC APIs, `podaac-data-subscriber`, `pystac-client` for STAC.

Minimal Python connector example (NASA, any CMR product):

```python
import earthaccess, xarray as xr
earthaccess.login(strategy="environment")          # EARTHDATA_TOKEN or EARTHDATA_USERNAME/PASSWORD
res = earthaccess.search_data(short_name="GLDAS_NOAH025_3H", version="2.1",
                              temporal=("2024-01-01", "2024-01-31"),
                              bounding_box=(-141, 41, -52, 84))     # Canada
ds = xr.open_mfdataset(earthaccess.open(res), engine="h5netcdf")
sm = ds[["SoilMoi0_10cm_inst", "Qs_acc", "Qsb_acc", "SWE_inst"]]
```

---

## 1. NASA GES DISC

### Official resources

- Portal: <https://disc.gsfc.nasa.gov/>
- Data Access how-to collection: <https://disc.gsfc.nasa.gov/information/howto?keywords=data%20access&title=Data%20Access>
- Python tutorial: <https://github.com/nasa/gesdisc-tutorials/blob/main/notebooks/How_to_Access_GES_DISC_Data_Using_Python.ipynb>
- Earthdata CMR search API: <https://cmr.earthdata.nasa.gov/search/site/docs/search/api.html>
- GES DISC HTTPS data: <https://data.gesdisc.earthdata.nasa.gov/data/>
- Cloud OPeNDAP: <https://opendap.earthdata.nasa.gov/>
- Harmony: <https://harmony.earthdata.nasa.gov/docs>
- GES DISC Level 3/4 Subsetter and Regridder documentation: <https://disc.gsfc.nasa.gov/information/documents?keywords=subsetter>
- Hydrology time-series tools page: <https://disc.gsfc.nasa.gov/information/tools?title=Hydrology%20Time%20Series>

### APIs and access methods

| Purpose | Endpoint or method |
|---|---|
| Find collections | `https://cmr.earthdata.nasa.gov/search/collections.json?provider=GES_DISC&keyword=precipitation` |
| Find granules | `https://cmr.earthdata.nasa.gov/search/granules.json?collection_concept_id=...&temporal=...&bounding_box=...` |
| List variables of a collection ✔ | `collections.umm_json?short_name=…&version=…` → `meta.associations.variables` → `variables.json?concept_id[]=…` |
| Download a granule | HTTPS URL under `https://data.gesdisc.earthdata.nasa.gov/data/` |
| Stream/subset a granule | OPeNDAP URL under `https://opendap.earthdata.nasa.gov/collections/{collection-id}/granules/{granule}` |
| Subset/regrid/reformat | Harmony OGC API Coverages (see the quick reference above) or the GES DISC L3/4 Subsetter |
| Point time series | Giovanni time-series API (§2a). The old Hydrology Data Rods `timeseries.cgi` is discontinued ✔ |
| Inspect variables | OPeNDAP `.dmr.html`, `.dds`, `.das`, or NetCDF/HDF metadata |
| Python access | `earthaccess.search_data`, `earthaccess.download`, `earthaccess.open`; `xarray`/`pydap` for OPeNDAP |

CMR discovery parameters commonly include `keyword`, `short_name`, `version`, `provider`, `temporal`, `bounding_box`, `polygon`, `point`, `page_size`, `page_num`, and `cloud_hosted`.

### Variables

Variables are collection-specific. Common GES DISC hydrology and water-cycle variables include:

- Precipitation: precipitation rate, accumulated precipitation, convective and non-convective precipitation.
- Soil and land water: soil moisture, soil wetness, soil temperature, evapotranspiration, runoff, infiltration, baseflow, snow water equivalent, groundwater and terrestrial water storage.
- Atmosphere: total precipitable water, humidity, temperature, pressure, wind, cloud liquid/ice water, cloud fraction.
- Coordinates and dimensions: `time`, `lat`/`latitude`, `lon`/`longitude`, vertical levels, sometimes ensemble/member.
- Quality and provenance: quality flags, uncertainty/error estimates, observation counts, scale/offset, fill value, valid range, units, standard name, product version.

### Concrete fetchable variables (✔ = full list from CMR)

| Product | Variables | Goal |
|---|---|---|
| GPM IMERG Final Half-Hourly `GPM_3IMERGHH.07` ✔ | `Grid/precipitation`, `Grid/precipitationQualityIndex`, `Grid/probabilityLiquidPrecipitation`, `Grid/randomError`, `Grid/Intermediate/precipitationUncal`, `Grid/Intermediate/MWprecipitation`, `Grid/Intermediate/MWprecipSource`, `Grid/Intermediate/MWobservationTime`, `Grid/Intermediate/IRprecipitation`, `Grid/Intermediate/IRinfluence`, `Grid/lat`, `Grid/lon`, `Grid/time` | G2, G3 |
| GLDAS Noah `GLDAS_NOAH025_3H.2.1` / `GLDAS_NOAH10_3H.2.1` / `GLDAS_NOAH025_M.2.1` ✔ | `Albedo_inst`, `AvgSurfT_inst`, `CanopInt_inst`, `ECanop_tavg`, `ESoil_tavg`, `Evap_tavg`, `LWdown_f_tavg`, `Lwnet_tavg`, `PotEvap_tavg`, `Psurf_f_inst`, `Qair_f_inst`, `Qg_tavg`, `Qh_tavg`, `Qle_tavg`, `Qs_acc`, `Qsb_acc`, `Qsm_acc`, `Rainf_f_tavg`, `Rainf_tavg`, `RootMoist_inst`, `SWE_inst`, `SWdown_f_tavg`, `SnowDepth_inst`, `Snowf_tavg`, `SoilMoi0_10cm_inst`, `SoilMoi10_40cm_inst`, `SoilMoi40_100cm_inst`, `SoilMoi100_200cm_inst`, `SoilTMP0_10cm_inst`, `SoilTMP10_40cm_inst`, `SoilTMP40_100cm_inst`, `SoilTMP100_200cm_inst`, `Swnet_tavg`, `Tair_f_inst`, `Tveg_tavg`, `Wind_f_inst` | G1, G2, G4 |
| GLDAS CLSM GRACE-DA `GLDAS_CLSM025_DA1_D.2.2` ✔ | `GWS_tavg` (groundwater storage), `TWS_tavg` (terrestrial water storage), `SoilMoist_S_tavg`, `SoilMoist_RZ_tavg`, `SoilMoist_P_tavg`, `Qs_tavg`, `Qsb_tavg`, `Qsm_tavg`, `SWE_tavg`, `SnowDepth_tavg`, `SnowT_tavg`, `Evap_tavg`, `ESoil_tavg`, `ECanop_tavg`, `TVeg_tavg`, `EvapSnow_tavg`, `CanopInt_tavg` | **G4** |
| GRACE-DA drought indicators `GRACEDADM_CLSM0125US_7D.4.0` (CONUS) ✔, `GRACEDADM_CLSM025GL_7D.3.0` (global) ✔ | `gws_inst`, `rtzsm_inst`, `sfsm_inst` (percentiles) | G4 |
| MERRA-2 single-level `M2T1NXSLV.5.12.4` ✔ | `TQV`, `TQL`, `TQI`, `CLDPRS`, `CLDTMP`, `T2M`, `T2MDEW`, `T2MWET`, `QV2M`, `QV10M`, `PS`, `SLP`, `TS`, `U2M`, `V2M`, `U10M`, `V10M`, `U50M`, `V50M`, `ZLCL`, `PBLTOP`, `TO3`, `TOX`, `Q250`, `Q500`, `Q850`, `H250`/`H500`/`H850`/`H1000`, `T250`/`T500`/`T850`, `OMEGA500`, `TROPPB`, `TROPPT`, `TROPPV`, `TROPQ`, `TROPT`, `DISPH` | G3 |
| MERRA-2 surface flux `M2T1NXFLX.5.12.4` (hourly) / `M2TMNXFLX` (monthly) ✔ | `PRECTOT`, `PRECTOTCORR`, `PRECSNO`, `PRECCON`, `PRECLSC`, `PRECANV`, `EVAP`, `EFLUX`, `HFLUX`, `FRSEAICE`, `PBLH`, `SPEED`, `SPEEDMAX`, `ULML`, `VLML`, `QLML`, `TLML` | G1, G2 |
| MERRA-2 radiation `M2T1NXRAD.5.12.4` ✔ | `CLDTOT`, `CLDLOW`, `CLDMID`, `CLDHGH`, `TAUTOT`, `TAULOW`, `TAUMID`, `TAUHGH`, `ALBEDO`, `SWGDN`, `LWGAB`, `LWTUP`, `LWTUPCLR`, `SWTNT`, `SWTNTCLR` | G3 |
| MERRA-2 3-D cloud `M2T3NPCLD.5.12.4` ✔ | `QL`, `QI`, `CLOUD`, `INCLOUDQL`, `INCLOUDQI`, `TAUCLW`, `TAUCLI`, `CFCU`, `DTRAIN`, `RH`, `lev` | **G3** |
| MERRA-2 land `M2TMNXLND.5.12.4` (also hourly `M2T1NXLND`) ✔ | `QINFIL` (infiltration), `BASEFLOW`, `RUNOFF`, `TWLAND` (total land water storage), `GWETTOP`, `GWETROOT`, `GWETPROF`, `SFMC`, `RZMC`, `PRMC`, `FRSAT`, `FRUNST`, `FRWLT`, `SNOMAS`, `SNODP`, `FRSNO`, `PRECTOTLAND`, `PRECSNOLAND`, `EVLAND`, `EVPSOIL`, `EVPTRNS`, `EVPINTR`, `EVPSBLN`, `WCHANGE`, `TSOIL1`–`TSOIL6`, `LAI` | **G4**, G1 |
| MERRA-2 land ice `M2TMNXGLC.5.12.4` ✔ | `RUNOFF`, `SNOMAS_GL`, `SNOWDP_GL`, `SNICEALB`, `ASNOW_GL`, `WESNEXT`, `WESNSC` | G1 |
| MERRA-2 ocean `M2TMNXOCN.5.12.4` ✔ | `FRSEAICE`, `TSKINICE`, `TSKINWTR`, `RAINOCN`, `PRECSNOOCN`, `EFLUXICE`, `EFLUXWTR` | G1 |
| AIRS L3 monthly `AIRS3STM.7.0` (daily `AIRS3STD`) ✔ | `CloudFrc_A`, `CloudTopPres_A`, `CloudTopTemp_A`, `CoarseCloudFrc_A`, `FineCloudFrc_A`, `TotH2OVap_A`, `H2O_MMR_A`, `H2O_MMR_Surf_A`, `RelHum_A`, `RelHum_liquid_A`, `RelHumSurf_A`, `SurfAirTemp_A`, `SurfSkinTemp_A`, `Temperature_A`, `OLR_A`, `ClrOLR_A` (`_D` = descending; `_ct`/`_sdev` companions) | G3 |
| FLDAS `FLDAS_NOAH01_C_GL_M.001` ✔ | `Evap_tavg`, `Qs_tavg`, `Qsb_tavg`, `Rainf_f_tavg`, `SWE_inst`, `SnowCover_inst`, `SnowDepth_inst`, `SoilMoi00_10cm_tavg` … `SoilMoi100_200cm_tavg`, `SoilTemp*_tavg` | G2, G4 |
| NLDAS-2 (CONUS + southern Canada, 25–53°N) `NLDAS_NOAH0125_H/M.2.0` ✔ | see §1a | G2, G4 |
| SMERGE `SMERGE_RZSM0_40CM.2.0` (CONUS) ✔ | `RZSM`, `CCI_ano`, `smflag` | G4 |

Example OPeNDAP constraint expression (IMERG V07, note the group path):

```text
...?dap4.ce=/Grid/precipitation;/Grid/lat;/Grid/lon;/Grid/time
```

### 1a. GES DISC "Hydrology Time Series" variables (from the tools page)

Source: variable search on <https://disc.gsfc.nasa.gov/information/tools?title=Hydrology%20Time%20Series>, as found by the project team on 2026-11-14. Each display label is mapped to its requestable variable name (✔ = name verified in CMR for that collection). Request these through the Giovanni time-series API (§2a), OPeNDAP or Harmony. The legacy Data Rods endpoint is discontinued.

**Coverage warning:** `NLDAS_*`, `GRACEDADM_CLSM0125US_7D` and `SMERGE_*` cover CONUS only (NLDAS reaches about 53°N, so it includes only southern Canada). For Canada-wide work use GLDAS, MERRA-2, IMERG, or `GRACEDADM_CLSM025GL_7D` (global).

#### GLDAS_NOAH025_3H_2.1 (global, 0.25°, 3-hourly, 2000–)

| Display label (units) | Variable | Goal |
|---|---|---|
| Albedo (%) | `Albedo_inst` ✔ | G1 |
| Average surface skin temperature (K) | `AvgSurfT_inst` ✔ | |
| Baseflow-groundwater runoff (kg m-2) | `Qsb_acc` ✔ | **G4** |
| Canopy water evaporation (W m-2) | `ECanop_tavg` ✔ | G2 |
| Direct evaporation from bare soil (W m-2) | `ESoil_tavg` ✔ | G2 |
| Downward longwave radiation flux (W m-2) | `LWdown_f_tavg` ✔ | |
| Downward shortwave radiation flux (W m-2) | `SWdown_f_tavg` ✔ | |
| Evapotranspiration (kg m-2 s-1) | `Evap_tavg` ✔ | G2 |
| Ground heat flux (W m-2) | `Qg_tavg` ✔ | |
| Latent heat net flux (W m-2) | `Qle_tavg` ✔ | G2 |
| Near surface air temperature (K) | `Tair_f_inst` ✔ | |
| Near surface wind speed (m s-1) | `Wind_f_inst` ✔ | |
| Net longwave radiation flux (W m-2) | `Lwnet_tavg` ✔ | |
| Net shortwave radiation flux (W m-2) | `Swnet_tavg` ✔ | |
| Plant canopy surface water (kg m-2) | `CanopInt_inst` ✔ | G4 |
| Potential evaporation rate (W m-2) | `PotEvap_tavg` ✔ | G2 |
| Rain precipitation rate (kg m-2 s-1) | `Rainf_tavg` ✔ | G2 |
| Root zone soil moisture (kg m-2) | `RootMoist_inst` ✔ | **G4** |
| Sensible heat net flux (W m-2) | `Qh_tavg` ✔ | |
| Snow depth (m) | `SnowDepth_inst` ✔ | G1 |
| Snow depth water equivalent (kg m-2) | `SWE_inst` ✔ | G1 |
| Snow melt (kg m-2) | `Qsm_acc` ✔ | G1 |
| Snow precipitation rate (kg m-2 s-1) | `Snowf_tavg` ✔ | G1 |
| Soil moisture content (0–10 cm) (kg m-2) | `SoilMoi0_10cm_inst` ✔ | **G4** |
| Soil moisture content (10–40 cm) (kg m-2) | `SoilMoi10_40cm_inst` ✔ | **G4** |
| Soil moisture content (40–100 cm) (kg m-2) | `SoilMoi40_100cm_inst` ✔ | **G4** |
| Soil moisture content (100–200 cm) (kg m-2) | `SoilMoi100_200cm_inst` ✔ | **G4** |
| Soil temperature (0–10 / 10–40 / 40–100 / 100–200 cm) (K) | `SoilTMP0_10cm_inst`, `SoilTMP10_40cm_inst`, `SoilTMP40_100cm_inst`, `SoilTMP100_200cm_inst` ✔ | G1 (frozen soil) |
| Specific humidity (kg kg-1) | `Qair_f_inst` ✔ | |
| Storm surface runoff (kg m-2) | `Qs_acc` ✔ | **G4** (non-infiltrated) |
| Surface air pressure (Pa) | `Psurf_f_inst` ✔ | |
| Total precipitation rate (kg m-2 s-1) | `Rainf_f_tavg` ✔ | G2 |

Also in the collection but not listed by the tool: `Tveg_tavg` (transpiration) ✔.

#### GLDAS_NOAH025_3H_2.0 (global, 0.25°, 3-hourly, 1948–2014; use it to extend 2.1 backwards)

Same variable names as 2.1 ✔. The tool lists: `Albedo_inst`, `AvgSurfT_inst`, `Qsb_acc`, `ECanop_tavg`, `ESoil_tavg`, `LWdown_f_tavg`, `SWdown_f_tavg`, `Qg_tavg`, `Qle_tavg`, `Tair_f_inst`, `Wind_f_inst`, `Lwnet_tavg`, `Swnet_tavg`, `CanopInt_inst`, `PotEvap_tavg`, `Psurf_f_inst` ("Pressure"), `Rainf_tavg`, `RootMoist_inst`, `Qh_tavg`, `SnowDepth_inst`, `SWE_inst`, `Qsm_acc`, `SoilMoi0_10cm_inst`, `SoilMoi10_40cm_inst`, `SoilMoi40_100cm_inst`, `SoilMoi100_200cm_inst`, `SoilTMP0_10cm_inst`, `SoilTMP10_40cm_inst`, `SoilTMP100_200cm_inst`, `Qair_f_inst`, `Qs_acc`, `Rainf_f_tavg`, `Tveg_tavg` (Transpiration).

**Trend caution:** GLDAS 2.0 (Princeton forcing) and 2.1 (GDAS/GPCP forcing) are different model runs. Do not splice them into one series without testing the 2000–2014 overlap for a step change (§13).

#### GPM_3IMERGHH_07 (global 60°N–60°S full, 0.1°, half-hourly, 1998–)

| Display label | Variable |
|---|---|
| Multi-satellite precipitation estimate with gauge calibration – Final Run (mm/hr) | `precipitation` ✔ |
| Probability of liquid phase – Final Run (percent) | `probabilityLiquidPrecipitation` ✔ |
| Quality Index for precipitation field – Final Run (index) | `precipitationQualityIndex` ✔ |
| Random error for gauge-calibrated multi-satellite precipitation – Final Run (mm/hr) | `randomError` ✔ |

Note: IMERG coverage poleward of 60° is incomplete (IR-only gaps, snow/ice surfaces), which matters for northern Canada.

#### GRACEDADM_CLSM0125US_7D_4.0 (CONUS, 0.125°, weekly)

| Display label | Variable |
|---|---|
| Groundwater storage percentile (%) | `gws_inst` ✔ |
| Root zone soil moisture percentile (%) | `rtzsm_inst` ✔ |
| Surface soil moisture percentile (%) | `sfsm_inst` ✔ |

These are percentiles relative to a 1948–2012 climatology (drought indicators), not absolute storage. For absolute groundwater, use `GLDAS_CLSM025_DA1_D` `GWS_tavg`.

#### M2I1NXLFO_5.12.4 (MERRA-2 instantaneous land-surface forcing)

| Display label | Variable |
|---|---|
| Surface air temperature over land, Instantaneous (K) | `TLML` ✔ |
| Surface specific humidity, Instantaneous (1) | `QLML` ✔ |
| Surface wind speed, Instantaneous (m s-1) | `SPEEDLML` ✔ |

Also available: `HLML`, `PS` ✔.

#### M2T1NXFLX_5.12.4 (MERRA-2 surface flux, hourly)

| Display label | Variable |
|---|---|
| Bias corrected total surface precipitation, time average (kg/m^2/s) | `PRECTOTCORR` ✔ |
| Evaporation from turbulence, time average (kg m-2 s-1) | `EVAP` ✔ |
| Sensible heat flux from turbulence, time average (W/m2) | `HFLUX` ✔ |
| Surface eastward wind, time average (m s-1) | `ULML` ✔ |
| Surface northward wind, time average (m s-1) | `VLML` ✔ |
| Surface wind maximum speed (m s-1) | `SPEEDMAX` ✔ |
| Surface wind speed, time average (m s-1) | `SPEED` ✔ |
| Total surface precipitation, time average (kg/m^2/s) | `PRECTOT` ✔ |

#### M2T1NXLFO_5.12.4 (MERRA-2 land-surface forcing, time-averaged)

| Display label | Variable |
|---|---|
| Incident shortwave radiation land, time average (W m-2) | `SWGDN` ✔ |
| Surface absorbed longwave radiation, time average (W m-2) | `LWGAB` ✔ |

Also available: `PRECCUCORR`, `PRECLSCORR`, `PRECSNOCORR` (bias-corrected convective, large-scale and snow precipitation), `SWLAND`, `PARDF`, `PARDR` ✔.

#### M2T1NXSLV_5.12.4 (MERRA-2 single-level diagnostics)

| Display label | Variable | Goal |
|---|---|---|
| 10-meter Eastward wind (m/s) | `U10M` ✔ | |
| 10-meter Northward wind (m/s) | `V10M` ✔ | |
| 50-meter eastward wind (m/s) | `U50M` ✔ | |
| 50-meter northward wind (m/s) | `V50M` ✔ | |
| Cloud top temperature (K) | `CLDTMP` ✔ | G3 |
| Sea level pressure (hPa in the tool; Pa in the file) | `SLP` ✔ | |
| Surface skin temperature (K) | `TS` ✔ | |
| Total column ozone (Dobsons) | `TO3` ✔ | |
| Total precipitable water vapor (kg m-2) | `TQV` ✔ | G3 |

**For cloud composition, add** `TQL` (total precipitable liquid water), `TQI` (total precipitable ice water) and `CLDPRS` (cloud-top pressure) ✔. They are in the same collection even though the tool list omits them.

#### NLDAS_FORA0125_H_2.0 (NLDAS-2 primary forcing, hourly, 1979–)

| Display label | Variable |
|---|---|
| 10-m Meridional wind speed (m s-1) | `Wind_N` ✔ |
| 10-m Zonal wind speed (m s-1) | `Wind_E` ✔ |
| 2-m Specific humidity (kg kg-1) | `Qair` ✔ |
| 2-m Temperature (K) | `Tair` ✔ |
| Convective Available Potential Energy (J kg-1) | `CAPE` ✔ |
| Fraction of total precipitation that is convective | `CRainf_frac` ✔ |
| Longwave radiation flux downwards (W m-2) | `LWdown` ✔ |
| Potential evaporation (kg m-2) | `PotEvap` ✔ |
| Shortwave radiation flux downwards (W m-2) | `SWdown` ✔ |
| Surface pressure (Pa) | `PSurf` ✔ |
| Total precipitation (kg m-2) | `Rainf` ✔ |

#### NLDAS_MOS0125_H_2.0 (Mosaic LSM)

| Display label | Variable |
|---|---|
| Ground heat flux (W m-2) | `Qg` ✔ |
| Latent heat flux (W m-2) | `Qle` ✔ |
| Sensible heat flux (W m-2) | `Qh` ✔ |
| Soil moisture content (0–100 cm) (kg m-2) | `SoilM_0_100cm` ✔ |
| Soil moisture content (0–10 cm) | `SoilM_0_10cm` ✔ |
| Soil moisture content (0–200 cm) | `SoilM_0_200cm` ✔ |
| Soil moisture content (10–40 cm) | `SoilM_10_40cm` ✔ |
| Soil moisture content (40–200 cm) | `SoilM_40_200cm` ✔ |
| Soil temperature (K) | `SoilT` ✔ |
| Subsurface runoff (baseflow) (kg m-2) | `Qsb` ✔ |
| Surface runoff (non-infiltrating) (kg m-2) | `Qs` ✔ |
| Total evapotranspiration (kg m-2) | `Evap` ✔ |

#### NLDAS_NOAH0125_H_2.0 (Noah LSM)

| Display label | Variable |
|---|---|
| Canopy water evaporation (W m-2) | `ECanop` ✔ |
| Direct evaporation from bare soil (W m-2) | `ESoil` ✔ |
| Frozen precipitation (snowfall) (kg m-2) | `Snowf` ✔ |
| Ground heat flux (W m-2) | `Qg` ✔ |
| Latent heat flux (W m-2) | `Qle` ✔ |
| Liquid precipitation (rainfall) (kg m-2) | `Rainf` ✔ |
| Liquid soil moisture content (0–10 / 10–40 / 40–100 / 100–200 cm) | `SMLiq_0_10cm`, `SMLiq_10_40cm`, `SMLiq_40_100cm`, `SMLiq_100_200cm` ✔ |
| Longwave radiation flux downwards (W m-2) | `LWdown` ✔ |
| Net longwave radiation flux (W m-2) | `LWnet` ✔ |
| Net shortwave radiation flux (W m-2) | `SWnet` ✔ |
| Plant canopy surface water (kg m-2) | `CanopInt` ✔ |
| Potential evapotranspiration (W m-2) | `PotEvap` ✔ |
| Root zone soil moisture (kg m-2) | `RootMoist` ✔ |
| Sensible heat flux (W m-2) | `Qh` ✔ |
| Shortwave radiation flux downwards (W m-2) | `SWdown` ✔ |
| Snow cover (fraction) | `SnowFrac` ✔ |
| Snow depth (m) | `SnowDepth` ✔ |
| Snow phase-change heat flux (W m-2) | `Qf` ✔ |
| Snow Water Equivalent (kg m-2) | `SWE` ✔ |
| Snowmelt (kg m-2) | `Qsm` ✔ |
| Soil moisture availability (0–100 / 0–200 cm) (%) | `SMAvail_0_100cm`, `SMAvail_0_200cm` ✔ |
| Soil moisture content (0–10 / 10–40 / 40–100 / 100–200 / 0–100 / 0–200 cm) | `SoilM_0_10cm`, `SoilM_10_40cm`, `SoilM_40_100cm`, `SoilM_100_200cm`, `SoilM_0_100cm`, `SoilM_0_200cm` ✔ |
| Soil temperature (0–10 / 10–40 / 40–100 / 100–200 cm) (K) | `SoilT_0_10cm`, `SoilT_10_40cm`, `SoilT_40_100cm`, `SoilT_100_200cm` ✔ |
| Streamflow (m^3 s-1) | `Streamflow` ✔ |
| Surface albedo (%) | `Albedo` ✔ |
| Transpiration (W m-2) | `TVeg` ✔ |

The difference between total and liquid soil moisture (`SoilM_* − SMLiq_*`) is the **frozen soil water** in that layer, a direct G1/G4 variable for infiltration-limiting frozen ground.

#### NLDAS_VIC0125_H_2.0 (VIC LSM)

| Display label | Variable |
|---|---|
| Ground heat flux (W m-2) | `Qg` ✔ |
| Sensible heat flux (W m-2) | `Qh` ✔ |
| Soil moisture content (0–100 cm) | `SoilM_0_100cm` ✔ |
| Soil moisture content VIC layer 1 / 2 / 3 | `SoilM_layer1`, `SoilM_layer2`, `SoilM_layer3` ✔ |
| Soil moisture content VIC total column depth | `SoilM_total` ✔ |
| Soil temperature VIC layer 1 / 2 / 3 (K) | `SoilT_layer1`, `SoilT_layer2`, `SoilT_layer3` ✔ |
| Subsurface runoff (baseflow) (kg m-2) | `Qsb` ✔ |
| Total evapotranspiration (kg m-2) | `Evap` ✔ |

VIC layer depths vary per grid cell. Do not compare `SoilM_layerN` directly with the fixed-depth Noah/Mosaic layers.

#### SMERGE_RZSM0_40CM_2.0 (CONUS, 0.125°, daily)

| Display label | Variable |
|---|---|
| Averaged soil moisture of 0–40 cm layer (m3/m3) | `RZSM` ✔ |
| CCI derived soil moisture anomalies of 0–40 cm layer (m3/m3) | `CCI_ano` ✔ |

Also: `smflag` ✔ (quality flag).

**Multi-model note:** NLDAS Noah, Mosaic and VIC are three models driven by the same forcing. The spread between them is a useful structural-uncertainty estimate for G4 trends. Report a trend as robust only if the models agree in sign.

### Authentication: getting an Earthdata bearer token

GES DISC data, OPeNDAP and Harmony requests require NASA Earthdata Login plus approval of the *NASA GESDISC DATA ARCHIVE* application in the EDL profile. Use `earthaccess.login()` or a bearer token. Do not hard-code credentials.

Each team member who runs the backend needs their own account and token. Do not share one token.

**Step 1: create an Earthdata Login account (once)**

1. Open <https://urs.earthdata.nasa.gov/users/new> and register. It is free.
2. Confirm the e-mail address. Until you do, data downloads fail.

**Step 2: approve the GES DISC application (once)**

1. Log in at <https://urs.earthdata.nasa.gov/>.
2. In the profile sub-navigation, open **Applications → Authorized Apps**.
3. At the bottom of the page, click **Approve More Applications**.
4. Search for `NASA GESDISC DATA ARCHIVE` and click **Approve**. Accept the End User License Agreement.
5. Check that it now appears in the list of approved applications.
6. If downloads from a `*.gesdisc.eosdis.nasa.gov` host still fail with 401/403, also approve every other app whose name contains "GESDISC".

Without this step, a valid token still gets 401/403 on GES DISC data URLs.

**Step 3: generate the token**

1. Log in at <https://urs.earthdata.nasa.gov/>. You land on your profile page.
2. In the sub-navigation, click **Generate Token**.
3. Click the **Generate Token** button at the bottom of the page.
4. Click **Show Token** and copy the value. Click **X** next to a token to revoke it.

Limits: a token is valid for **60 days**, and you can have at most **two** valid tokens at once. Delete one before creating a third. Put a reminder in the calendar to rotate it.

Scripted alternative (HTTP basic auth with your EDL username and password; returns 403 if you already have two tokens):

```bash
curl -s -u "$EARTHDATA_USERNAME" -X POST https://urs.earthdata.nasa.gov/api/users/token   # create
curl -s -u "$EARTHDATA_USERNAME" https://urs.earthdata.nasa.gov/api/users/tokens          # list
```

Docs: <https://urs.earthdata.nasa.gov/documentation/for_users/user_token>

**Step 4: give the token to the app**

Put it in an environment variable or a git-ignored `.env` file. Never commit it and never send it to the browser front-end.

```bash
export EARTHDATA_TOKEN='<paste token>'
```

```python
import earthaccess
earthaccess.login(strategy="environment")   # reads EARTHDATA_TOKEN
```

For plain HTTP calls (GES DISC HTTPS, OPeNDAP, Harmony, Giovanni API), send the header `Authorization: Bearer $EARTHDATA_TOKEN`.

Alternative without a token: `earthaccess.login(strategy="netrc")` reads `~/.netrc` with the line `machine urs.earthdata.nasa.gov login <user> password <pass>` (file mode `600`).

**Step 5: check that it works**

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer $EARTHDATA_TOKEN" \
  "https://api.giovanni.earthdata.nasa.gov/timeseries?data=<GiovanniVarId>&location=[48.2,16.4]&time=2024-01-01T00:00:00/2024-01-02T00:00:00"
```

`200` means the token works. `401 Bad or missing token` means the token is wrong or expired. A 401/403 only on GES DISC data URLs usually means Step 2 is missing.

---

## 2. NASA Giovanni

### Official resources

- Giovanni: <https://giovanni.gsfc.nasa.gov/giovanni/>
- User manual: <https://giovanni.gsfc.nasa.gov/giovanni/doc/UsersManualworkingdocument.docx.html>
- NASA Earthdata Giovanni overview: <https://www.earthdata.nasa.gov/data/tools/giovanni>

### 2a. Giovanni time-series API (for the application)

Giovanni now provides an authenticated REST endpoint for area-averaged or point time series, which replaces the discontinued Hydrology Data Rods:

```text
GET https://api.giovanni.earthdata.nasa.gov/timeseries
    ?data={GiovanniVariableId}
    &location=[{lat},{lon}]
    &time={start}/{end}
Authorization: Bearer <EARTHDATA_TOKEN>
```

- Endpoint and route verified ✔. An unauthenticated call returns `401 Bad or missing token`.
- `GiovanniVariableId` is `{ShortName}_{Version with dots → underscores}_{Variable}`, for example `GPM_3IMERGHH_07_precipitation`, `GLDAS_NOAH025_3H_2_1_SoilMoi0_10cm_inst`, `M2T1NXSLV_5_12_4_TQV` *(verify the exact ID in the Giovanni variable panel; it is shown as the variable's "Data ID")*.
- The response is CSV with a short header block (variable metadata) followed by `timestamp,value` rows. Parse past the header.
- Best use: point series for all §1a variables. For maps, use Harmony or OPeNDAP.

### Interactive use

A Giovanni session selects variables, time range, spatial extent, plot/analysis type and output format. Use it for:

- Variable and dataset discovery (the "Data ID" for the API).
- Time-series, map, anomaly, correlation, histogram, and comparison analyses.
- Quick-look validation of what the application computes.

### Concrete Giovanni selections

Giovanni exposes the underlying GES DISC names, including:

- IMERG V07: `precipitation`, `probabilityLiquidPrecipitation`, `randomError`.
- MERRA-2: `PRECTOTCORR`, `PRECTOT`, `EVAP` (FLX); `T2M`, `QV2M`, `TQV`, `TQL`, `TQI`, `CLDTMP` (SLV); `CLDTOT` (RAD); `QINFIL`, `BASEFLOW`, `TWLAND` (LND).
- GLDAS: `Rainf_f_tavg`, `Evap_tavg`, `Qs_acc`, `Qsb_acc`, `SoilMoi0_10cm_inst`, `RootMoist_inst`, `SWE_inst`.
- MODIS atmosphere L3 (MOD08/MYD08) and AIRS cloud/water-vapour variables.
- Derived operations: time average, area average, anomaly, climatology, trend, minimum, maximum, standard deviation, correlation. The Acker et al. (2009) SeaWiFS chl-a paper in this folder used this kind of Giovanni time-series analysis.

Record both the displayed label and the product short name/version.

---

## 3. NASA AppEEARS

### Official resources

- Portal/API: <https://appeears.earthdatacloud.nasa.gov/>
- API documentation: <https://appeears.earthdatacloud.nasa.gov/api/>
- Area tutorial: <https://github.com/nasa/AppEEARS-Data-Resources/blob/main/Python/tutorials/AppEEARS_API_Area.ipynb>
- Point tutorial: <https://github.com/nasa/AppEEARS-Data-Resources/blob/main/Python/tutorials/AppEEARS_API_Point.ipynb>

AppEEARS is a spatial/temporal extraction service for analysis-ready products (NASA/USGS/LP DAAC). It also serves several NSIDC (SMAP, snow) and ECOSTRESS products ✔.

### Base URL and endpoints

Base URL: `https://appeears.earthdatacloud.nasa.gov/api`

| Endpoint | Purpose | Authentication |
|---|---|---|
| `POST /login` | Obtain a Bearer token using NASA Earthdata Login (HTTP basic) | Yes |
| `POST /logout` | Revoke a token | Yes |
| `GET /product` | List products; supports `limit`, `offset`, `pretty` | No |
| `GET /product/{product}` | List layers and metadata for one product/version | No |
| `GET /quality/{product}` | List quality layers/decoding information | No |
| `GET /quality/{product}/{qualitylayer}/{value}` | Decode a QA bit-field value | No |
| `POST /task` | Submit a point or area extraction task | Yes |
| `GET /task` | List the user’s tasks | Yes |
| `GET /task/{task_id}` | Task status (`pending`, `processing`, `done`) | Yes |
| `DELETE /task/{task_id}` | Delete a task | Yes |
| `GET /bundle/{task_id}` | List output files of a completed task | Yes |
| `GET /bundle/{task_id}/{file_id}` | Download one output file | Yes |
| `GET /spatial/proj` | List supported output projections | No |

### Product/layer metadata fields

`GET /product/{product}` returns layer objects with fields such as `Layer`, `Description`, `Units`, `DataType`, `Dimensions`, `XSize`, `YSize`, `ScaleFactor`, `AddOffset`, `FillValue`, `ValidMin`, `ValidMax`, `IsQA`, `QualityLayers`, and `QualityProductAndVersion`.

### Task parameters

- `task_type`: `area` or `point`; `task_name`.
- `params.dates[]`: `startDate`, `endDate` (MM-DD-YYYY), optional `recurring`, `yearRange`.
- `params.layers[]`: `{ "product": "SPL4SMGP.008", "layer": "Geophysical_Data_sm_rootzone" }`.
- Area: `params.geo` (GeoJSON FeatureCollection), `params.output.format.type` (`geotiff` | `netcdf4`), `params.output.projection`.
- Point: `params.coordinates[]` with `latitude`, `longitude`, `id`, `category`.

### Concrete AppEEARS products and layers (✔ = from live `/product/{id}`)

| Product | Fetchable layers | Goal |
|---|---|---|
| `MOD10A1.061` / `MYD10A1.061` ✔ | `NDSI_Snow_Cover`, `NDSI_Snow_Cover_Basic_QA`, `NDSI_Snow_Cover_Algorithm_Flags_QA`, `Snow_Albedo_Daily_Tile`, `orbit_pnt`, `granule_pnt` | G1 |
| `MOD10A2.061`, `VNP10A1.002`, `VJ110A1.002` ✔ | 8-day max snow extent; VIIRS snow cover | G1 |
| `SPL4SMGP.008` ✔ | `Geophysical_Data_sm_surface`, `Geophysical_Data_sm_rootzone`, `Geophysical_Data_sm_profile`, `Geophysical_Data_baseflow_flux`, `Geophysical_Data_overland_runoff_flux`, `Geophysical_Data_depth_to_water_table_from_surface`, `Geophysical_Data_land_evapotranspiration_flux`, `Geophysical_Data_land_fraction_saturated`, `Geophysical_Data_land_fraction_snow_covered`, `Geophysical_Data_snow_mass`, … | **G4**, G1 |
| `SPL3SMP_E.006`, `SPL3SMP.009` ✔ | `Soil_Moisture_Retrieval_Data_AM_soil_moisture`, `..._retrieval_qual_flag`, PM equivalents *(verify layer prefixes)* | G4 |
| `SPL3FTP.004` ✔ | `Freeze_Thaw_Retrieval_Data_Global_freeze_thaw`, `..._retrieval_qual_flag`, `..._open_water_body_fraction` | G1 |
| `MOD16A2GF.061` / `MYD16A2GF.061` / `MOD16A3GF.061` ✔ | `ET_500m`, `LE_500m`, `PET_500m`, `PLE_500m`, `ET_QC_500m` | G2 |
| `ECO_L3T_JET.002` ✔ | `ETdaily`, `ETinstUncertainty`, `PTJPLSMinst`, `PTJPLSMsoil`, `PTJPLSMcanopy`, `PTJPLSMinterception`, `STICinst`, `BESSinst`, `MOD16inst`, `cloud`, `water` | G2 |
| `ECO_L3T_SM.002` ✔ | Downscaled soil moisture | G4 |
| `MOD44W.061` ✔ | `water_mask`, `water_mask_QA`, `seven_class` | G2 |
| `ASTWBD_NC.001`, `ASTWBD_ATTNC.001` ✔ | ASTER water-body elevation and attributes | G2 |
| `WaterBalance_Monthly_Historical_GRIDMET.015` (US) ✔ | `AET`, `PET`, `Deficit`, `Rain`, `Runoff`, `Soilwater`, `Accumswe` | G2, G4 |
| `MOD11A1.061` | `LST_Day_1km`, `LST_Night_1km`, `QC_Day`, `QC_Night`, `Emis_31`, `Emis_32` | context |
| `MOD13Q1.061` | `250m 16 days NDVI`, `250m 16 days EVI`, `250m 16 days VI Quality`, `250m 16 days pixel reliability` | context |
| `SRTMGL1_NC.003` | `SRTMGL1_DEM`, `SRTMGL1_NUM` | terrain |

Do not infer physical units or scale from a layer name; read `ScaleFactor`/`Units` from `/product/{id}`.

---

## 4. RADARSAT Constellation Mission (RCM)

### Official resources

- Canadian open-data record: <https://donnees-data.asc-csa.gc.ca/en/dataset/rcm>
- EODMS archive: <https://www.eodms-sgdot.nrcan-rncan.gc.ca/index_en.jsp>
- EODMS REST API (RAPI) docs: <https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/help> *(verify path)*; Python client `eodms-api-client` / `py-eodms-rapi`
- RCM data directory: <https://donnees-data.asc-csa.gc.ca/users/OpenData_DonneesOuvertes/pub/RCM/>
- SAR tutorial: <https://github.com/asc-csa/Synthetic_Aperture_Radar_Tutorial>
- RCM product specification: [RCM-SP-52-9092 Product Specification](https://download-telecharger.services.geo.ca/pub/csa_asc/Space-technology_Technologie-spatiale/radarsat_constellation_mission_plan/RCM-SP-52-9092_Product_Spec_1-15_Public.pdf)
- RCM ARD/STAC collection, when available: <https://www.eodms-sgdot.nrcan-rncan.gc.ca/stac/collections/rcm-ard>

### Access APIs (for the application)

| Step | Endpoint |
|---|---|
| List collections | `GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/collections` ✔ (HTTP 200) |
| Search | `GET …/wes/rapi/search?collection=RCMImageProducts&query=…&geometry=…&resultField=…&maxResults=…` |
| Record metadata | `GET …/wes/rapi/record/RCMImageProducts/{recordId}` |
| Order | `POST …/wes/rapi/order` → `GET …/wes/rapi/order?orderId=…` for download URLs |
| ARD (STAC) | `GET …/stac/collections/rcm-ard/items?bbox=…&datetime=…` |

Ordering is asynchronous and needs an EODMS account. Some RCM products are restricted to government users.

### RCM variables and metadata

- Backscatter: `Beta0`, `Sigma0`, `Gamma0`.
- Polarization: `HH`, `HV`, `VH`, `VV`. Compact polarimetry (right-circular transmit): `RH`, `RV`.
- Acquisition metadata: beam/mode, start/end time, orbit/pass direction, `incidenceAngle`, look direction, swath, `pixelSpacing`, resolution, footprint.
- Geolocation, calibration LUTs, noise floor, terrain correction, quality masks (layover, shadow, no-data).

### Water/ice use cases

| Goal | RCM approach |
|---|---|
| G1 Lake/river ice, sea ice | `HH`+`HV` Sigma0 texture and ratio; CIS operational charts are derived from RCM |
| G2 Flood / open-water extent | Low `Sigma0` thresholding (specular water) in `HH`/`VV`; flooded vegetation from double-bounce brightening in `HH` |
| G4 Near-surface soil wetness | Change detection in `VV`/`HH` Sigma0 (only qualitative without calibration models) |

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
| Access Search Service | `https://www.ncei.noaa.gov/access/services/search/v1/datasets` and `/data` | Discover datasets and stations |
| Access Support Service ✔ | `https://www.ncei.noaa.gov/access/services/support/v3/datasets/{dataset}.json` | Lists all `dataTypes` of a dataset (141 for `daily-summaries`) |
| Access Order Service | See [Order Service docs](https://www.ncei.noaa.gov/access/search/documentation/order-service/) | Orders |
| CDO v2 | `https://www.ncei.noaa.gov/cdo-web/api/v2` | Station/dataset/datatype/data queries; token required |
| NOAA OneStop | <https://data.noaa.gov/onestop/> | Broad discovery |

### Access Data request parameters

`dataset`, `stations`, `startDate`, `endDate`, `dataTypes`, `bbox`, `format`, `includeAttributes`, `includeStationName`, `includeStationLocation`, `units`, `limit`, plus dataset-specific options. Formats: CSV, SSV, JSON, PDF, NetCDF depending on dataset. Canadian stations use GHCN IDs with the `CA` prefix. Find them with the Search Service `bbox` filter rather than guessing IDs.

### Concrete NCEI variables

| Dataset | Fetchable `dataTypes` | Goal |
|---|---|---|
| `daily-summaries` (GHCN-Daily) ✔ | Core: `PRCP`, `SNOW`, `SNWD`, `TMAX`, `TMIN`, `TAVG`. **Water/ice extras ✔:** `WESD` (water equivalent of snow on ground), `WESF` (water equivalent of snowfall), `THIC` (ice thickness on water), `GAHT` (river height vs gauge), `FRGT`/`FRGB` (frozen-ground layer top/base), `EVAP` (pan evaporation), `MNPN`/`MXPN` (pan water temp), `WDMV` (wind movement over pan), `DAPR`/`MDPR` (multiday precip), `SN32`/`SX32` (soil temperature, bare ground, 10 cm), `ACMC`/`ACSC` (cloudiness), `PSUN`/`TSUN` (sunshine) | G1, G2, G3, G4 |
| `global-hourly` | `TMP`, `DEW`, `SLP`, `WND`, `VIS`, `AA1`–`AA3` (liquid precipitation), `AJ1` (snow depth), `GA1`–`GA3` (cloud layers), `GF1` (sky condition) | G2, G3 |
| `global-summary-of-the-year` | `PRCP`, `SNOW`, `SNWD`, `TAVG`, `TMAX`, `TMIN`, `DP01`, `DP10`, `DSND`, `DSNW`, `DT00`, `DT32`, `DX32`, `DX90` | G5 |
| NOAA CDR (via NCEI) | Passive-microwave sea-ice concentration CDR ✔ (CMR); AMSU/MHS Hydrological Properties CDR ✔ (CMR: total precipitable water, cloud liquid water, ice water path, rain rate, snow cover/SWE, sea ice *(verify names)*) | G1, G3 |

Example:

```text
https://www.ncei.noaa.gov/access/services/data/v1?dataset=daily-summaries&stations=USW00094728&
startDate=2020-01-01&endDate=2020-12-31&dataTypes=PRCP,SNOW,SNWD,WESD,THIC&format=json&includeAttributes=true&units=metric
```

Per-element availability varies by station. `THIC`, `WESD` and `EVAP` are sparse. Query `/search/v1/data?dataset=daily-summaries&dataTypes=THIC&bbox=…` first to find stations that actually carry them.

---

## 6. GEO.ca and Canadian geospatial services

### GEO.ca

- Portal: <https://geo.ca/home/>; Getting started: <https://geo.ca/getting-started/>

GEO.ca is a catalogue, not one API. For every record, inspect the title, publisher, licence, extent, distribution links, service type and URL, layer/field schema, CRS, units and update frequency.

### Canadian Hydrospatial Network (CHN)

- Dataset: <https://open.canada.ca/data/en/dataset/ae385105-e48c-4b54-bd0f-dfb7303301cb>
- ArcGIS REST service: <https://maps-cartes.services.geo.ca/server_serveur/rest/services/NRCan/chn_en/MapServer>

Feature layers: `Hydrolocation` (1), `Geonames` (3), `Flow direction` (4), `Flowline (large-scale)` (5), `Flowline (medium-scale)` (6), `Flowline (small-scale)` (7), `Flowline (smaller-scale)` (8), `Work Unit` (9), `Catchment Aggregate` (10), `Catchment` (11), `Waterbody` (12).

App endpoint: `GET …/MapServer/{layerId}/query?where=1%3D1&outFields=*&geometry={xmin,ymin,xmax,ymax}&geometryType=esriGeometryEnvelope&inSR=4326&outSR=4326&f=geojson`. Use catchments to aggregate gridded G2/G4 variables per watershed.

### MSC GeoMet-OGC-API

- Landing page: <https://api.weather.gc.ca/>; OpenAPI: <https://api.weather.gc.ca/openapi?f=json>
- Documentation: <https://eccc-msc.github.io/open-data/msc-geomet/readme_en/>

| Endpoint | Purpose |
|---|---|
| `/collections` | List collections (104 as of 2026-11-14 ✔) |
| `/collections/{collectionId}` | Collection metadata |
| `/collections/{collectionId}/queryables` | Filterable fields ✔ |
| `/collections/{collectionId}/items` | Query features (`bbox`, `datetime`, `limit`, `offset`, `sortby`, `properties`, `skipGeometry`, field filters such as `STATION_NUMBER=02HA003`) |
| `/collections/{collectionId}/coverage` | Raster subsets (RDPA, climate scenarios, SPEI) |
| `/processes` | Processing services |

No authentication. Use `f=json` or `f=csv`. Default `limit` is small, so always page.

### Water-relevant GeoMet collections ✔

| Collection | Content | Goal |
|---|---|---|
| `hydrometric-stations` | Station metadata (WSC) | G2 |
| `hydrometric-realtime` | Real-time level/discharge (last 30 days) | G2 |
| `hydrometric-daily-mean`, `hydrometric-monthly-mean` | HYDAT historical means | G2, G5 |
| `hydrometric-annual-statistics`, `hydrometric-annual-peaks` | Annual min/max, peaks | G2, G5 |
| `climate-stations`, `climate-daily`, `climate-hourly`, `climate-monthly`, `climate-normals` | Station climate | G1, G2 |
| `ahccd-stations`, `ahccd-annual`, `ahccd-seasonal`, `ahccd-monthly`, `ahccd-trends` | Adjusted and homogenized Canadian climate data, **pre-computed trends** | **G5** |
| `ltce-precipitation`, `ltce-snowfall`, `ltce-temperature` | Long-term climate extremes | G5 |
| `weather:rdpa:10km:24f`, `weather:rdpa:10km:6f` (+ 15 km, preliminary) | Regional Deterministic Precipitation Analysis (gridded) | G2 |
| `climate:spei-1/3/12:historical`, `…:projected` | Standardized Precipitation-Evapotranspiration Index | G2, G4, G5 |
| `climate:indices:historical/projected`, `climate:cmip5:*`, `climate:candcsu6:*`, `climate:dcs:*` | Downscaled climate indices and scenarios | G5 |

### Concrete field names ✔

- `hydrometric-realtime`: `STATION_NUMBER`, `STATION_NAME`, `PROV_TERR_STATE_LOC`, `IDENTIFIER`, `DATETIME`, `DATETIME_LST`, `LEVEL`, `LEVEL_SYMBOL_EN`, `LEVEL_SYMBOL_FR`, `DISCHARGE`, `DISCHARGE_SYMBOL_EN`, `DISCHARGE_SYMBOL_FR`.
  - The `*_SYMBOL_EN` values include codes such as **B = backwater (ice conditions)**, E = estimated and A = partial day. This is a direct G1 river-ice indicator.
- `climate-daily`: `CLIMATE_IDENTIFIER`, `STN_ID`, `STATION_NAME`, `PROVINCE_CODE`, `LOCAL_DATE`, `LOCAL_YEAR`, `LOCAL_MONTH`, `LOCAL_DAY`, `TOTAL_PRECIPITATION`, `TOTAL_RAIN`, `TOTAL_SNOW`, `SNOW_ON_GROUND`, `MAX_TEMPERATURE`, `MIN_TEMPERATURE`, `MEAN_TEMPERATURE`, `MAX_REL_HUMIDITY`, `MIN_REL_HUMIDITY`, `HEATING_DEGREE_DAYS`, `COOLING_DEGREE_DAYS`, `SPEED_MAX_GUST`, `DIRECTION_MAX_GUST`, each with a `*_FLAG` companion.
- `ahccd-annual`: `identifier__identifiant`, `station_id__id_station`, `province__province`, `lat__lat`, `lon__long`, `period_group__groupe_periode`, `period_value__valeur_periode`, `year__annee`, `rain__pluie`, `snow__neige`, `total_precip__precip_totale`, `temp_min__temp_min`, `temp_mean__temp_moyenne`, `temp_max__temp_max`, `pressure_sea_level__pression_niveau_mer`, `pressure_station__pression_station`, `wind_speed__vitesse_vent`, plus `*_units__*_unites`.
- `ahccd-trends`: `station_id__id_station`, `station_name__nom_station`, `province__province`, `elevation__elevation`, `measurement_type__type_mesure`, `period__periode`, `year_range__annees`, `trend_value__valeur_tendance`, `joined__rejoint`.

Examples:

```text
https://api.weather.gc.ca/collections/hydrometric-daily-mean/items?STATION_NUMBER=02HA003&datetime=1990-01-01/2025-12-31&limit=10000&f=json
https://api.weather.gc.ca/collections/climate-daily/items?CLIMATE_IDENTIFIER=6158355&datetime=2000-01-01/2025-12-31&properties=LOCAL_DATE,TOTAL_PRECIPITATION,TOTAL_SNOW,SNOW_ON_GROUND&limit=10000&f=csv
https://api.weather.gc.ca/collections/ahccd-trends/items?province__province=ON&f=json
```

---

## 7. SWOT (Surface Water and Ocean Topography)

### Official resources

- CSA mission page: <https://www.asc-csa.gc.ca/eng/satellites/swot/>
- PO.DAAC SWOT portal: <https://podaac.jpl.nasa.gov/swot>
- PO.DAAC Cookbook: <https://podaac.github.io/tutorials/quarto_text/SWOT.html>
- Hydrocron API docs: <https://podaac.github.io/hydrocron/>
- User Handbook: [SWOT User Handbook](https://archive.podaac.earthdata.nasa.gov/podaac-ops-cumulus-docs/web-misc/swot_mission_docs/D-109532_SWOT_UserHandbook_RevA_20250311_sig-final.pdf)
- SWORD river database (reach/node IDs): <https://www.swordexplorer.com/> *(verify)*

### Access methods

| Method | Use |
|---|---|
| **Hydrocron REST API** ✔ | Per-reach/node/lake time series as CSV/GeoJSON. Best fit for an application |
| CMR collection/granule search | `short_name=SWOT_L2_HR_RiverSP_D` (Version D) or `SWOT_L2_HR_RiverSP_2.0` ✔ |
| `podaac-data-subscriber` / `podaac-data-downloader` | Bulk download |
| HTTPS / S3 (us-west-2) | Granules; Earthdata credentials |

Hydrocron example (✔ returned live data):

```text
GET https://soto.podaac.earthdatacloud.nasa.gov/hydrocron/v1/timeseries
    ?feature=Reach            # Reach | Node | PriorLake
    &feature_id=63470800171   # SWORD reach_id / node_id / lake_id
    &start_time=2024-01-01T00:00:00Z&end_time=2024-04-01T00:00:00Z
    &output=csv               # csv | geojson
    &fields=reach_id,time_str,wse,width,dschg_c,ice_clim_f
```

The response includes `*_units` columns automatically. The fill value is `-999999999999.0`, so filter it out before analysis.

### Hydrology products

| Product family | Short name (Version D) | Content |
|---|---|---|
| Pixel Cloud | `SWOT_L2_HR_PIXC_D` *(verify suffix)* | Water-pixel heights, classification, geolocation |
| Raster | `SWOT_L2_HR_Raster_D` | Gridded WSE, water fraction (100 m / 250 m) |
| River Single Pass | `SWOT_L2_HR_RiverSP_D` ✔ | Reach (~10 km) and node (~200 m) shapefiles |
| Lake Single Pass | `SWOT_L2_HR_LakeSP_D` ✔ | Lake polygons (prior/observed/unassigned) |

### Concrete SWOT field names

- **River reach/node:** `reach_id`, `node_id`, `time_str` ✔, `wse` ✔, `wse_u`, `wse_r_u`, `width` ✔, `width_u`, `slope`, `slope_u`, `slope2`, `area_total`, `area_tot_u`, `area_detct`, `d_x_area`, `dschg_c` ✔ (consensus discharge), `dschg_c_u`, `dschg_gc`, `dschg_m` (MOMMA), `dschg_b` (BAM), `dschg_h` (HiVDI), `dschg_o` (MetroMan), `dschg_s` (SADS), `dschg_i` (SIC4DVar), `reach_q` (summary quality), `reach_q_b` (quality bitmask), `ice_clim_f` ✔ (climatological ice flag), `ice_dyn_f` (dynamic ice flag), `dark_frac`, `xovr_cal_q`.
- **Lake:** `lake_id`, `obs_id`, `time_str`, `wse`, `wse_u`, `area_total`, `area_tot_u`, `area_detct`, `ds1_l`, `ds1_q`, `ds2_l`, `ds2_q` (storage change, linear/quadratic methods), `quality_f`, `ice_clim_f`, `ice_dyn_f`, `partial_f`.

Unmarked names come from the Version C/D Product Description Documents. Confirm them against the `.dbf` of one downloaded granule or by requesting them through Hydrocron, which errors on unknown fields. Discharge (`dschg_*`) is often fill-valued for reaches that lack prior calibration.

Goal mapping: G2 (`wse`, `width`, `dschg_c`, `area_total`, lake `ds*`); G1 (`ice_clim_f`, `ice_dyn_f`, which mask ice-affected passes). SWOT started science operations in mid-2023, so trend records are still short (§13).

---

## 8. Ice and snow: NSIDC DAAC and related (G1)

### Resources and access

- NSIDC data search: <https://nsidc.org/data/data-access-tool> (uses CMR); all NSIDC Earthdata products appear in CMR under provider `NSIDC_CPRD` (cloud) or `NSIDC_ECS` ✔.
- Access: `earthaccess` (`short_name=…`), Harmony subsetting for most HDF5 products, HTTPS from `https://n5eil01u.ecs.nsidc.org/` *(legacy)* / cloud S3. All need an EDL bearer token.
- NSIDC "NOAA@NSIDC" and legacy products (`NSIDCV0` provider, e.g. `NSIDC-0447` ✔) are HTTPS downloads from `https://noaadata.apps.nsidc.org/` or `https://daacdata.apps.nsidc.org/` *(verify per product page)*.

### Products and variables

| Product (CMR short name) | Variables | Resolution / record |
|---|---|---|
| `NSIDC-0051` v2 ✔ Sea-ice concentration, NASA Team | Per-platform concentration fields (e.g. `F17_ICECON`) *(verify)* | 25 km polar stereographic, daily/monthly, 1978– |
| NOAA/NSIDC Sea Ice CDR (G02202 / NCEI copy ✔) | `cdr_seaice_conc`, `stdev_of_cdr_seaice_conc`, `qa_of_cdr_seaice_conc` *(verify)* | 25 km, 1978– |
| `AU_SI12` ✔ AMSR-E/AMSR2 Unified sea ice | Daily concentration NH/SH, brightness temperatures | 12.5 km, 2002– (gap Oct 2011–Jul 2012) |
| `ATL07` v7 ✔ Sea-ice height | `height_segment_height`, `height_segment_type`, `height_segment_quality` *(verify)* | along-track, 2018– |
| `ATL10` v7 ✔ Sea-ice freeboard | `beam_fb_height`, `beam_fb_sigma` *(verify)* | along-track |
| `ATL06` v7 ✔ Land-ice height | `land_ice_segments/h_li`, `h_li_sigma`, `atl06_quality_summary`, `latitude`, `longitude`, `delta_time`, `dem_h`, `bsnow_h`, `cloud_flg_atm` ✔ | 40 m segments |
| `ATL15` v5/v6 ✔ Gridded land-ice height change | `delta_h`, `dhdt` *(verify group names)* | 1–40 km grids, quarterly |
| `ATL13` v7 ✔ Inland water surface | `ht_water_surf`, `stdev_water_surf`, `water_depth` *(verify)* | along-track, lakes/rivers, G2 |
| `AU_DySno` v1 ✔ AMSR Unified daily SWE | `SWE_NorthernDaily` *(verify)* | 25 km EASE-Grid, 2002– |
| `NSIDC-0447` ✔ CMC daily snow depth analysis | snow depth (cm) | ~24 km, 1998– (Canadian Meteorological Centre) |
| `VNP10A1F` v2 ✔ VIIRS cloud-gap-filled snow | `CGF_NDSI_Snow_Cover`, `Cloud_Persistence`, `Basic_QA` *(verify)* | 375 m daily, 2012– |
| `MOD10A1.061` (via AppEEARS ✔, §3) | `NDSI_Snow_Cover`, `Snow_Albedo_Daily_Tile` | 500 m daily, 2000– |
| `SPL3FTP.004` ✔ SMAP freeze/thaw | `freeze_thaw`, `retrieval_qual_flag`, `transition_direction`, `open_water_body_fraction` (group `Freeze_Thaw_Retrieval_Data_Global/`) | 36 km daily, 2015– |
| NOAA IMS Snow and Ice (G02156) | Snow/ice classification (land snow, sea ice, lake ice) | 1/4/24 km daily, 1997– *(verify)* |
| Canadian Ice Service charts (NSIDC G02171 for Arctic regional SIGRID-3) | Egg-code fields: total concentration `CT`, partial `CA/CB/CC`, stage of development `SA/SB/SC`, form `FA/FB/FC` | weekly, 1968– *(verify access)* |

### Canadian-specific ice sources

- **Canadian Ice Service (ECCC)**: daily/weekly ice charts for Canadian waters, the Great Lakes and the Arctic (SIGRID-3 shapefiles). Distribution has moved between the CIS Archive, the ECCC Datamart (`https://dd.weather.gc.ca/`) and GeoMet WMS. Confirm the current endpoint on <https://www.canada.ca/en/environment-climate-change/services/ice-forecasts-observations.html>.
- **GeoMet hydrometric `B` symbol** (ice backwater) and **GHCN-D `THIC`** give station-level river/lake ice indicators (§5, §6).
- **NOAA GLERL Great Lakes ice cover**: daily concentration grids and historical (1973–) ice cover, <https://www.glerl.noaa.gov/data/ice/>.

---

## 9. Surface-water extent and water quality (G2)

| Product | Access | Variables / layers |
|---|---|---|
| OPERA `OPERA_L3_DSWX-HLS_V1` ✔ (30 m, 2023–) | CMR provider `POCLOUD`; per-layer GeoTIFF granule assets | `WTR` (water classification), `BWTR` (binary water), `CONF` (confidence), `DIAG`, `WTR-1`, `WTR-2`, `LAND`, `SHAD`, `CLOUD`, `DEM` |
| OPERA `OPERA_L3_DSWX-S1_V1` ✔ (SAR, cloud-independent) | as above | `WTR`, `BWTR`, `CONF` |
| MODIS Global Flood `MCDWD_L3_NRT` ✔ (250 m, NRT) | LANCE: CMR provider `LANCEMODIS`, `https://nrt3.modaps.eosdis.nasa.gov/` | Flood/water layers (1-, 2-, 3-day composites) |
| `MOD44W.061` ✔ | AppEEARS | `water_mask`, `seven_class` |
| JRC Global Surface Water (1984–) | Google Earth Engine `JRC/GSW1_4/GlobalSurfaceWater`; tiles from <https://global-surface-water.appspot.com/download> | `occurrence`, `change_abs`, `change_norm`, `seasonality`, `recurrence`, `transition`, `max_extent` |
| OB.DAAC ocean colour `MODISA_L3m_CHL` ✔ (Aqua MODIS chl-a; PACE OCI from 2024; SeaWiFS 1997–2010) | `GET https://oceandata.sci.gsfc.nasa.gov/api/file_search?sensor_id=…&dtid=…&sdate=…&edate=…&subType=1&search=*CHL*&format=json` ✔ → `GET https://oceandata.sci.gsfc.nasa.gov/getfile/{file}` (EDL) | `chlor_a`, `palette`; related suites `KD` (`Kd_490`), `POC` (`poc`), `RRS` (`Rrs_*`) |

The Acker et al. (2009) paper in this folder (`paper20090042747.pdf`) analyses SeaWiFS `chlor_a` trends in river-influenced coastal regions with Giovanni. The same workflow applies to MODIS-Aqua and PACE `chlor_a` for river-plume water-quality trends. In turbid coastal and inland water, CDOM and sediment bias chl-a, so treat it as an optical indicator rather than true chlorophyll.

### 9a. Cloud composition (G3)

| Source | Access endpoint | Variables | Record |
|---|---|---|---|
| MERRA-2 `M2T1NXSLV`, `M2T1NXRAD`, `M2T3NPCLD` ✔ | GES DISC (CMR/OPeNDAP/Harmony/Giovanni API) | `TQL`, `TQI`, `TQV`, `CLDPRS`, `CLDTMP`; `CLDTOT`, `CLDLOW`, `CLDMID`, `CLDHGH`, `TAU*`; `QL`, `QI`, `CLOUD`, `INCLOUDQL`, `INCLOUDQI` | 1980– |
| MODIS Atmosphere L3 `MOD08_D3`/`MOD08_M3`, `MYD08_*` v6.1 ✔ (1°) | LAADS: CMR provider `LAADS`; `https://ladsweb.modaps.eosdis.nasa.gov/archive/allData/61/MOD08_M3/{yyyy}/{ddd}/` (EDL bearer); Giovanni | `Cloud_Fraction_Mean_Mean`, `Cloud_Retrieval_Fraction_Liquid_FMean`, `Cloud_Retrieval_Fraction_Ice_FMean`, `Cloud_Water_Path_Liquid_Mean_Mean`, `Cloud_Water_Path_Ice_Mean_Mean`, `Cloud_Effective_Radius_Liquid_Mean_Mean`, `Cloud_Effective_Radius_Ice_Mean_Mean`, `Cloud_Optical_Thickness_Liquid_Mean_Mean`, `Cloud_Optical_Thickness_Ice_Mean_Mean`, `Cloud_Top_Pressure_Mean_Mean`, `Cloud_Top_Temperature_Mean_Mean`, `Atmospheric_Water_Vapor_Mean_Mean`, phase histograms `Cloud_Phase_Infrared_*` ✔ | 2000/2002– |
| MODIS L2 `MOD06_L2` (1 km/5 km swath) | LAADS | `Cloud_Phase_Optical_Properties`, `Cloud_Effective_Radius`, `Cloud_Optical_Thickness`, `Cloud_Water_Path`, `Cloud_Top_Height`, `Cloud_Mask_1km` | |
| AIRS `AIRS3STD`/`AIRS3STM` v7 ✔ | GES DISC | `CloudFrc_A/D`, `CloudTopPres_A/D`, `CloudTopTemp_A/D`, `TotH2OVap_A/D`, `H2O_MMR_A`, `RelHum_A`, `RelHum_liquid_A` | 2002– |
| CALIPSO lidar `CAL_LID_L2_VFM-Standard-V4-51` ✔; `CAL_LID_L2_05kmCLay` | ASDC: CMR provider `LARC_CLOUD`; earthaccess | `Feature_Classification_Flags` (cloud vs aerosol, ice/water phase bits), layer top/base altitude, `Ice_Water_Phase` *(verify)* | 2006–2023 (mission ended) |
| CloudSat `2B-CWC-RO`, `2B-CLDCLASS-LIDAR` | CloudSat DPC, <https://www.cloudsat.cira.colostate.edu/> (registration; SFTP) | `RO_liq_water_content`, `RO_ice_water_content`, `RO_liq_effective_radius`, `RO_ice_effective_radius`, `RO_liq_water_path`, `RO_ice_water_path`; `CloudLayerType`, `CloudPhase` *(verify)* | 2006–2023 |
| EarthCARE (ESA/JAXA, launched 2024) | ESA EarthCARE dissemination (ESA account); product IDs such as `CPR_CLD_2A`, `ATL_ICE_2A`, `ACM_CAP_2B` *(verify)* | Cloud water/ice content, ice effective radius, synergistic phase | 2024– (successor to CloudSat/CALIPSO) |
| GOES-19 (East) / GOES-18 (West) ABI L2 | Anonymous S3: `s3://noaa-goes19/ABI-L2-ACTPF/…`, `ABI-L2-ACHAF`, `ABI-L2-CODF`, `ABI-L2-CPSF`, `ABI-L2-ACMF`, `ABI-L2-TPWF` (F = full disk, C = CONUS) | `Phase`, `HT`, `COD`, `PSD`, `BCM`, `TPW` | 2017–, 10-min |
| ERA5 single/pressure levels | CDS (§11) | `total_column_cloud_liquid_water`, `total_column_cloud_ice_water`, `total_column_rain_water`, `total_column_snow_water`, `total_column_water_vapour`, `total_cloud_cover`, `low/medium/high_cloud_cover`; levels: `specific_cloud_liquid_water_content`, `specific_cloud_ice_water_content`, `fraction_of_cloud_cover` | 1940– |
| GPM DPR `2A.GPM.DPR` (GPM_2ADPR) | GES DISC/PPS | `precipRateNearSurface`, `phaseNearSurface`, `zFactorCorrected` *(verify group paths)* | 2014– |

**Composition guidance:** "cloud composition" here means phase partitioning (liquid vs ice) and water amount. The most comparable pair for trends is MERRA-2 `TQL`/`TQI` against MODIS `Cloud_Water_Path_Liquid/Ice_Mean_Mean`. Reanalysis cloud water is model-diagnosed, and MODIS water path is daytime-only and conditional on retrieved cloudy pixels. Multiply by `Cloud_Retrieval_Fraction_*_FMean` to get a grid-mean value comparable with reanalysis.

---

## 10. Groundwater absorption, soil water and storage (G4)

### Concept chain and how to measure each link

```text
Precipitation ─► Interception ─► Infiltration ─► Soil moisture (0–10, 10–40, 40–100, 100–200 cm)
     │                               │                     │
     └─► Surface runoff (Qs)         └─► Evapotranspiration └─► Drainage/recharge (Qsb, BASEFLOW)
                                                                   │
                                                     Groundwater storage (GWS) ─► TWS (GRACE)
```

| Link | Direct variable | Proxy / derivation |
|---|---|---|
| Infiltration | MERRA-2 `QINFIL` ✔ (kg m⁻² s⁻¹) | GLDAS: `I ≈ Rainf_f_tavg·Δt − Qs_acc − (ECanop_tavg/λ)·Δt − ΔCanopInt` (λ = 2.5×10⁶ J kg⁻¹; Δt = 10800 s for 3-hourly) |
| Frozen-soil infiltration limit | NLDAS `SoilM_* − SMLiq_*` ✔ (frozen water); SMAP `freeze_thaw` ✔; GLDAS `SoilTMP0_10cm_inst < 273.15 K` | |
| Soil water by depth | GLDAS `SoilMoi*_inst` ✔; SMAP L4 `sm_surface` (0–5 cm), `sm_rootzone` (0–100 cm), `sm_profile` ✔ | SMAP L3 `soil_moisture` (0–5 cm, observed) ✔ |
| Recharge / baseflow | GLDAS `Qsb_acc` ✔; MERRA-2 `BASEFLOW` ✔; SMAP L4 `baseflow_flux` ✔ | Recharge ≈ ΔGWS + baseflow (with GRACE-DA) |
| Groundwater storage | GLDAS CLSM DA `GWS_tavg` ✔ (mm) | GRACE: `GWS = TWS − SM − SWE − CanopInt − SurfaceWater` |
| Water-table depth | SMAP L4 `depth_to_water_table_from_surface` ✔ (model) | USGS `72019`; Canadian provincial wells |
| Total water storage | GRACE `lwe_thickness` ✔; CLSM `TWS_tavg` ✔; MERRA-2 `TWLAND` ✔ | |

### GRACE/GRACE-FO mascons (PO.DAAC)

| Item | Value |
|---|---|
| Collection | `TELLUS_GRAC-GRFO_MASCON_CRI_GRID_RL06.3_V4` ✔ (JPL, coastal-resolution-improved) |
| Variables ✔ | `lwe_thickness` (cm, anomaly vs 2004.0–2009.999 mean), `uncertainty`, `scale_factor` (apply for land hydrology), `land_mask`, `mascon_ID`, `GAD`, `time`, `time_bounds`, `lat`, `lon` |
| Access | `earthaccess.search_data(short_name="TELLUS_GRAC-GRFO_MASCON_CRI_GRID_RL06.3_V4")`; PO.DAAC HTTPS/S3; also CSR and GSFC mascons for an ensemble |
| Resolution | 0.5° grid, but the true resolution is about 3° (~300 km mascons). Do not interpret single pixels |
| Record | 2002-04 → 2017-06 (GRACE), **gap to 2018-05**, 2018-06 → (GRACE-FO); also scattered missing months |

### SMAP (NSIDC)

| Product | Key variables ✔ | Notes |
|---|---|---|
| `SPL4SMGP.008` (9 km, 3-hourly, 2015–) | `sm_surface`, `sm_rootzone`, `sm_profile`, `sm_*_wetness`, `sm_*_pctl`, `baseflow_flux`, `overland_runoff_flux`, `depth_to_water_table_from_surface`, `land_evapotranspiration_flux`, `land_fraction_saturated/unsaturated/wilting/snow_covered`, `snow_mass`, `snow_depth`, `snow_melt_flux`, `precipitation_total_surface_flux`, `soil_temp_layer1…6` (group `Geophysical_Data/`) | Best single G4 product; also via AppEEARS |
| `SPL3SMP_E.006` (9 km daily) | `soil_moisture`, `soil_moisture_error`, `retrieval_qual_flag`, `freeze_thaw_fraction`, `radar_water_body_fraction`, `clay_fraction`, `bulk_density` (groups `Soil_Moisture_Retrieval_Data_AM/`, `_PM/`) | Observation-based; use `retrieval_qual_flag` = 0/8 only |

### Station groundwater and soil data

| Source | Endpoint | Variables |
|---|---|---|
| USGS Water Data OGC API ✔ (replaces legacy `waterservices.usgs.gov`, which is being decommissioned) | `https://api.waterdata.usgs.gov/ogcapi/v0/collections/{daily|continuous|field-measurements|monitoring-locations|parameter-codes}/items?…&f=json` | Parameter codes: `72019` depth to water below land surface (ft), `62610` GW level above NGVD29, `62611` GW level above NAVD88, `00060` discharge (ft³/s), `00065` gage height (ft), `00010` water temperature. Filter with `monitoring_location_id=USGS-{site}`, `parameter_code=…`, `datetime=a/b` |
| NRCan Groundwater Information Network (GIN), Canada | <https://gin.gw-info.net/> (OGC WMS/WFS and SensorThings/WaterML services, *verify current endpoints*) | Well locations, water levels, lithology, aquifers |
| Provincial observation-well networks (Canada) | e.g. BC Provincial Groundwater Observation Well Network (BC Data Catalogue API), Ontario PGMN (Ontario GeoHub/ArcGIS REST), Alberta GOWN | Water level time series |
| ISRIC SoilGrids v2.0 ✔ | `GET https://rest.isric.org/soilgrids/v2.0/properties/query?lon=…&lat=…&property=wv0033&property=wv1500&property=sand&depth=0-5cm&depth=30-60cm&value=mean` | `wv0010`, `wv0033` (≈ field capacity), `wv1500` (≈ wilting point) → available water capacity = `wv0033 − wv1500`; `sand`, `silt`, `clay`, `bdod`, `soc`, `cfvo` (affect infiltration capacity) |

---

## 11. Copernicus ERA5 / ERA5-Land (all goals, longest consistent record)

| Item | Value |
|---|---|
| API root | `https://cds.climate.copernicus.eu/api` ✔ (catalogue: `/api/catalogue/v1/collections/{dataset}`) |
| Client | `pip install cdsapi`; `~/.cdsapirc` with `url` and `key` (personal access token) |
| Datasets | `reanalysis-era5-single-levels`, `reanalysis-era5-pressure-levels`, `reanalysis-era5-land`, `reanalysis-era5-land-monthly-means`, `reanalysis-era5-single-levels-monthly-means`, plus point time-series variants (`…-timeseries`) *(verify)* |
| ERA5-Land variables (G1, G2, G4) | `volumetric_soil_water_layer_1`…`_4` (0–7, 7–28, 28–100, 100–289 cm), `surface_runoff`, `sub_surface_runoff`, `runoff`, `total_evaporation`, `potential_evaporation`, `total_precipitation`, `snowfall`, `snow_depth`, `snow_depth_water_equivalent`, `snow_cover`, `snowmelt`, `lake_ice_depth`, `lake_ice_temperature`, `lake_total_depth`, `lake_mix_layer_temperature`, `soil_temperature_level_1…4` |
| ERA5 variables (G1, G3) | `sea_ice_cover`, `total_column_cloud_liquid_water`, `total_column_cloud_ice_water`, `total_column_rain_water`, `total_column_snow_water`, `total_column_water_vapour`, `total_cloud_cover`, `low_cloud_cover`, `medium_cloud_cover`, `high_cloud_cover`, `vertical_integral_of_divergence_of_moisture_flux` |
| Resolution / record | ERA5 0.25°, hourly, 1940–; ERA5-Land 0.1°, hourly, 1950– |
| Licence | Must accept the dataset licence once per account in the CDS web UI or requests fail |

```python
import cdsapi
cdsapi.Client().retrieve("reanalysis-era5-land-monthly-means", {
    "product_type": ["monthly_averaged_reanalysis"],
    "variable": ["volumetric_soil_water_layer_1", "sub_surface_runoff", "lake_ice_depth"],
    "year": [str(y) for y in range(1981, 2026)], "month": [f"{m:02d}" for m in range(1, 13)],
    "time": ["00:00"], "area": [84, -141, 41, -52],       # N, W, S, E (Canada)
    "data_format": "netcdf"}, "era5land_canada.nc")
```

---

## 12. Canada-centricity

- **Canada-centric:** GEO.ca, CHN, MSC GeoMet (hydrometric, climate, AHCCD, RDPA, SPEI), CSA RCM/EODMS, Canadian Ice Service, CMC snow depth (`NSIDC-0447`), NRCan GIN.
- **Global with Canadian coverage:** GES DISC (GLDAS, MERRA-2, IMERG, AIRS), Giovanni, AppEEARS, SWOT, NCEI, NSIDC, GRACE, SMAP, MODIS, ERA5.
- **US/CONUS only (avoid for Canada-wide work):** NLDAS (reaches ~53°N), `GRACEDADM_CLSM0125US_7D`, SMERGE, USGS Water Data, GRIDMET water balance.

Recommended Canada stack per goal:

| Goal | Primary | Validation / complement |
|---|---|---|
| G1 Ice | CIS charts + NSIDC-0051/AU_SI12 (sea ice); GeoMet `B` flags + GHCN `THIC` + ERA5-Land lake ice (freshwater ice); MOD10A1/VNP10A1F + CMC snow depth (snow) | SWOT `ice_*_f`, RCM SAR |
| G2 Water | GeoMet hydrometric (flow/level), RDPA + IMERG (precip), SWOT Hydrocron (rivers/lakes) | GLDAS/ERA5-Land runoff, OPERA DSWx |
| G3 Clouds | MODIS MOD08/MYD08 + MERRA-2 `TQL`/`TQI` | AIRS, ERA5, GOES ABI (southern Canada), EarthCARE |
| G4 Groundwater | GRACE mascon + GLDAS CLSM-DA `GWS_tavg` + SMAP L4 | Provincial wells / GIN, MERRA-2 `QINFIL` |
| G5 Trends | AHCCD (GeoMet, homogenised) + HYDAT means | ERA5/ERA5-Land, MERRA-2 |

---

## 13. Trend analysis: method and statistical-significance checklist (G5)

This complements the significance guide in this folder (*A Comprehensive Guide to Statistical Significance*, whose examples are A/B tests). Geophysical time series break that guide's independence assumption, so add the following steps.

1. **Fix the analysis unit.** Pick one product and version per series, a defined region (CHN catchment or bbox) and a temporal aggregation (monthly or annual). Area-average with cos(latitude) weights on regular lat/lon grids.
2. **Remove the seasonal cycle.** Compute anomalies against a fixed climatology (for example 1991–2020; WMO normal) for each calendar month. Trends on raw monthly data are dominated by seasonality.
3. **Choose a robust trend estimator.** Use the Sen (Theil–Sen) slope with the Mann–Kendall test, which is non-parametric and handles skewed variables such as precipitation and runoff. OLS is acceptable only if residuals are near-normal.
4. **Correct for autocorrelation.** Monthly hydrological anomalies are serially correlated (soil moisture, groundwater and GRACE TWS strongly so). Use the Hamed–Rao modified Mann–Kendall or trend-free pre-whitening (Yue–Pilon), or use an effective sample size `n_eff = n·(1−r₁)/(1+r₁)`. Ignoring this inflates significance.
5. **Correct for multiple testing.** Testing every grid cell or station yields false positives at the α rate. Control the false discovery rate (Benjamini–Hochberg, or Wilks 2016 "field significance" with α_FDR = 2α_global).
6. **Report effect size and uncertainty**, not just p: slope per decade with a 95% CI, total change over the record, and the percentage of the climatological mean.
7. **Minimum record length.** Aim for ≥ 30 years for climate trends. Shorter records (SMAP 2015–, ICESat-2 2018–, SWOT 2023–) support variability or anomaly studies, not robust trends. State this explicitly in the application UI.
8. **Check for record discontinuities before trusting a trend:**
   - GRACE → GRACE-FO gap (2017-07 to 2018-05). Do not interpolate across it; fit with a gap-aware model or report the two missions separately with an offset term.
   - GLDAS-2.0 → 2.1 (forcing change in 2000). MERRA-2 observing-system changes (for example the 2007 GPS-RO and 2005 AIRS introductions).
   - AMSR-E → AMSR2 gap (Oct 2011–Jul 2012). SSM/I → SSMIS sensor transitions in the sea-ice CDR are inter-calibrated, but check them anyway.
   - MODIS Terra/Aqua orbital drift since about 2020–2022 (earlier equator crossing time affects cloud and LST diurnal sampling). Verify current mission status before extending series.
   - CloudSat/CALIPSO ended in 2023. EarthCARE is a different instrument and cannot be spliced without an overlap calibration.
   - Station relocations: prefer AHCCD (homogenised) over raw `climate-daily` for station trends.
9. **Cross-validate with independent sources.** A trend is credible if it appears in at least two independent products: for example GRACE TWS and GLDAS CLSM-DA `TWS_tavg`, MODIS and MERRA-2 cloud water, or IMERG, RDPA and GHCN `PRCP`. Use the NLDAS Noah/Mosaic/VIC spread as model uncertainty.
10. **Coastal and inland water quality** (chl-a, the Acker et al. use case): flood events produce outliers that drive trends. Test sensitivity by refitting without the top 1–2% of anomalies, and note the CDOM/sediment bias.
11. **Provenance in the app.** For every displayed trend, store the product, version, variables, region, climatology period, test used, autocorrelation handling, p-value, FDR-adjusted q-value, slope and CI.

Python tooling: `pymannkendall` (`hamed_rao_modification_test`, `yue_wang_modification_test`, `sens_slope`), `statsmodels.stats.multitest.multipletests(method="fdr_bh")`, `xarray` `groupby("time.month")` for climatologies, `xskillscore`/`scipy` for correlations.

---

## 14. Recommended variable-inventory workflow

1. **Find a product:** CMR, AppEEARS `/product`, NCEI Search, GEO.ca, EODMS RAPI/STAC, PO.DAAC, GeoMet `/collections`, CDS catalogue.
2. **Read metadata:** CMR UMM-Var (`variables.json`), product XML, STAC JSON, OGC `/queryables`, NetCDF header, shapefile `.dbf`, AppEEARS `/product/{id}`, NCEI `support/v3/datasets/{id}.json`.
3. **Record fields:** name, description, units, dimensions, data type, valid range, fill value, scale/offset, quality flags, version.
4. **Query data:** pass only valid product-specific variables and spatial/temporal constraints.
5. **Preserve provenance:** collection/product ID, version, DOI, request URL, access date, licence and processing settings.
6. **Re-verify periodically:** add a scheduled check in the application that re-runs step 2 for each configured product and alerts on renamed or removed variables. This revision found ten such drifts (see *Corrections*).

Variable names, units, available dates, processing versions and quality flags differ across products and change over time. Reproducible results depend on this procedure.