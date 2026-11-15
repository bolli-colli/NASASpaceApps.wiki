# Catalogues Index

Everything in `research/all_vars` that is **not** a variable: data centres, collections,
products, map layers, stations and datasets – i.e. *where* data is. The variables
themselves (*what* is measured) are in the [Variables Guide](Variables-Guide) and the
[Variables Index](Variables-Index); the APIs and tokens in [API Endpoints](API-Endpoints).

8630 entries, listed on 2026-11-15. Regenerate with `python scripts/catalogs/run_all.py`.

| List | Entries | Page | Script (`scripts/catalogs/`) |
|---|---|---|---|
| CMR providers | 58 | [NASA Collections](Catalogues-NASA-Collections) | `cmr_providers.py` |
| GES DISC collections (CMR and CMR-STAC) | 2052 | [NASA Collections](Catalogues-NASA-Collections) | `cmr_collections.py GES_DISC, cmr_stac_collections.py GES_DISC` |
| LAADS collections | 196 | [NASA Collections](Catalogues-NASA-Collections) | `cmr_collections.py LAADS` |
| OB.DAAC collections | 478 | [NASA Collections](Catalogues-NASA-Collections) | `cmr_collections.py OB_CLOUD` |
| AppEEARS products | 193 | [NASA Products](Catalogues-NASA-Products) | `appeears_products.py` |
| LAADS archive products | 1003 | [NASA Products](Catalogues-NASA-Products) | `laads_products.py` |
| OB.DAAC data types | 1234 | [NASA Products](Catalogues-NASA-Products) | `obdaac_datatypes.py` |
| EONET categories | 13 | [NASA Products](Catalogues-NASA-Products) | `eonet_categories.py` |
| GIBS map layers | 1330 | [Maps and Stations](Catalogues-Maps-and-Stations) | `gibs_layers.py` |
| AERONET stations | 1676 | [Maps and Stations](Catalogues-Maps-and-Stations) | `aeronet_sites.py` |
| Copernicus CDS datasets | 144 | [Other Providers](Catalogues-Other-Providers) | `cds_datasets.py` |
| MSC GeoMet collections | 104 | [Other Providers](Catalogues-Other-Providers) | `geomet_collections.py` |
| USGS Water Data collections | 39 | [Other Providers](Catalogues-Other-Providers) | `usgs_collections.py` |
| NOAA NCEI datasets | 100 | [Other Providers](Catalogues-Other-Providers) | `ncei_datasets.py` |
| EODMS collections | 10 | [Other Providers](Catalogues-Other-Providers) | `eodms_collections.py` |

## How to go from a catalogue entry to data

1. Find the product: GES DISC/LAADS/OB.DAAC collection, AppEEARS or LAADS product.
2. List its variables: `harmony_variables.py SHORT_NAME`, `cmr_variables.py SHORT_NAME`,
   `opendap_variables.py SHORT_NAME`, or `appeears_layers.py PRODUCT.VERSION`.
3. Check whether NASA can compute area means for you: `harmony_variables.py SHORT_NAME --services`
   (service `giovanni-averaging-service`) or whether it is in `giovanni_variables.py`.
4. Fetch: Giovanni/Harmony (area means), Harmony subset or OPeNDAP (grids), AppEEARS (areas),
   or file download (`cmr_granules.py`, `obdaac_files.py`, LAADS) – see [API Endpoints](API-Endpoints).
