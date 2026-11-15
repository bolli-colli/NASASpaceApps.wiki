# API Endpoints and Catalogue Scripts

All data APIs found so far: what each one offers, how to call it, and whether a token is
needed (and where to get it). Every endpoint below was called on **2026-11-15**; ✔ = answered,
✘ = dead or changed.

For each API there is a small script in `scripts/catalogs/` (standard library only) that
prints what the API offers, one entry per line: `id<TAB>description`. Extra words filter the
lines (case-insensitive, any word matches). `| cut -f1` gives the bare id list.

```bash
python scripts/catalogs/giovanni_variables.py OMAERUVd        # one list
python scripts/catalogs/run_all.py                            # all lists, printed
python scripts/catalogs/run_all.py data/raw/catalogs          # all lists, one .txt each
```

`run_all.py` runs all 30 lists in about 2 minutes (the slow ones are CMR-STAC and the
SoilGrids map service, about 30 s each). CMR sometimes drops a request; just run again.

---

## 1. Credentials: what needs a token and where to get it

| Credential | Needed for | How to get it | How to send it | Valid |
|---|---|---|---|---|
| **Earthdata Login (EDL) token** | Downloading NASA data: Giovanni `timeseries`, Harmony jobs, OPeNDAP, GES DISC / LAADS / OB.DAAC files. *Not* needed for any listing script except `opendap_variables.py` | Register at <https://urs.earthdata.nasa.gov/users/new> → log in → **Generate Token** → **Show Token**. Or `curl -u USER -X POST https://urs.earthdata.nasa.gov/api/users/token` | Header `Authorization: Bearer <token>`. In this repo: `EARTHDATA_TOKEN=` in `.env` (see `.env.example`) | 60 days, max. 2 at once |
| **AppEEARS token** | Submitting AppEEARS tasks (product/layer lists are open) | `curl -u EDL_USER -X POST https://appeears.earthdatacloud.nasa.gov/api/login` (EDL username + password) | `Authorization: Bearer <token>` | ~48 h |
| **Copernicus CDS token** | Downloading ERA5 etc. (catalogue is open) | Register at <https://cds.climate.copernicus.eu/> → profile page → *Personal Access Token*; accept each dataset's licence on its page | `~/.cdsapirc`: `url: https://cds.climate.copernicus.eu/api` + `key: <token>` (used by `pip install cdsapi`) | long |
| **NOAA NCEI CDO token** | Only the old CDO v2 API (`cdo-web/api/v2`). **Not needed** for the NCEI Access Data Service or the bulk folders, which serve the same datasets | E-mail form at <https://www.ncei.noaa.gov/cdo-web/token> | Header `token: <token>` | long; 5 req/s, 10 000/day |
| **EODMS account** | Searching and ordering EODMS imagery (collection list is open) | Register at <https://www.eodms-sgdot.nrcan-rncan.gc.ca/>. **There is no token**: the API uses the username and password | HTTP basic auth (`curl -u USER:PASS`); `pip install py-eodms-rapi` | account |
| **Hydrocron API key** | Optional, only for heavy use | Open an issue at <https://github.com/podaac/hydrocron/issues> | Header `x-hydrocron-key: <key>` | – |

Everything else in this page is open (no account).

---

## 2. NASA APIs

### 2.1 Giovanni (GES DISC)
Area means and time series computed on NASA's side.

| What | Endpoint | Auth |
|---|---|---|
| Variable list ✔ | `GET https://api.giovanni.earthdata.nasa.gov/configured-variables/` → `{"configured_variables": [...]}` | none |
| Point time series ✔ | `GET https://api.giovanni.earthdata.nasa.gov/timeseries?data=<VarId>&location=[lat,lon]&time=<t0>/<t1>` → CSV | EDL bearer |
| Monthly quota ✔ | `GET https://api.giovanni.earthdata.nasa.gov/quota` | EDL bearer |
| S3 credentials | `GET https://api.giovanni.earthdata.nasa.gov/s3credentials` (seen in notebooks) | EDL bearer |
| Area-average job | through Harmony (§2.4), service `giovanni-averaging-service` | EDL bearer |

```bash
python scripts/catalogs/giovanni_variables.py OMAERUVd MERRA   # 867 variable ids; no MODIS
```

### 2.2 CMR – the catalogue of all NASA data centres
GES DISC has **no catalogue API of its own**; its products are searched in CMR with
`provider=GES_DISC`. Same for LAADS, OB.DAAC (`OB_CLOUD`), NSIDC, PO.DAAC, ...

| What | Endpoint | Auth |
|---|---|---|
| Data centres ✔ | `GET https://cmr.earthdata.nasa.gov/search/providers` | none |
| Collections ✔ | `GET https://cmr.earthdata.nasa.gov/search/collections.json?provider=GES_DISC&page_size=2000&page_num=1` (also `short_name=`, `keyword=`, `.umm_json`) | none |
| Variables ✔ | collection → `meta.associations.variables` → `GET .../search/variables.json?concept_id[]=V...` | none |
| Files (granules) ✔ | `GET .../search/granules.json?short_name=X&temporal=a,b&bounding_box=W,S,E,N&readable_granule_name=*.MO.*&options[readable_granule_name][pattern]=true` | none |
| STAC ✔ | `GET https://cmr.earthdata.nasa.gov/stac/{provider}/collections?limit=100` (100 per page, follow `next`) | none |
| Virtual directory | `https://cmr.earthdata.nasa.gov/virtual-directory/collections/{conceptId}/temporal` (HTML only) | none |

```bash
python scripts/catalogs/cmr_providers.py nsidc
python scripts/catalogs/cmr_collections.py GES_DISC M2TMNX           # SHORT_NAME.VERSION <tab> title
python scripts/catalogs/cmr_collections.py OB_CLOUD MODISA_L3m
python scripts/catalogs/cmr_stac_collections.py LAADS MOD08
python scripts/catalogs/cmr_variables.py M2TMNXAER 5.12.4 dust       # name <tab> long name
python scripts/catalogs/cmr_granules.py MODISA_L3m_CHL "*.MO.*.9km*" 2020-10-01 2020-10-31
```

`cmr_granules.py` is the `granule_name` filter of earthaccess: OB.DAAC keeps DAY/8D/MO,
4km/9km and one file per variable under one short name.

### 2.3 OPeNDAP (Earthdata Cloud)
Read the structure of a file, or a slice of it, without downloading the whole file.

| What | Endpoint | Auth |
|---|---|---|
| File structure ✔ | `GET https://opendap.earthdata.nasa.gov/collections/{collectionConceptId}/granules/{GranuleUR}.dmr.xml` | EDL bearer |
| Data slice | `.../granules/{GranuleUR}.dap.nc4?dap4.ce=/var1;/lat;/lon;/time` | EDL bearer |

```bash
python scripts/catalogs/opendap_variables.py OMAERUVd aerosol   # reads EARTHDATA_TOKEN from env or .env
```

### 2.4 Harmony – subsetting and processing service
| What | Endpoint | Auth |
|---|---|---|
| Capabilities (variables, services) ✔ | `GET https://harmony.earthdata.nasa.gov/capabilities?shortName=M2TMNXAER` (or `collectionId=`) | none |
| Subset job | `GET https://harmony.earthdata.nasa.gov/{collectionConceptId}/ogc-api-coverages/1.0.0/collections/{var or parameter_vars}/coverage/rangeset?subset=lat(S:N)&subset=lon(W:E)&subset=time("t0":"t1")` → `/jobs/{jobId}` | EDL bearer |
| Area average (Giovanni in the cloud) | same, plus `&average=area&format=text/csv` (used by the app for OMI) | EDL bearer |

```bash
python scripts/catalogs/harmony_variables.py M2TMNXAER dust          # name <tab> long name [units]
python scripts/catalogs/harmony_variables.py MOD08_M3 --services     # which services exist
```

A service `giovanni-averaging-service` means the area mean can be computed on NASA's side.
`MOD08_M3` (MODIS clouds) has only `ldds/subset-band-name` and `ldds/geoloco`, no averaging.
Python client: `pip install harmony-py` (`harmony.CapabilitiesRequest`, `harmony.Request`).

### 2.5 AppEEARS (LP DAAC) – point and area samples of land products
| What | Endpoint | Auth |
|---|---|---|
| Products ✔ | `GET https://appeears.earthdatacloud.nasa.gov/api/product` | none |
| Layers of a product ✔ | `GET https://appeears.earthdatacloud.nasa.gov/api/product/{Product.Version}` | none |
| Tasks | `POST /api/task` → `GET /api/task/{id}` → `GET /api/bundle/{id}` → `GET /api/bundle/{id}/{file_id}` | AppEEARS token |

```bash
python scripts/catalogs/appeears_products.py snow albedo
python scripts/catalogs/appeears_layers.py MCD43A3.061 shortwave    # snow albedo candidate
```

### 2.6 LAADS DAAC – MODIS/VIIRS atmosphere (clouds, aerosols)
| What | Endpoint | Auth |
|---|---|---|
| Products ✔ | `GET https://ladsweb.modaps.eosdis.nasa.gov/api/v2/measurements/products` | none |
| Files ✔ | `GET https://ladsweb.modaps.eosdis.nasa.gov/api/v2/content/details/allData/61/{PRODUCT}` (folders per year → day → files, `downloadsLink`) | listing open; EDL bearer for download |

```bash
python scripts/catalogs/laads_products.py MOD08 MYD06
```

### 2.7 OB.DAAC – ocean colour (MODIS, VIIRS, OLCI, PACE)
Recommended route: CMR / earthaccess with provider `OB_CLOUD` (§2.2). OB.DAAC's own search:

| What | Endpoint | Auth |
|---|---|---|
| Data type ids (dtid) ✔ | `GET https://oceandata.sci.gsfc.nasa.gov/api/file_search/datatype_lookup/` (HTML table) | none |
| File search ✔ | `GET https://oceandata.sci.gsfc.nasa.gov/api/file_search?sensor_id=7&dtid=1043&sdate=2024-01-01&edate=2024-01-31&search=*.L3m.MO.CHL*&results_as_file=1` | none |
| Download | `https://oceandata.sci.gsfc.nasa.gov/getfile/{filename}` | EDL |
| Help | <https://oceandata.sci.gsfc.nasa.gov/api/file_search/help/> | – |

`sensor_id` (required): 6 SeaWiFS, 7 Aqua-MODIS, 8 Terra-MODIS, 14 SNPP-VIIRS, 29/36
S3A/S3B-OLCI, 33 NOAA20-VIIRS, 42 PACE-OCI. The `search` pattern needs a dot:
`*.L3m.MO.CHL*` works, `*CHL*` is rejected ("Filename pattern invalid").

```bash
python scripts/catalogs/obdaac_datatypes.py MODISA_L3m           # dtid <tab> name <tab> description
python scripts/catalogs/obdaac_files.py 7 1043 2024-01-01 2024-01-31 "*.L3m.MO.CHL*"
```

Harmony can subset PACE OCI **L2** but not L3M (capabilities all `false`); L3M is cut with
xarray after `earthaccess.open`. Docs: <https://nasa.github.io/oceandata-notebooks/>.

### 2.8 PO.DAAC Hydrocron – SWOT river and lake time series
| What | Endpoint | Auth |
|---|---|---|
| Time series ✔ | `GET https://soto.podaac.earthdatacloud.nasa.gov/hydrocron/v1/timeseries?feature=Reach&feature_id=78340600051&start_time=2024-01-01T00:00:00Z&end_time=2024-03-01T00:00:00Z&fields=reach_id,time_str,wse&output=csv` | none (optional `x-hydrocron-key`) |
| Field list ✔ | no API; documented at <https://podaac.github.io/hydrocron/user-guide/fields> (JSON: `/hydrocron/user-guide.fields.json`) | – |

`feature` = `Reach` (id `CBBBBBRRRRT`), `Node` (`CBBBBBRRRRNNNT`) or `PriorLake` (`CBBNNNNNNT`).
`collection_name=SWOT_L2_HR_RiverSP_2.0` gives the SoS discharge fields. Missing values
are `-999999999999.0` with `time_str=no_data`. Wrong field names give only
`400: fields parameter should contain valid SWOT fields`, so use the list:

```bash
python scripts/catalogs/hydrocron_fields.py lake       # feature <tab> field (reach, node, lake, sos)
```

Reach and lake ids come from SWORD / the Prior Lake Database (no lookup API found).

### 2.9 Other NASA services
| API | List endpoint ✔ | Data | Auth | Script |
|---|---|---|---|---|
| **NASA POWER** (weather/solar from MERRA-2, CERES) | `GET https://power.larc.nasa.gov/api/system/manager/parameters?community=RE&temporal=monthly` (`community` required: AG, RE, SB) | `https://power.larc.nasa.gov/api/temporal/monthly/point?parameters=AOD_55&community=RE&longitude=16.4&latitude=48.2&start=2010&end=2011&format=CSV` ✔ | none | `power_parameters.py aerosol` |
| **GIBS** (ready-made map tiles) | `GET https://gibs.earthdata.nasa.gov/wmts/epsg4326/best/1.0.0/WMTSCapabilities.xml` (5 MB) | WMTS tiles | none | `gibs_layers.py aerosol_index` |
| **EONET** (natural events) | `GET https://eonet.gsfc.nasa.gov/api/v3/categories` | `.../api/v3/events?status=open&category=dustHaze` | none | `eonet_categories.py [--events]` |
| **AERONET** (ground aerosol stations; from the notebooks) | `GET https://aeronet.gsfc.nasa.gov/aeronet_locations_v3.txt` | `https://aeronet.gsfc.nasa.gov/cgi-bin/print_web_data_v3?site=Kanpur&year=2020&month=1&day=1&year2=2020&month2=1&day2=31&AOD15=1&AVG=20&if_no_html=1` ✔ (`AVG=20` daily means, `AVG=10` all points, `if_no_html=1` plain CSV; help: `print_web_data_help_v3_new.html`) | none | `aeronet_sites.py kanpur davos` |

---

## 3. Other (non-NASA) APIs from the dataset page

| API | Coverage | List endpoint ✔ | Data endpoint | Auth | Script |
|---|---|---|---|---|---|
| **Copernicus CDS** | global (ERA5, ERA5-Land) | `GET https://cds.climate.copernicus.eu/api/catalogue/v1/collections?limit=1000` | `cdsapi.Client().retrieve("reanalysis-era5-land-monthly-means", {...})` | CDS token for data | `cds_datasets.py era5` |
| **MSC GeoMet** | Canada | `GET https://api.weather.gc.ca/collections?f=json&lang=en` | `/collections/{id}/items?f=json&bbox=..&datetime=a/b` | none | `geomet_collections.py hydrometric` |
| **USGS Water Data** | USA | `GET https://api.waterdata.usgs.gov/ogcapi/v0/collections?f=json` | `/collections/daily/items?monitoring_location_id=USGS-01646500&parameter_code=00060&datetime=2024-01-01/2024-01-05&f=json` ✔ (00060 = discharge) | none (optional api.data.gov key) | `usgs_collections.py daily` |
| **NOAA NCEI Access** | global stations | `GET https://www.ncei.noaa.gov/access/services/search/v1/datasets?limit=1000` | see §3.1 | none | `ncei_datasets.py summary` |
| **ISRIC SoilGrids** | global soil | see §3.2 | | none | `soilgrids_coverages.py soc` |
| **ISRIC WoSIS** | global soil profiles | see §3.2 | | none | `wosis_fields.py layer` |
| **EODMS** | mainly Canada | see §3.3 | | account | `eodms_collections.py` |

### 3.1 NOAA NCEI – three ways to the same data
1. **Access Data Service (no token, recommended)** – docs:
   <https://www.ncei.noaa.gov/access/search/documentation/data-service/>
   - Data types of a dataset ✔: `GET https://www.ncei.noaa.gov/access/services/support/v3/datasets/{dataset}.json`
   - Data ✔: `GET https://www.ncei.noaa.gov/access/services/data/v1?dataset=global-summary-of-the-month&dataTypes=PRCP,TAVG&stations=AU000005901&startDate=2020-01-01&endDate=2020-12-31&format=csv`
     (`format=csv|json|pdf|netcdf`, optional `boundingBox=N,W,S,E`, `includeAttributes=true`)
2. **Bulk folders ("FTP" links on the CDO page, actually HTTPS)** ✔, e.g.
   `https://www.ncei.noaa.gov/data/global-summary-of-the-month/access/` (one CSV per station),
   `https://www.ncei.noaa.gov/pub/data/ghcn/daily/`, `https://www.ncei.noaa.gov/data/global-summary-of-the-day/access/`,
   `https://www.ncei.noaa.gov/data/global-hourly/`, `https://www.ncei.noaa.gov/data/nclimdiv-monthly/access/`.
3. **CDO v2 API** (token, see §1): `https://www.ncei.noaa.gov/cdo-web/api/v2/{datasets|datacategories|datatypes|locationcategories|locations|stations|data}`.
   Only needed for CDO-only datasets such as `NORMAL_*`, `PRECIP_15`, `PRECIP_HLY`; their
   documentation PDFs (GHCND, GSOM, LCD, NORMAL_*, PRECIP_*) are in our downloads.

```bash
python scripts/catalogs/ncei_datatypes.py global-summary-of-the-month snow precipitation
python scripts/catalogs/ncei_files.py data/global-summary-of-the-month/access/ AU0000
```

### 3.2 ISRIC SoilGrids and WoSIS
| What | Endpoint | Note |
|---|---|---|
| Map layers (WCS) ✔ | `GET https://maps.isric.org/mapserv?map=/map/{property}.map&SERVICE=WCS&VERSION=2.0.1&REQUEST=GetCapabilities` | fast; properties: bdod cec cfvo clay nitrogen ocd ocs phh2o sand silt soc wv0010 wv0033 wv1500 |
| Map data (WCS) ✔ | `...&REQUEST=GetCoverage&COVERAGEID=soc_0-5cm_mean&SUBSET=X(1000000,1010000)&SUBSET=Y(5300000,5310000)&FORMAT=image/tiff` | area cut-outs as GeoTIFF; X/Y in metres of the Homolosine projection, not degrees |
| Point query (REST) ✔ | `GET https://rest.isric.org/soilgrids/v2.0/properties/query?lon=16.4&lat=48.2&property=soc&depth=0-5cm&value=mean` | works but slow (~80 s), beta |
| Layer list (REST) ✘ | `GET https://rest.isric.org/soilgrids/v2.0/properties/layers` | timed out every time |
| WoSIS profiles (GraphQL) ✔ | `POST https://graphql.isric.org/wosis/graphql` with `{"query": "{ wosisLatestProfiles(first: 5) { profileId } }"}` | measured profiles behind SoilGrids; dashboard: <https://dashboards.isric.org/superset/dashboard/wosis_latest/> |

Python: `pip install soilgrids` (<https://github.com/gantian127/soilgrids>, uses the WCS);
R/REST notes: <https://gsif.r-forge.r-project.org/REST.SoilGrids.html>.

```bash
python scripts/catalogs/soilgrids_coverages.py soc clay     # e.g. soc_0-5cm_mean, soc_0-5cm_Q0.05, ...
python scripts/catalogs/wosis_fields.py layer
```

### 3.3 EODMS (Natural Resources Canada)
**Mostly Canadian data**: Canadian air photos (NAPL), RADARSAT-1, RADARSAT-2 and the
RADARSAT Constellation Mission (RCM), which images mainly Canada and its waters
(RADARSAT-1/2 also have some global and tropical-forest scenes). It is radar imagery,
not ready-made variables, so it is of little use for the Earth Trail Detective.

| What | Endpoint | Auth |
|---|---|---|
| Collections ✔ | `GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/collections` (XML) | none |
| Search | `GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&maxResults=10&...` (without login: HTTP 500; not tested with an account yet) | basic auth (username/password) |
| Order | `POST https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order` | basic auth |
| STAC (RCM ARD) ✘ | `https://www.eodms-sgdot.nrcan-rncan.gc.ca/stac/collections` | returned 503 |

There is no token page because the API takes the account's username and password
directly (`curl -u USER:PASS ...` or `pip install py-eodms-rapi`). Store them as
`EODMS_USER` / `EODMS_PASS` in `.env`, never in the repository.

```bash
python scripts/catalogs/eodms_collections.py radarsat
```

---

## 4. Dead or changed endpoints (do not use)

| Endpoint | Status 2026-11-15 | Use instead |
|---|---|---|
| GES DISC Hydrology Data Rods `timeseries.cgi` | discontinued (redirects to notice) | Giovanni `timeseries` |
| GES DISC HTTPS folder listings `https://data.gesdisc.earthdata.nasa.gov/data/<PROJECT>/` | returns a "404 – Not Found" page | CMR granules + OPeNDAP / earthaccess |
| GES DISC subsetter `https://disc.gsfc.nasa.gov/service/subset/jsonwsp` | returns the website, not the API | Harmony |
| `https://gis.earthdata.nasa.gov/image/rest/services/GESDISC/...` (ArcGIS ImageServer, in notebooks) | 404 | GIBS / Harmony |
| SoilGrids REST `/properties/layers` | times out | SoilGrids WCS |
| EODMS STAC | 503 | EODMS RAPI |

---

## 5. Python libraries used in the reference notebooks

`earthaccess` (EDL login, CMR search, open/download; used by the app), `harmony`
(harmony-py), `pydap` (OPeNDAP), `cmr` (python-cmr), `boto3` / `s3fs` (direct S3 inside
AWS us-west-2 only), `xarray` + `netCDF4` / `h5netcdf`, `arcgis`, `terra_ui_components`
(only an Earthdata login widget). Outside the cloud, `earthaccess.download` is faster than
`earthaccess.open`.
