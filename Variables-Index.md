# Variables Index

Every variable id from `research/all_vars` – plus the complete SoilGrids set – (3314 ids)
with its official long name, unit and the page that explains it. How the data is captured, which statistics were applied and
how to read it: [Variables Guide](Variables-Guide). Use the browser search (Ctrl/Cmd + F) to
find an id. Units are those of the source; the app converts some (Guide §2.2).

Generated from the catalogue scripts on 2026-11-15.

| Section | Ids |
|---|---|
| Giovanni | 867 |
| MERRA-2 monthly aerosols | 103 |
| OMI aerosol file | 15 |
| MODIS albedo | 30 |
| SWOT Hydrocron fields | 277 |
| NASA POWER | 1388 |
| NOAA GSOM data types | 133 |
| SoilGrids coverages | 395 |
| WoSIS fields | 106 |

## Giovanni (`giovanni_variables`, 867)

Id = `PRODUCT_VERSION_VARIABLE`; long names and units from NASA's variable records (Harmony capabilities of the product or its daily/monthly sibling).

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `AIRS3STD_006_CloudFrc_A` | Cloud Fraction (Daytime/Ascending, AIRS-only) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_CloudFrc_D` | Cloud Fraction (Nighttime/Descending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_CloudTopPres_A` | Cloud Top Pressure (Daytime/Ascending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_CloudTopPres_D` | Cloud Top Pressure (Nightime/Descending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_CloudTopTemp_A` | Cloud Top Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_CloudTopTemp_D` | Cloud Top Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_ClrOLR_A` | Outgoing Longwave Radiation Clear Sky (Daytime/Ascending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_ClrOLR_D` | Outgoing Longwave Radiation Clear Sky (Nighttime/Descending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_H2O_MMR_Surf_A` | Water Vapor Mass Mixing Ratio at Surface (Daytime/Ascending, AIRS-only) | gm/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_H2O_MMR_Surf_D` | Water Vapor Mass Mixing Ratio at Surface (Nighttime/Descending, AIRS-only) | gm/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_OLR_A` | Outgoing Longwave Radiation (Daytime/Ascending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_OLR_D` | Outgoing Longwave Radiation (Nighttime/Descending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_RelHumSurf_A` | Relative Humidity at Surface (Daytime/Ascending, AIRS-only) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_RelHumSurf_D` | Relative Humidity at Surface (Nighttime/Descending, AIRS-only) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_SurfAirTemp_A` | Air Temperature at Surface (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_SurfAirTemp_D` | Air Temperature at Surface (Nightime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_SurfSkinTemp_A` | Surface Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_SurfSkinTemp_D` | Surface Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_TotH2OVap_A` | Total Column Water Vapor (Daytime/Ascending, AIRS-only) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_TotH2OVap_D` | Total Column Water Vapor (Nighttime/Descending, AIRS-only) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_TotO3_A` | Ozone Total Column (Daytime/Ascending, AIRS-only) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRS3STD_006_TotO3_D` | Ozone Total Column (Nighttime/Descending, AIRS-only) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRS3STD_006_TropHeight_A` | Tropopause Height (Daytime/Ascending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_TropHeight_D` | Tropopause Height (Nighttime/Descending, AIRS-only) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_TropPres_A` | Tropopause Pressure (Daytime/Ascending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_TropPres_D` | Tropopause Pressure (Nighttime/Descending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_TropTemp_A` | Tropopause Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_006_TropTemp_D` | Tropopause Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_CloudFrc_A` | Cloud Fraction (Daytime/Ascending, AIRS-only) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_CloudFrc_D` | Cloud Fraction (Nighttime/Descending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_CloudTopPres_A` | Cloud Top Pressure (Daytime/Ascending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_CloudTopPres_D` | Cloud Top Pressure (Nightime/Descending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_CloudTopTemp_A` | Cloud Top Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_CloudTopTemp_D` | Cloud Top Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_ClrOLR_A` | Outgoing Longwave Radiation Clear Sky (Daytime/Ascending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_ClrOLR_D` | Outgoing Longwave Radiation Clear Sky (Nighttime/Descending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_H2O_MMR_Surf_A` | Water Vapor Mass Mixing Ratio at Surface (Daytime/Ascending, AIRS-only) | gm/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_H2O_MMR_Surf_D` | Water Vapor Mass Mixing Ratio at Surface (Nighttime/Descending, AIRS-only) | gm/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_OLR_A` | Outgoing Longwave Radiation (Daytime/Ascending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_OLR_D` | Outgoing Longwave Radiation (Nighttime/Descending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_RelHumSurf_A` | Relative Humidity at Surface (Daytime/Ascending, AIRS-only) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_RelHumSurf_D` | Relative Humidity at Surface (Nighttime/Descending, AIRS-only) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_SurfAirTemp_A` | Air Temperature at Surface (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_SurfAirTemp_D` | Air Temperature at Surface (Nightime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_SurfSkinTemp_A` | Surface Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_SurfSkinTemp_D` | Surface Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_TotH2OVap_A` | Total Column Water Vapor (Daytime/Ascending, AIRS-only) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_TotH2OVap_D` | Total Column Water Vapor (Nighttime/Descending, AIRS-only) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_TotO3_A` | Ozone Total Column (Daytime/Ascending, AIRS-only) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRS3STD_7_0_TotO3_D` | Ozone Total Column (Nighttime/Descending, AIRS-only) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRS3STD_7_0_TropHeight_A` | Tropopause Height (Daytime/Ascending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_TropHeight_D` | Tropopause Height (Nighttime/Descending, AIRS-only) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_TropPres_A` | Tropopause Pressure (Daytime/Ascending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_TropPres_D` | Tropopause Pressure (Nighttime/Descending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_TropTemp_A` | Tropopause Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STD_7_0_TropTemp_D` | Tropopause Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_CloudFrc_A` | Cloud Fraction (Daytime/Ascending, AIRS-only) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_CloudFrc_D` | Cloud Fraction (Nighttime/Descending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_CloudTopPres_A` | Cloud Top Pressure (Daytime/Ascending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_CloudTopPres_D` | Cloud Top Pressure (Nightime/Descending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_CloudTopTemp_A` | Cloud Top Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_CloudTopTemp_D` | Cloud Top Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_ClrOLR_A` | Outgoing Longwave Radiation Clear Sky (Daytime/Ascending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_ClrOLR_D` | Outgoing Longwave Radiation Clear Sky (Nighttime/Descending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_H2O_MMR_Surf_A` | Water Vapor Mass Mixing Ratio at Surface (Daytime/Ascending, AIRS-only) | gm/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_H2O_MMR_Surf_D` | Water Vapor Mass Mixing Ratio at Surface (Nighttime/Descending, AIRS-only) | gm/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_OLR_A` | Outgoing Longwave Radiation (Daytime/Ascending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_OLR_D` | Outgoing Longwave Radiation (Nighttime/Descending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_RelHumSurf_A` | Relative Humidity at Surface (Daytime/Ascending, AIRS-only) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_RelHumSurf_D` | Relative Humidity at Surface (Nighttime/Descending, AIRS-only) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_SurfAirTemp_A` | Air Temperature at Surface (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_SurfAirTemp_D` | Air Temperature at Surface (Nightime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_SurfSkinTemp_A` | Surface Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_SurfSkinTemp_D` | Surface Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_TotH2OVap_A` | Total Column Water Vapor (Daytime/Ascending, AIRS-only) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_TotH2OVap_D` | Total Column Water Vapor (Nighttime/Descending, AIRS-only) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_TotO3_A` | Ozone Total Column (Daytime/Ascending, AIRS-only) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRS3STM_006_TotO3_D` | Ozone Total Column (Nighttime/Descending, AIRS-only) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRS3STM_006_TropHeight_A` | Tropopause Height (Daytime/Ascending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_TropHeight_D` | Tropopause Height (Nighttime/Descending, AIRS-only) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_TropPres_A` | Tropopause Pressure (Daytime/Ascending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_TropPres_D` | Tropopause Pressure (Nighttime/Descending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_TropTemp_A` | Tropopause Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_006_TropTemp_D` | Tropopause Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_CloudFrc_A` | Cloud Fraction (Daytime/Ascending, AIRS-only) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_CloudFrc_D` | Cloud Fraction (Nighttime/Descending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_CloudTopPres_A` | Cloud Top Pressure (Daytime/Ascending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_CloudTopPres_D` | Cloud Top Pressure (Nightime/Descending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_CloudTopTemp_A` | Cloud Top Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_CloudTopTemp_D` | Cloud Top Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_ClrOLR_A` | Outgoing Longwave Radiation Clear Sky (Daytime/Ascending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_ClrOLR_D` | Outgoing Longwave Radiation Clear Sky (Nighttime/Descending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_H2O_MMR_Surf_A` | Water Vapor Mass Mixing Ratio at Surface (Daytime/Ascending, AIRS-only) | gm/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_H2O_MMR_Surf_D` | Water Vapor Mass Mixing Ratio at Surface (Nighttime/Descending, AIRS-only) | gm/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_OLR_A` | Outgoing Longwave Radiation (Daytime/Ascending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_OLR_D` | Outgoing Longwave Radiation (Nighttime/Descending, AIRS-only) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_RelHumSurf_A` | Relative Humidity at Surface (Daytime/Ascending, AIRS-only) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_RelHumSurf_D` | Relative Humidity at Surface (Nighttime/Descending, AIRS-only) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_SurfAirTemp_A` | Air Temperature at Surface (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_SurfAirTemp_D` | Air Temperature at Surface (Nightime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_SurfSkinTemp_A` | Surface Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_SurfSkinTemp_D` | Surface Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_TotH2OVap_A` | Total Column Water Vapor (Daytime/Ascending, AIRS-only) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_TotH2OVap_D` | Total Column Water Vapor (Nighttime/Descending, AIRS-only) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_TotO3_A` | Ozone Total Column (Daytime/Ascending, AIRS-only) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRS3STM_7_0_TotO3_D` | Ozone Total Column (Nighttime/Descending, AIRS-only) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRS3STM_7_0_TropHeight_A` | Tropopause Height (Daytime/Ascending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_TropHeight_D` | Tropopause Height (Nighttime/Descending, AIRS-only) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_TropPres_A` | Tropopause Pressure (Daytime/Ascending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_TropPres_D` | Tropopause Pressure (Nighttime/Descending, AIRS-only) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_TropTemp_A` | Tropopause Temperature (Daytime/Ascending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRS3STM_7_0_TropTemp_D` | Tropopause Temperature (Nighttime/Descending, AIRS-only) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_CloudFrc_A` | Cloud Fraction (Daytime/Ascending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_CloudFrc_D` | Cloud Fraction (Nighttime/Descending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_CloudTopPres_A` | Cloud Top Pressure (Daytime/Ascending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_CloudTopTemp_A` | Cloud Top Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_CloudTopTemp_D` | Cloud Top Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_ClrOLR_D` | Outgoing Longwave Radiation Clear Sky (Nighttime/Descending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_H2O_MMR_Surf_A` | Water Vapor Mass Mixing Ratio at Surface (Daytime/Ascending) | g/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_H2O_MMR_Surf_D` | Water Vapor Mass Mixing Ratio at Surface (Nighttime/Descending) | g/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_OLR_D` | Outgoing Longwave Radiation (Nighttime/Descending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_RelHumSurf_A` | Relative Humidity at Surface (Daytime/Ascending) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_RelHumSurf_D` | Relative Humidity at Surface (Nighttime/Descending) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_SurfAirTemp_A` | Air temperature at surface (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_SurfAirTemp_D` | Air temperature at surface (Nightime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_SurfSkinTemp_A` | Surface Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_SurfSkinTemp_D` | Surface Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_TotH2OVap_A` | Total Column Water Vapor (Daytime/Ascending) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_TotH2OVap_D` | Total Column Water Vapor (Nightime/Descending) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_TotO3_A` | Ozone Total Column (Daytime/Ascending) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRX3STD_006_TotO3_D` | Ozone Total Column (Nighttime/Descending) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRX3STD_006_TropPres_A` | Tropopause Pressure (Daytime/Ascending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_006_TropTemp_D` | Tropopause Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_CloudFrc_A` | Cloud Fraction (Daytime/Ascending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_CloudFrc_D` | Cloud Fraction (Nighttime/Descending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_CloudTopPres_A` | Cloud Top Pressure (Daytime/Ascending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_CloudTopPres_D` | Cloud Top Pressure (Nightime/Descending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_CloudTopTemp_A` | Cloud Top Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_CloudTopTemp_D` | Cloud Top Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_ClrOLR_A` | Outgoing Longwave Radiation Clear Sky (Daytime/Ascending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_ClrOLR_D` | Outgoing Longwave Radiation Clear Sky (Nighttime/Descending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_H2O_MMR_Surf_A` | Water Vapor Mass Mixing Ratio at Surface (Daytime/Ascending) | g/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_H2O_MMR_Surf_D` | Water Vapor Mass Mixing Ratio at Surface (Nighttime/Descending) | g/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_OLR_A` | Outgoing Longwave Radiation (Daytime/Ascending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_OLR_D` | Outgoing Longwave Radiation (Nighttime/Descending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_RelHumSurf_A` | Relative Humidity at Surface (Daytime/Ascending) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_RelHumSurf_D` | Relative Humidity at Surface (Nighttime/Descending) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_SurfAirTemp_A` | Air temperature at surface (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_SurfAirTemp_D` | Air temperature at surface (Nightime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_SurfSkinTemp_A` | Surface Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_SurfSkinTemp_D` | Surface Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_TotH2OVap_A` | Total Column Water Vapor (Daytime/Ascending) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_TotH2OVap_D` | Total Column Water Vapor (Nightime/Descending) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_TotO3_A` | Ozone Total Column (Daytime/Ascending) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRX3STD_7_0_TotO3_D` | Ozone Total Column (Nighttime/Descending) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRX3STD_7_0_TropHeight_A` | Tropopause Height (Daytime/Ascending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_TropHeight_D` | Tropopause Height (Nighttime/Descending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_TropPres_A` | Tropopause Pressure (Daytime/Ascending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_TropPres_D` | Tropopause Pressure (Nighttime/Descending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_TropTemp_A` | Tropopause Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STD_7_0_TropTemp_D` | Tropopause Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_CloudFrc_A` | Cloud Fraction (Daytime/Ascending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_CloudFrc_D` | Cloud Fraction (Nighttime/Descending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_CloudTopPres_A` | Cloud Top Pressure (Daytime/Ascending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_CloudTopPres_D` | Cloud Top Pressure (Nightime/Descending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_CloudTopTemp_A` | Cloud Top Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_CloudTopTemp_D` | Cloud Top Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_ClrOLR_A` | Outgoing Longwave Radiation Clear Sky (Daytime/Ascending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_ClrOLR_D` | Outgoing Longwave Radiation Clear Sky (Nighttime/Descending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_H2O_MMR_Surf_A` | Water Vapor Mass Mixing Ratio at Surface (Daytime/Ascending) | g/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_H2O_MMR_Surf_D` | Water Vapor Mass Mixing Ratio at Surface (Nighttime/Descending) | g/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_OLR_A` | Outgoing Longwave Radiation (Daytime/Ascending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_OLR_D` | Outgoing Longwave Radiation (Nighttime/Descending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_RelHumSurf_A` | Relative Humidity at Surface (Daytime/Ascending) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_RelHumSurf_D` | Relative Humidity at Surface (Nighttime/Descending) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_SurfAirTemp_A` | Air temperature at surface (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_SurfAirTemp_D` | Air temperature at surface (Nightime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_SurfSkinTemp_A` | Surface Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_SurfSkinTemp_D` | Surface Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_TotH2OVap_A` | Total Column Water Vapor (Daytime/Ascending) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_TotH2OVap_D` | Total Column Water Vapor (Nightime/Descending) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_TotO3_A` | Ozone Total Column (Daytime/Ascending) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRX3STM_006_TotO3_D` | Ozone Total Column (Nighttime/Descending) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRX3STM_006_TropHeight_A` | Tropopause Height (Daytime/Ascending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_TropHeight_D` | Tropopause Height (Nighttime/Descending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_TropPres_A` | Tropopause Pressure (Daytime/Ascending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_TropPres_D` | Tropopause Pressure (Nighttime/Descending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_TropTemp_A` | Tropopause Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_006_TropTemp_D` | Tropopause Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_CloudFrc_A` | Cloud Fraction (Daytime/Ascending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_CloudFrc_D` | Cloud Fraction (Nighttime/Descending) | 1 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_CloudTopPres_A` | Cloud Top Pressure (Daytime/Ascending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_CloudTopPres_D` | Cloud Top Pressure (Nightime/Descending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_CloudTopTemp_A` | Cloud Top Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_CloudTopTemp_D` | Cloud Top Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_ClrOLR_A` | Outgoing Longwave Radiation Clear Sky (Daytime/Ascending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_ClrOLR_D` | Outgoing Longwave Radiation Clear Sky (Nighttime/Descending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_H2O_MMR_Surf_A` | Water Vapor Mass Mixing Ratio at Surface (Daytime/Ascending) | g/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_H2O_MMR_Surf_D` | Water Vapor Mass Mixing Ratio at Surface (Nighttime/Descending) | g/kg | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_OLR_A` | Outgoing Longwave Radiation (Daytime/Ascending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_OLR_D` | Outgoing Longwave Radiation (Nighttime/Descending) | W/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_RelHumSurf_A` | Relative Humidity at Surface (Daytime/Ascending) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_RelHumSurf_D` | Relative Humidity at Surface (Nighttime/Descending) | percent | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_SurfAirTemp_A` | Air temperature at surface (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_SurfAirTemp_D` | Air temperature at surface (Nightime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_SurfSkinTemp_A` | Surface Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_SurfSkinTemp_D` | Surface Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_TotH2OVap_A` | Total Column Water Vapor (Daytime/Ascending) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_TotH2OVap_D` | Total Column Water Vapor (Nightime/Descending) | kg/m2 | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_TotO3_A` | Ozone Total Column (Daytime/Ascending) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRX3STM_7_0_TotO3_D` | Ozone Total Column (Nighttime/Descending) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `AIRX3STM_7_0_TropHeight_A` | Tropopause Height (Daytime/Ascending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_TropHeight_D` | Tropopause Height (Nighttime/Descending) | m | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_TropPres_A` | Tropopause Pressure (Daytime/Ascending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_TropPres_D` | Tropopause Pressure (Nighttime/Descending) | hPa | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_TropTemp_A` | Tropopause Temperature (Daytime/Ascending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `AIRX3STM_7_0_TropTemp_D` | Tropopause Temperature (Nighttime/Descending) | K | [Weather §1](Variables-Weather-Clouds-Radiation) |
| `FLDAS_NOAH01_CP_GL_M_001_Evap_tavg` | total evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_LWdown_f_tavg` | surface downward longwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Lwnet_tavg` | net downward longwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Psurf_f_tavg` | surface pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Qair_f_tavg` | specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Qg_tavg` | soil heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Qh_tavg` | sensible heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Qle_tavg` | latent heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Qs_tavg` | surface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Qsb_tavg` | Subsurface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_RadT_tavg` | surface radiative temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Rainf_f_tavg` | rainfall flux | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SWE_inst` | snow water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SWdown_f_tavg` | surface downward shortwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SnowCover_inst` | snow cover | - | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SnowDepth_inst` | snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Snowf_tavg` | snowfall rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SoilMoi00_10cm_tavg` | Soil moisture content (0 - 10 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SoilMoi100_200cm_tavg` | Soil moisture content (100- 200 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SoilMoi10_40cm_tavg` | Soil moisture content (10 - 40 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SoilMoi40_100cm_tavg` | Soil moisture content (40 - 100 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SoilTemp00_10cm_tavg` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SoilTemp100_200cm_tavg` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SoilTemp10_40cm_tavg` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_SoilTemp40_100cm_tavg` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Swnet_tavg` | net downward shortwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Tair_f_tavg` | Surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_CP_GL_M_001_Wind_f_tavg` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Evap_tavg` | total evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_LWdown_f_tavg` | surface downward longwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Lwnet_tavg` | net downward longwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Psurf_f_tavg` | surface pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Qair_f_tavg` | specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Qg_tavg` | soil heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Qh_tavg` | sensible heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Qle_tavg` | latent heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Qs_tavg` | surface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Qsb_tavg` | Subsurface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_RadT_tavg` | surface radiative temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Rainf_f_tavg` | rainfall flux | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SWE_inst` | snow water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SWdown_f_tavg` | surface downward shortwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SnowCover_inst` | snow cover | - | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SnowDepth_inst` | snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Snowf_tavg` | snowfall rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SoilMoi00_10cm_tavg` | Soil moisture content (0 - 10 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SoilMoi100_200cm_tavg` | Soil moisture content (100 - 200 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SoilMoi10_40cm_tavg` | Soil moisture content (10 - 40 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SoilMoi40_100cm_tavg` | Soil moisture content (40 - 100 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SoilTemp00_10cm_tavg` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SoilTemp100_200cm_tavg` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SoilTemp10_40cm_tavg` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_SoilTemp40_100cm_tavg` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Swnet_tavg` | net downward shortwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Tair_f_tavg` | Surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAH01_C_GL_M_001_Wind_f_tavg` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Evap_tavg` | total evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Psurf_f_tavg` | surface pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Qair_f_tavg` | specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Qs_tavg` | surface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Qsb_tavg` | subsurface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Qsm_tavg` | snowmelt | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_RadT_tavg` | surface radiative temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_RadT_tavg_max` | maximum surface radiative temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_RadT_tavg_min` | minimum surface radiative temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Rainf_f_tavg` | rainfall flux | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Rainf_tavg` | Rainfall | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SWE_inst` | snow water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SWdown_f_tavg` | surface downward shortwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SnowDepth_inst` | snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Snowcover_inst` | snow cover | 1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Snowf_tavg` | snowfall rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SoilMoi00_10cm_tavg` | Soil moisture content (0 - 10cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SoilMoi100_200cm_tavg` | Soil moisture content (100 - 200cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SoilMoi10_40cm_tavg` | Soil moisture content (10 - 40cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SoilMoi40_100cm_tavg` | Soil moisture content (40 - 100 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SoilTemp00_10cm_tavg` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SoilTemp100_200cm_tavg` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SoilTemp10_40cm_tavg` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_SoilTemp40_100cm_tavg` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Swnet_tavg` | net downward shortwave radiation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_TWS_tavg` | terrestrial water storage | mm | [Water §2](Variables-Water-Land-Ocean) |
| `FLDAS_NOAHMP001_G_CA_D_001_Tair_f_tavg` | Surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_AvgSurfT_tavg` | Average Surface Skin temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_CanopInt_tavg` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_ECanop_tavg` | Canopy water evaporation | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_ESoil_tavg` | Direct Evaporation from Bare Soil | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_EvapSnow_tavg` | Snow Evaporation | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Evap_tavg` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_GWS_tavg` | ground_water_storage | mm | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Lwnet_tavg` | Net long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Qg_tavg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Qh_tavg` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Qle_tavg` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Qs_tavg` | Storm surface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Qsb_tavg` | Baseflow-groundwater runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Qsm_tavg` | Snow melt | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_SWE_tavg` | Snow depth water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_SnowDepth_tavg` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_SnowT_tavg` | Snow Surface temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_SoilMoist_P_tavg` | Profile Soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_SoilMoist_RZ_tavg` | Root Zone Soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_SoilMoist_S_tavg` | Surface Soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_Swnet_tavg` | Net short wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_TVeg_tavg` | Transpiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_DA1_D_2_2_TWS_tavg` | Terrestrial water storage | mm | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_AvgSurfT_tavg` | Average surface skin temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_CanopInt_tavg` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_ECanop_tavg` | Canopy water evaporation | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_ESoil_tavg` | Direct evaporation from bare soil | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_EvapSnow_tavg` | Snow evaporation | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Evap_tavg` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_GWS_tavg` | Ground water storage | mm | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_LWdown_f_tavg` | Downward longwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Lwnet_tavg` | Net longwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Psurf_f_tavg` | Surface air pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Qair_f_tavg` | Specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Qg_tavg` | Heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Qh_tavg` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Qle_tavg` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Qs_tavg` | Storm surface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Qsb_tavg` | Baseflow-groundwater runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Qsm_tavg` | Snow melt | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Rainf_f_tavg` | Total precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Rainf_tavg` | Rain precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_SWE_tavg` | Snow depth water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_SWdown_f_tavg` | Downward shortwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_SnowDepth_tavg` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_SnowT_tavg` | Snow surface temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Snowf_tavg` | Snow precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_SoilMoist_P_tavg` | Profile soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_SoilMoist_RZ_tavg` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_SoilMoist_S_tavg` | Surface soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Swnet_tavg` | Net shortwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_TVeg_tavg` | Transpiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_TWS_tavg` | Terrestrial water storage | mm | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Tair_f_tavg` | Near surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_CLSM025_D_2_0_Wind_f_tavg` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Albedo_inst` | Albedo | % | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_AvgSurfT_inst` | Average Surface Skin temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_CanopInt_inst` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_ECanop_tavg` | Canopy water evaporation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_ESoil_tavg` | Direct Evaporation from Bare Soil | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Evap_tavg` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_LWdown_f_tavg` | Downward long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Lwnet_tavg` | Net long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_PotEvap_tavg` | Potential evaporation rate | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Psurf_f_inst` | Surface air pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Qair_f_inst` | Specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Qg_tavg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Qh_tavg` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Qle_tavg` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Qs_acc` | Storm surface runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Qsb_acc` | Baseflow-groundwater runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Qsm_acc` | Snow melt | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Rainf_f_tavg` | Total precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Rainf_tavg` | Rain precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_RootMoist_inst` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SWE_inst` | Snow depth water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SWdown_f_tavg` | Downward short-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SnowDepth_inst` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Snowf_tavg` | Snow precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SoilMoi0_10cm_inst` | Soil moisture content (0 - 10 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SoilMoi100_200cm_inst` | Soil moisture content (100 - 200 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SoilMoi10_40cm_inst` | Soil moisture content (10 - 40 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SoilMoi40_100cm_inst` | Soil moisture content (40 - 100 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SoilTMP0_10cm_inst` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SoilTMP100_200cm_inst` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SoilTMP10_40cm_inst` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_SoilTMP40_100cm_inst` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Swnet_tavg` | Net short wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Tair_f_inst` | Near surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Tveg_tavg` | Transpiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_0_Wind_f_inst` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Albedo_inst` | Albedo | % | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_AvgSurfT_inst` | Average Surface Skin temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_CanopInt_inst` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_ECanop_tavg` | Canopy water evaporation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_ESoil_tavg` | Direct Evaporation from Bare Soil | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Evap_tavg` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_LWdown_f_tavg` | Downward long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Lwnet_tavg` | Net long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_PotEvap_tavg` | Potential evaporation rate | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Psurf_f_inst` | Surface air pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Qair_f_inst` | Specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Qg_tavg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Qh_tavg` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Qle_tavg` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Qs_acc` | Storm surface runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Qsb_acc` | Baseflow-groundwater runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Qsm_acc` | Snow melt | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Rainf_f_tavg` | Total precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Rainf_tavg` | Rain precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_RootMoist_inst` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SWE_inst` | Snow depth water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SWdown_f_tavg` | Downward short-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SnowDepth_inst` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Snowf_tavg` | Snow precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SoilMoi0_10cm_inst` | Soil moisture content (0 - 10 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SoilMoi100_200cm_inst` | Soil moisture content (100 - 200 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SoilMoi10_40cm_inst` | Soil moisture content (10 - 40 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SoilMoi40_100cm_inst` | Soil moisture content (40 - 100 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SoilTMP0_10cm_inst` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SoilTMP100_200cm_inst` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SoilTMP10_40cm_inst` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_SoilTMP40_100cm_inst` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Swnet_tavg` | Net short wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Tair_f_inst` | Near surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Tveg_tavg` | Transpiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_3H_2_1_Wind_f_inst` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Albedo_inst` | Albedo | % | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_AvgSurfT_inst` | Average Surface Skin temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_CanopInt_inst` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_ECanop_tavg` | Canopy water evaporation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_ESoil_tavg` | Direct Evaporation from Bare Soil | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Evap_tavg` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_LWdown_f_tavg` | Downward long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Lwnet_tavg` | Net long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_PotEvap_tavg` | Potential evaporation rate | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Psurf_f_inst` | Surface air pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Qair_f_inst` | Specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Qg_tavg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Qh_tavg` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Qle_tavg` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Qs_acc` | Storm surface runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Qsb_acc` | Baseflow-groundwater runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Qsm_acc` | Snow melt | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Rainf_f_tavg` | Total precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Rainf_tavg` | Rain precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_RootMoist_inst` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SWE_inst` | Snow depth water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SWdown_f_tavg` | Downward short-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SnowDepth_inst` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Snowf_tavg` | Snow precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SoilMoi0_10cm_inst` | Soil moisture content (0 - 10 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SoilMoi100_200cm_inst` | Soil moisture content (100 - 200 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SoilMoi10_40cm_inst` | Soil moisture content (10 - 40 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SoilMoi40_100cm_inst` | Soil moisture content (40 - 100 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SoilTMP0_10cm_inst` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SoilTMP100_200cm_inst` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SoilTMP10_40cm_inst` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_SoilTMP40_100cm_inst` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Swnet_tavg` | Net short wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Tair_f_inst` | Near surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Tveg_tavg` | Transpiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_0_Wind_f_inst` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Albedo_inst` | Albedo | % | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_AvgSurfT_inst` | Average Surface Skin temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_CanopInt_inst` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_ECanop_tavg` | Canopy water evaporation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_ESoil_tavg` | Direct Evaporation from Bare Soil | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Evap_tavg` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_LWdown_f_tavg` | Downward long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Lwnet_tavg` | Net long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_PotEvap_tavg` | Potential evaporation rate | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Psurf_f_inst` | Surface air pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Qair_f_inst` | Specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Qg_tavg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Qh_tavg` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Qle_tavg` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Qs_acc` | Storm surface runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Qsb_acc` | Baseflow-groundwater runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Qsm_acc` | Snow melt | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Rainf_f_tavg` | Total precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Rainf_tavg` | Rain precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_RootMoist_inst` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SWE_inst` | Snow depth water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SWdown_f_tavg` | Downward short-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SnowDepth_inst` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Snowf_tavg` | Snow precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SoilMoi0_10cm_inst` | Soil moisture content (0 - 10 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SoilMoi100_200cm_inst` | Soil moisture content (100 - 200 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SoilMoi10_40cm_inst` | Soil moisture content (10 - 40 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SoilMoi40_100cm_inst` | Soil moisture content (40 - 100 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SoilTMP0_10cm_inst` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SoilTMP100_200cm_inst` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SoilTMP10_40cm_inst` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_SoilTMP40_100cm_inst` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Swnet_tavg` | Net short wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Tair_f_inst` | Near surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Tveg_tavg` | Transpiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH025_M_2_1_Wind_f_inst` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Albedo_inst` | Albedo | % | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_AvgSurfT_inst` | Average Surface Skin temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_CanopInt_inst` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_ECanop_tavg` | Canopy water evaporation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_ESoil_tavg` | Direct Evaporation from Bare Soil | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Evap_tavg` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_LWdown_f_tavg` | Downward long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Lwnet_tavg` | Net long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_PotEvap_tavg` | Potential evaporation rate | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Psurf_f_inst` | Surface air pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Qair_f_inst` | Specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Qg_tavg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Qh_tavg` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Qle_tavg` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Qs_acc` | Storm surface runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Qsb_acc` | Baseflow-groundwater runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Rainf_f_tavg` | Total precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Rainf_tavg` | Rain precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_RootMoist_inst` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SWdown_f_tavg` | Downward short-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Snowf_tavg` | Snow precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SoilMoi0_10cm_inst` | Soil moisture content (0 - 10 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SoilMoi100_200cm_inst` | Soil moisture content (100 - 200 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SoilMoi10_40cm_inst` | Soil moisture content (10 - 40 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SoilMoi40_100cm_inst` | Soil moisture content (40 - 100 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SoilTMP0_10cm_inst` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SoilTMP100_200cm_inst` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SoilTMP10_40cm_inst` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_SoilTMP40_100cm_inst` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Swnet_tavg` | Net short wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Tair_f_inst` | Near surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Tveg_tavg` | Transpiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_0_Wind_f_inst` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Albedo_inst` | Albedo | % | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_AvgSurfT_inst` | Average Surface Skin temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_CanopInt_inst` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_ECanop_tavg` | Canopy water evaporation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_ESoil_tavg` | Direct Evaporation from Bare Soil | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Evap_tavg` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_LWdown_f_tavg` | Downward long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Lwnet_tavg` | Net long-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_PotEvap_tavg` | Potential evaporation rate | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Psurf_f_inst` | Surface air pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Qair_f_inst` | Specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Qg_tavg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Qh_tavg` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Qle_tavg` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Qs_acc` | Storm surface runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Qsb_acc` | Baseflow-groundwater runoff | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Qsm_acc` | Snow melt | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Rainf_f_tavg` | Total precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Rainf_tavg` | Rain precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_RootMoist_inst` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SWE_inst` | Snow depth water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SWdown_f_tavg` | Downward short-wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SnowDepth_inst` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Snowf_tavg` | Snow precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SoilMoi0_10cm_inst` | Soil moisture content (0 - 10 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SoilMoi100_200cm_inst` | Soil moisture content (100 - 200 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SoilMoi10_40cm_inst` | Soil moisture content (10 - 40 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SoilMoi40_100cm_inst` | Soil moisture content (40 - 100 cm underground) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SoilTMP0_10cm_inst` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SoilTMP100_200cm_inst` | Soil temperature (100 - 200 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SoilTMP10_40cm_inst` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_SoilTMP40_100cm_inst` | Soil temperature (40 - 100 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Swnet_tavg` | Net short wave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Tair_f_inst` | Near surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Tveg_tavg` | Transpiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `GLDAS_NOAH10_M_2_1_Wind_f_inst` | Near surface wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `GPCPDAY_3_3_precip` | precipitation | mm/day | [Water §1](Variables-Water-Land-Ocean) |
| `GPCPDAY_3_3_probability_liquid_phase` | probability of liquid phase | percent | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGDE_07_precipitation` | Merged satellite-gauge precipitation estimate - Final Run (recommended for general use) | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGDF_07_precipitation` | Merged satellite-gauge precipitation estimate - Final Run (recommended for general use) | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGDL_07_precipitation` | Merged satellite-gauge precipitation estimate - Final Run (recommended for general use) | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGHHE_07_precipitation` | Multi-satellite precipitation estimate with gauge calibration - Final Run (recommended for general use) | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGHHE_07_randomError` | Random error for gauge-calibrated multi-satellite precipitation - Final Run | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGHHL_07_precipitation` | Multi-satellite precipitation estimate with gauge calibration - Final Run (recommended for general use) | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGHHL_07_randomError` | Random error for gauge-calibrated multi-satellite precipitation - Final Run | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGHH_07_precipitation` | Multi-satellite precipitation estimate with gauge calibration - Final Run (recommended for general use) | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGHH_07_precipitationQualityIndex` | Quality Index for precipitation field - Final Run | index | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGHH_07_probabilityLiquidPrecipitation` | Probability of liquid phase - Final Run | percent | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGHH_07_randomError` | Random error for gauge-calibrated multi-satellite precipitation - Final Run | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGM_07_precipitation` | Merged satellite-gauge precipitation estimate - Final Run (recommended for general use) | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGM_07_precipitationQualityIndex` | Quality Index for precipitation field - Final Run | Equivalent gauges per 2.5 deg box | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGM_07_probabilityLiquidPrecipitation` | Accumulation-weighted probability of liquid phase - Final Run | percent | [Water §1](Variables-Water-Land-Ocean) |
| `GPM_3IMERGM_07_randomError` | Random error for merged satellite-gauge precipitation - Final Run | mm/hr | [Water §1](Variables-Water-Land-Ocean) |
| `GRACEDADM_CLSM0125US_7D_4_0_gws_inst` | Groundwater storage percentile | % | [Water §2](Variables-Water-Land-Ocean) |
| `GRACEDADM_CLSM0125US_7D_4_0_rtzsm_inst` | Root zone soil moisture percentile | % | [Water §2](Variables-Water-Land-Ocean) |
| `GRACEDADM_CLSM0125US_7D_4_0_sfsm_inst` | Surface soil moisture percentile | % | [Water §2](Variables-Water-Land-Ocean) |
| `GRACEDADM_CLSM025GL_7D_3_0_gws_inst` | Groundwater storage percentile | % | [Water §2](Variables-Water-Land-Ocean) |
| `GRACEDADM_CLSM025GL_7D_3_0_rtzsm_inst` | Root zone soil moisture percentile | % | [Water §2](Variables-Water-Land-Ocean) |
| `GRACEDADM_CLSM025GL_7D_3_0_sfsm_inst` | Surface soil moisture percentile | % | [Water §2](Variables-Water-Land-Ocean) |
| `M2I1NXLFO_5_12_4_QLML` | Surface specific humidity, Instantaneous | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2I1NXLFO_5_12_4_SPEEDLML` | Surface wind speed, Instantaneous | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2I1NXLFO_5_12_4_TLML` | Surface air temperature over land, Instantaneous | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2IMNPASM_5_12_4_PHIS` | surface geopotential height | m2/s2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2IMNXASM_5_12_4_DISPH` | zero_plane_displacement_height | m | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2IMNXASM_5_12_4_QV10M` | 10-meter_specific_humidity | kg kg-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2IMNXASM_5_12_4_QV2M` | 2-meter_specific_humidity | kg kg-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2IMNXASM_5_12_4_T10M` | 10-meter_air_temperature | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2IMNXASM_5_12_4_T2M` | 2-meter_air_temperature | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2IMNXASM_5_12_4_TO3` | total_column_ozone | Dobsons | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `M2IMNXASM_5_12_4_TROPQ` | tropopause_specific_humidity_using_blended_TROPP_estimate | kg kg-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2IMNXASM_5_12_4_TROPT` | tropopause_temperature_using_blended_TROPP_estimate | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2SDNXSLV_5_12_4_T2MMAX` | 2-meter air temperature - daily max | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2SDNXSLV_5_12_4_T2MMEAN` | 2-meter air temperature - daily mean | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2SDNXSLV_5_12_4_T2MMIN` | 2-meter air temperature - daily min | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXADG_5_12_4_DUSCATFM` | Dust Scattering AOT 550 nm - PM 1.0 um, time averaged | 1 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_BCCMASS` | Black Carbon Column Mass Density, time average | kg m-2 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_BCSMASS` | Black Carbon Surface Mass Concentration, time average | kg m-3 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_DUCMASS` | Dust Column Mass Density, time average | kg m-2 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_DUCMASS25` | Dust Column Mass Density - PM 2.5, time average | kg m-2 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_DUEXTT25` | Dust Extinction AOT 550 nm - PM 2.5, time average | 1 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_DUEXTTAU` | Dust Extinction AOT 550 nm, time average | 1 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_DUSMASS` | Dust Surface Mass Concentration, time average | kg m-3 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_DUSMASS25` | Dust Surface Mass Concentration - PM 2.5, time average | kg m-3 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_OCCMASS` | Organic Carbon Column Mass Density (ENSEMBLE), time average | kg m-2 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_OCSMASS` | Organic Carbon Surface Mass Concentration (ENSEMBLE), time average | kg m-3 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_SO2CMASS` | SO2 Column Mass Density (ENSEMBLE), time average | kg m-2 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_SO2SMASS` | SO2 Surface Mass Concentration (ENSEMBLE) , time average | kg m-3 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_SO4CMASS` | SO4 Column Mass Density (ENSEMBLE), time average | kg m-2 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_SO4SMASS` | SO4 Surface Mass Concentration (ENSEMBLE), time average | kg m-3 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_SSCMASS25` | Sea Salt Column Mass Density - PM 2.5, time average | kg m-2 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_SSSMASS25` | Sea Salt Surface Mass Concentration - PM 2.5, time average | kg m-3 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_TOTANGSTR` | Total Aerosol Angstrom parameter (470-870 nm), time average | 1 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_TOTEXTTAU` | Total Aerosol Extinction AOT 550 nm, time average | 1 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXAER_5_12_4_TOTSCATAU` | Total Aerosol Scattering AOT 550 nm, time average | 1 | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXFLX_5_12_4_EFLUX` | Total latent energy flux, time average | W m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXFLX_5_12_4_EVAP` | Evaporation from turbulence, time average | kg m-2 s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXFLX_5_12_4_HFLUX` | Sensible heat flux from turbulence, time average | W m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXFLX_5_12_4_PRECTOT` | Total surface precipitation, time average | kg m-2 s-1 | [Water §1](Variables-Water-Land-Ocean) |
| `M2T1NXFLX_5_12_4_PRECTOTCORR` | Bias corrected total surface precipitation, time average | kg m-2 s-1 | [Water §1](Variables-Water-Land-Ocean) |
| `M2T1NXFLX_5_12_4_SPEED` | Surface wind speed, time average | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXFLX_5_12_4_SPEEDMAX` | Surface wind maximum speed | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXFLX_5_12_4_ULML` | Surface eastward wind, time average | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXFLX_5_12_4_VLML` | Surface northward wind, time average | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXLFO_5_12_4_LWGAB` | Surface absorbed longwave radiation, time average | W m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXLFO_5_12_4_SWGDN` | Incident shortwave radiation land, time average | W m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXLND_5_12_4_GWETTOP` | Surface soil wetness, time average | 1 | [Water §2](Variables-Water-Land-Ocean) |
| `M2T1NXRAD_5_12_4_ALBEDO` | Surface albedo, time average | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_ALBNIRDF` | Surface albedo for near infrared diffuse, time average | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_ALBVISDF` | Surface albedo for visible diffuse, time average | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_CLDHGH` | Cloud area fraction for high clouds, time average | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_CLDLOW` | Cloud area fraction for low clouds, time average | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_CLDMID` | Cloud area fraction for middle clouds, time average | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_CLDTOT` | Total cloud area fraction, time average | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_EMIS` | Surface emissivity, time average | 1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_LWGNT` | Surface net downward longwave flux, time average | W m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_SWGDN` | Surface incoming shortwave flux, time average | W m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_SWGDNCLR` | Surface incoming shortwave flux (clear sky), time average | W m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXRAD_5_12_4_SWGNT` | Surface net downward shortwave flux, time average | W m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_CLDTMP` | Cloud top temperature, time average | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_PS` | Surface pressure, time average | Pa | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_T2M` | 2-meter air temperature, time average | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_TO3` | Total column ozone, time average | Dobsons | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `M2T1NXSLV_5_12_4_TQV` | Total precipitable water vapor, time average | kg m-2 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_TS` | Surface skin temperature, time average | K | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_U10M` | 10-meter Eastward wind, time average | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_U50M` | 50-meter eastward wind, time average | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_V10M` | 10-meter Northward wind, time average | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `M2T1NXSLV_5_12_4_V50M` | 50-meter northward wind, time average | m s-1 | [Weather §2](Variables-Weather-Clouds-Radiation) |
| `NCALDAS_NOAH0125_D_2_0_Evap` | Evapotranspiration | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_FloodedArea` | Flooded area | m^2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_FloodedFrac` | Flooded fraction | fraction | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_IrrigatedWater` | Irrigated water rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_LWdown_f` | Downward longwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_LWnet` | Net longwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_PotEvap` | Potential evaporation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Psurf_f` | Near surface air pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Qair_f` | Specific humidity | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Qg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Qh` | Sensible heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Qle` | Latent heat net flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Qs` | Storm surface runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Qsb` | Baseflow-groundwater runoff | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Rainf` | Rain precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Rainf_f` | Total precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SWE` | Snow depth water equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SWdown_f` | Downward shortwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SWnet` | Net shortwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Snowf` | Snow precipitation rate | kg m-2 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SoilMoist0_10cm` | Soil moisture content (0 - 10 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SoilMoist100_200cm` | Soil moisture content (100 - 200 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SoilMoist10_40cm` | Soil moisture content (10 - 40 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SoilMoist40_100cm` | Soil moisture content (40 - 100 cm underground) | m^3 m-3 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SoilTemp0_10cm` | Soil temperature (0 - 10 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SoilTemp100_200cm` | Soil temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SoilTemp10_40cm` | Soil temperature (10 - 40 cm underground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_SoilTemp40_100cm` | Soil temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Streamflow` | Streamflow | m^3 s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Tair_f` | Near surface air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Tair_f_max` | Daily maximum temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Tair_f_min` | Daily minimum air temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `NCALDAS_NOAH0125_D_2_0_Wind_f` | Wind speed | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_CAPE` | Convective Available Potential Energy | J kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_CRainf_frac` | Fraction of total precipitation that is convective | 1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_LWdown` | Longwave radiation flux downwards (surface) | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_PSurf` | Surface pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_PotEvap` | Potential evaporation | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_Qair` | Specific humidity (2-meter above ground) | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_Rainf` | Total precipitation | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_SWdown` | Shortwave radiation flux downwards (surface) | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_Tair` | Air Temperature (2-meter above ground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_Wind_E` | Wind speed (10-meter above ground Zonal wind) | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_H_2_0_Wind_N` | Wind speed (10-m above ground Meridional wind) | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_CAPE` | Convective Available Potential Energy | J kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_CRainf` | Convective precipitation | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_LWdown` | Longwave radiation flux downwards (surface) | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_PSurf` | Surface pressure | Pa | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_PotEvap` | Potential evaporation | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_Qair` | Specific humidity (2-meter above ground) | kg kg-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_Rainf` | Total precipitation | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_SWdown` | Shortwave radiation flux downwards (surface) | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_Tair` | Air Temperature (2-meter above ground) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_Wind_E` | Wind speed (10-meter above ground Zonal wind) | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_FORA0125_M_2_0_Wind_N` | Wind speed (10-m above ground Meridional wind) | m s-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_Evap` | Total evapotranspiration | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_Qg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_Qh` | Sensible heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_Qle` | Latent heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_Qs` | Surface runoff (non-infiltrating) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_Qsb` | Subsurface runoff (baseflow) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_SoilM_0_100cm` | Soil moisture content (0-100cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_SoilM_0_10cm` | Soil moisture content (0-10cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_SoilM_0_200cm` | Soil moisture content (0-200cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_SoilM_10_40cm` | Soil moisture content (10-40cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_SoilM_40_200cm` | Soil moisture content (40-200cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_MOS0125_H_2_0_SoilT` | Soil temperature | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Albedo` | Albedo | % | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_AvgSurfT` | Temperature (average surface skin) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_CanopInt` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_ECanop` | Canopy water evaporation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_ESoil` | Direct evaporation from bare soil | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Evap` | Total evapotranspiration | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_LWdown` | Surface incident longwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_LWnet` | Surface net longwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_PotEvap` | Potential evapotranspiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Qf` | Snow phase-change heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Qg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Qh` | Sensible heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Qle` | Latent heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Qs` | Surface runoff (non-infiltrating) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Qsb` | Subsurface runoff (baseflow) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Qsm` | Snowmelt | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Rainf` | Rainfall (unfrozen precipitation) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_RootMoist` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SMAvail_0_100cm` | Soil moisture availability (0-100cm) | % | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SMAvail_0_200cm` | Soil moisture availability (0-200cm) | % | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SMLiq_0_10cm` | Liquid soil moisture content (0-10cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SMLiq_100_200cm` | Liquid soil moisture content (100-200cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SMLiq_10_40cm` | Liquid soil moisture content (10-40cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SMLiq_40_100cm` | Liquid soil moisture content (40-100cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SWE` | Snow Water Equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SWdown` | Surface incident shortwave radiation flux downwards | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SWnet` | Surface net shortwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SnowDepth` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SnowFrac` | Snow cover | fraction | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Snowf` | Frozen precipitation (snowfall) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilM_0_100cm` | Soil moisture content (0-100cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilM_0_10cm` | Soil moisture content (0-10cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilM_0_200cm` | Soil moisture content (0-200cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilM_100_200cm` | Soil moisture content (100-200cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilM_10_40cm` | Soil moisture content (10-40cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilM_40_100cm` | Soil moisture content (40-100cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilT_0_10cm` | Soil temperature (0-10cm) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilT_100_200cm` | Soil temperature (100-200cm) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilT_10_40cm` | Soil temperature (10-40cm) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SoilT_40_100cm` | Soil temperature (40-100cm) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_Streamflow` | Streamflow | m^3 sec-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_SubSnow` | Sublimation (evaporation from snow) | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_H_2_0_TVeg` | Transpiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Albedo` | Albedo | % | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_AvgSurfT` | Temperature (average surface skin) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_CanopInt` | Plant canopy surface water | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_ECanop` | Canopy water evaporation | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_ESoil` | Direct evaporation from bare soil | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Evap` | Total evapotranspiration | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_LWdown` | Surface incident longwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_LWnet` | Surface net longwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_PotEvap` | Potential evapotranspiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Qf` | Snow phase-change heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Qg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Qh` | Sensible heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Qle` | Latent heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Qs` | Surface runoff (non-infiltrating) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Qsb` | Subsurface runoff (baseflow) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Qsm` | Snowmelt | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Rainf` | Rainfall (unfrozen precipitation) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_RootMoist` | Root zone soil moisture | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SMAvail_0_100cm` | Soil moisture availability (0-100cm) | % | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SMAvail_0_200cm` | Soil moisture availability (0-200cm) | % | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SMLiq_0_10cm` | Liquid soil moisture content (0-10cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SMLiq_100_200cm` | Liquid soil moisture content (100-200cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SMLiq_10_40cm` | Liquid soil moisture content (10-40cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SMLiq_40_100cm` | Liquid soil moisture content (40-100cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SWE` | Snow Water Equivalent | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SWdown` | Surface incident shortwave radiation flux downwards | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SWnet` | Surface net shortwave radiation flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SnowDepth` | Snow depth | m | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SnowFrac` | Snow cover | fraction | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Snowf` | Frozen precipitation (snowfall) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilM_0_100cm` | Soil moisture content (0-100cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilM_0_10cm` | Soil moisture content (0-10cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilM_0_200cm` | Soil moisture content (0-200cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilM_100_200cm` | Soil moisture content (100-200cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilM_10_40cm` | Soil moisture content (10-40cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilM_40_100cm` | Soil moisture content (40-100cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilT_0_10cm` | Soil temperature (0-10cm) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilT_100_200cm` | Soil temperature (100-200cm) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilT_10_40cm` | Soil temperature (10-40cm) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SoilT_40_100cm` | Soil temperature (40-100cm) | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_Streamflow` | Streamflow | m^3 sec-1 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_SubSnow` | Sublimation (evaporation from snow) | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_NOAH0125_M_2_0_TVeg` | Transpiration | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_Evap` | Total evapotranspiration | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_Qg` | Ground heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_Qh` | Sensible heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_Qle` | Latent heat flux | W m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_Qs` | Surface runoff (non-infiltrating) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_Qsb` | Subsurface runoff (baseflow) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_SoilM_0_100cm` | Soil moisture content (0-100cm) | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_SoilM_layer1` | Soil moisture content VIC layer 1 | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_SoilM_layer2` | Soil moisture content VIC layer 2 | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_SoilM_layer3` | Soil moisture content VIC layer 3 | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_SoilM_total` | Soil moisture content VIC total column depth | kg m-2 | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_SoilT_layer1` | Soil temperature VIC layer 1 | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_SoilT_layer2` | Soil temperature VIC layer 2 | K | [Water §2](Variables-Water-Land-Ocean) |
| `NLDAS_VIC0125_H_2_0_SoilT_layer3` | Soil temperature VIC layer 3 | K | [Water §2](Variables-Water-Land-Ocean) |
| `NOBM_DAY_R2017_chl` | Chlorophytes (water only) | mg m-3 | [Water §4](Variables-Water-Land-Ocean) |
| `NOBM_DAY_R2017_coc` | Coccolithophores (water only) | mg m-3 | [Water §4](Variables-Water-Land-Ocean) |
| `NOBM_DAY_R2017_cya` | Cyanobacteria (water only) | mg m-3 | [Water §4](Variables-Water-Land-Ocean) |
| `NOBM_DAY_R2017_dia` | Diatoms (water only) | mg m-3 | [Water §4](Variables-Water-Land-Ocean) |
| `NOBM_DAY_R2017_h` | Ocean mixed layer depth (water only) | m | [Water §4](Variables-Water-Land-Ocean) |
| `NOBM_DAY_R2017_irn` | Iron (water only) | nanomole L-1 | [Water §4](Variables-Water-Land-Ocean) |
| `NOBM_DAY_R2017_rno` | Nitrate (water only) | micromole L-1 | [Water §4](Variables-Water-Land-Ocean) |
| `NOBM_DAY_R2017_tot` | Total chlorophyll (water only) | mg m-3 | [Water §4](Variables-Water-Land-Ocean) |
| `OCO2_GEOS_L3CO2_DAY_10r_XCO2` | Carbon dioxide, assimilated dry-air column average | mol CO2/mol dry | [Air §2–7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolAbsOpticalDepth354` | Aerosol absorption optical depth at 354 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolAbsOpticalDepth388` | Aerosol absorption optical depth at 388 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolAbsOpticalDepth500` | Aerosol absorption optical depth at 500 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolOpticalDepth354` | Aerosol optical depth at 354 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolOpticalDepth388` | Aerosol optical depth at 388 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolOpticalDepth500` | Aerosol optical depth at 500 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolSingleScattAlb354` | Aerosol single-scattering albedo at 354 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolSingleScattAlb388` | Aerosol single-scattering albedo at 388 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_FinalAerosolSingleScattAlb500` | Aerosol single-scattering albedo at 500 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMAERUVd_003_UVAerosolIndex` | UV Aerosol Index | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMDOAO3e_003_ColumnAmountO3` | Ozone Total Column (DOAS) | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `OMHCHOd_003_key_science_data_column_amount` | HCHO column amount | molecules/cm^2 | [Air §9](Variables-Air-Pollutants-and-Aerosols) |
| `OMNO2d_003_ColumnAmountNO2CloudScreened` | NO2 total column, cloud-screened | molec/cm2 | [Air §8](Variables-Air-Pollutants-and-Aerosols) |
| `OMNO2d_003_ColumnAmountNO2TropCloudScreened` | NO2 tropospheric column, cloud-screened | molec/cm2 | [Air §8](Variables-Air-Pollutants-and-Aerosols) |
| `OMSO2e_003_ColumnAmountSO2` | SO2 column in the planetary boundary layer (PCA algorithm) | DU | [Air §2](Variables-Air-Pollutants-and-Aerosols) |
| `OMTO3d_003_ColumnAmountO3` | Ozone total column | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `OMTO3d_003_RadiativeCloudFraction` | Radiative cloud fraction | 1 | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `OMTO3d_003_UVAerosolIndex` | UV Aerosol Index | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `OMTO3e_003_ColumnAmountO3` | Ozone total column | DU | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `OMTO3e_003_RadiativeCloudFraction` | Radiative cloud fraction | 1 | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `OMUVBd_003_ErythemalDailyDose` | Erythemal Daily Dose (Local Noon) | J/m2 | [Air §12](Variables-Air-Pollutants-and-Aerosols) |
| `OMUVBd_003_ErythemalDoseRate` | Erythemal Dose Rate (Local Noon) | mW/m2 | [Air §12](Variables-Air-Pollutants-and-Aerosols) |
| `OMUVBd_003_Irradiance305` | Irradiance 305 nm (Local Noon) | mW/m2/nm | [Air §12](Variables-Air-Pollutants-and-Aerosols) |
| `OMUVBd_003_Irradiance310` | Irradiance 310 nm (Local Noon) | mW/m2/nm | [Air §12](Variables-Air-Pollutants-and-Aerosols) |
| `OMUVBd_003_Irradiance324` | Irradiance 324 nm (Local Noon) | mW/m2/nm | [Air §12](Variables-Air-Pollutants-and-Aerosols) |
| `OMUVBd_003_Irradiance380` | Irradiance 380 nm (Local Noon) | mW/m2/nm | [Air §12](Variables-Air-Pollutants-and-Aerosols) |
| `OMUVBd_003_UVindex` | UV Index (Local Noon) | 1 | [Air §12](Variables-Air-Pollutants-and-Aerosols) |
| `SMERGE_RZSM0_40CM_2_0_CCI_ano` | CCI derived soil moisture anomalies of 0-40 cm layer | m3/m3 | [Water §2](Variables-Water-Land-Ocean) |
| `SMERGE_RZSM0_40CM_2_0_RZSM` | Averaged soil moisture of 0-40 cm layer | m3/m3 | [Water §2](Variables-Water-Land-Ocean) |
| `TRMM_3B42_Daily_7_precipitation` | Precipitation Rate | mm | [Water §1](Variables-Water-Land-Ocean) |
| `TRMM_3B43_7_precipitation` | Precipitation Rate | mm | [Water §1](Variables-Water-Land-Ocean) |

## MERRA-2 monthly aerosols (`cmr_variables` / `harmony_variables M2TMNXAER`, 103 each, identical)

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `BCANGSTR` | Black Carbon Angstrom parameter [470-870 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `BCCMASS` | Black Carbon Column Mass Density | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `BCEXTTAU` | Black Carbon Extinction AOT [550 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `BCFLUXU` | Black Carbon column u-wind mass flux | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `BCFLUXV` | Black Carbon column v-wind mass flux | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `BCSCATAU` | Black Carbon Scattering AOT [550 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `BCSMASS` | Black Carbon Surface Mass Concentration | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DMSCMASS` | DMS Column Mass Density __ENSEMBLE__ | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DMSSMASS` | DMS Surface Mass Concentration __ENSEMBLE__ | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUANGSTR` | Dust Angstrom parameter [470-870 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUCMASS` | Dust Column Mass Density | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUCMASS25` | Dust Column Mass Density - PM 2.5 | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUEXTT25` | Dust Extinction AOT [550 nm] - PM 2.5 | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUEXTTAU` | Dust Extinction AOT [550 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUFLUXU` | Dust column u-wind mass flux | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUFLUXV` | Dust column v-wind mass flux | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUSCAT25` | Dust Scattering AOT [550 nm] - PM 2.5 | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUSCATAU` | Dust Scattering AOT [550 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUSMASS` | Dust Surface Mass Concentration | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `DUSMASS25` | Dust Surface Mass Concentration - PM 2.5 | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `OCANGSTR` | Organic Carbon Angstrom parameter [470-870 nm] __ENSEMBLE__ | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `OCCMASS` | Organic Carbon Column Mass Density __ENSEMBLE__ | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `OCEXTTAU` | Organic Carbon Extinction AOT [550 nm] __ENSEMBLE__ | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `OCFLUXU` | Organic Carbon column u-wind mass flux __ENSEMBLE__ | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `OCFLUXV` | Organic Carbon column v-wind mass flux __ENSEMBLE__ | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `OCSCATAU` | Organic Carbon Scattering AOT [550 nm] __ENSEMBLE__ | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `OCSMASS` | Organic Carbon Surface Mass Concentration __ENSEMBLE__ | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SO2CMASS` | SO2 Column Mass Density __ENSEMBLE__ | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SO2SMASS` | SO2 Surface Mass Concentration __ENSEMBLE__ | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SO4CMASS` | SO4 Column Mass Density __ENSEMBLE__ | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SO4SMASS` | SO4 Surface Mass Concentration __ENSEMBLE__ | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSANGSTR` | Sea Salt Angstrom parameter [470-870 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSCMASS` | Sea Salt Column Mass Density | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSCMASS25` | Sea Salt Column Mass Density - PM 2.5 | kg m-2 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSEXTT25` | Sea Salt Extinction AOT [550 nm] - PM 2.5 | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSEXTTAU` | Sea Salt Extinction AOT [550 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSFLUXU` | Sea Salt column u-wind mass flux | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSFLUXV` | Sea Salt column v-wind mass flux | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSSCAT25` | Sea Salt Scattering AOT [550 nm] - PM 2.5 | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSSCATAU` | Sea Salt Scattering AOT [550 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSSMASS` | Sea Salt Surface Mass Concentration | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SSSMASS25` | Sea Salt Surface Mass Concentration - PM 2.5 | kg m-3 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SUANGSTR` | SO4 Angstrom parameter [470-870 nm] __ENSEMBLE__ | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SUEXTTAU` | SO4 Extinction AOT [550 nm] __ENSEMBLE__ | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SUFLUXU` | SO4 column u-wind mass flux __ENSEMBLE__ | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SUFLUXV` | SO4 column v-wind mass flux __ENSEMBLE__ | kg m-1 s-1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `SUSCATAU` | SO4 Scattering AOT [550 nm] __ENSEMBLE__ | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `TOTANGSTR` | Total Aerosol Angstrom parameter [470-870 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `TOTEXTTAU` | Total Aerosol Extinction AOT [550 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `TOTSCATAU` | Total Aerosol Scattering AOT [550 nm] | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_BCANGSTR` | variance of the hourly BCANGSTR within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_BCCMASS` | variance of the hourly BCCMASS within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_BCEXTTAU` | variance of the hourly BCEXTTAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_BCFLUXU` | variance of the hourly BCFLUXU within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_BCFLUXV` | variance of the hourly BCFLUXV within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_BCSCATAU` | variance of the hourly BCSCATAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_BCSMASS` | variance of the hourly BCSMASS within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DMSCMASS` | variance of the hourly DMSCMASS within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DMSSMASS` | variance of the hourly DMSSMASS within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUANGSTR` | variance of the hourly DUANGSTR within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUCMASS` | variance of the hourly DUCMASS within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUCMASS25` | variance of the hourly DUCMASS25 within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUEXTT25` | variance of the hourly DUEXTT25 within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUEXTTAU` | variance of the hourly DUEXTTAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUFLUXU` | variance of the hourly DUFLUXU within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUFLUXV` | variance of the hourly DUFLUXV within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUSCAT25` | variance of the hourly DUSCAT25 within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUSCATAU` | variance of the hourly DUSCATAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUSMASS` | variance of the hourly DUSMASS within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_DUSMASS25` | variance of the hourly DUSMASS25 within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_OCANGSTR` | variance of the hourly OCANGSTR within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_OCCMASS` | variance of the hourly OCCMASS within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_OCEXTTAU` | variance of the hourly OCEXTTAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_OCFLUXU` | variance of the hourly OCFLUXU within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_OCFLUXV` | variance of the hourly OCFLUXV within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_OCSCATAU` | variance of the hourly OCSCATAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_OCSMASS` | variance of the hourly OCSMASS within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SO2CMASS` | variance of the hourly SO2CMASS within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SO2SMASS` | variance of the hourly SO2SMASS within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SO4CMASS` | variance of the hourly SO4CMASS within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SO4SMASS` | variance of the hourly SO4SMASS within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSANGSTR` | variance of the hourly SSANGSTR within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSCMASS` | variance of the hourly SSCMASS within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSCMASS25` | variance of the hourly SSCMASS25 within the month | (kg m-2)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSEXTT25` | variance of the hourly SSEXTT25 within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSEXTTAU` | variance of the hourly SSEXTTAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSFLUXU` | variance of the hourly SSFLUXU within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSFLUXV` | variance of the hourly SSFLUXV within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSSCAT25` | variance of the hourly SSSCAT25 within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSSCATAU` | variance of the hourly SSSCATAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSSMASS` | variance of the hourly SSSMASS within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SSSMASS25` | variance of the hourly SSSMASS25 within the month | (kg m-3)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SUANGSTR` | variance of the hourly SUANGSTR within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SUEXTTAU` | variance of the hourly SUEXTTAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SUFLUXU` | variance of the hourly SUFLUXU within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SUFLUXV` | variance of the hourly SUFLUXV within the month | (kg m-1 s-1)² | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_SUSCATAU` | variance of the hourly SUSCATAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_TOTANGSTR` | variance of the hourly TOTANGSTR within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_TOTEXTTAU` | variance of the hourly TOTEXTTAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `Var_TOTSCATAU` | variance of the hourly TOTSCATAU within the month | 1 | [Air §1–7](Variables-Air-Pollutants-and-Aerosols) |
| `lat` | latitude | degrees_north | coordinate |
| `lon` | longitude | degrees_east | coordinate |
| `time` | time | minutes since 2025-02-01 00:30:00 | coordinate |

## OMI aerosol file (`opendap_variables OMAERUVd`, 15)

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/CloudFraction` | Cloud fraction | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/CloudOpticalDepth` | Cloud optical depth | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolAbsOpticalDepth354` | Aerosol absorption optical depth at 354 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolAbsOpticalDepth388` | Aerosol absorption optical depth at 388 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolAbsOpticalDepth500` | Aerosol absorption optical depth at 500 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolOpticalDepth354` | Aerosol optical depth at 354 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolOpticalDepth388` | Aerosol optical depth at 388 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolOpticalDepth500` | Aerosol optical depth at 500 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolSingleScattAlb354` | Aerosol single-scattering albedo at 354 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolSingleScattAlb388` | Aerosol single-scattering albedo at 388 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/FinalAerosolSingleScattAlb500` | Aerosol single-scattering albedo at 500 nm | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/Data_Fields/UVAerosolIndex` | UV Aerosol Index | 1 | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/XDim` | longitude dimension |  | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS/GRIDS/Aerosol_NearUV_Grid/YDim` | latitude dimension |  | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `/HDFEOS_INFORMATION/StructMetadata_0` | HDF-EOS grid metadata |  | [Air §7](Variables-Air-Pollutants-and-Aerosols) |

## MODIS albedo (`appeears_layers MCD43A3.061`, 30)

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `Albedo_BSA_Band1` | Black-Sky Albedo for Band 1 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_Band2` | Black-Sky Albedo for Band 2 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_Band3` | Black-Sky Albedo for Band 3 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_Band4` | Black-Sky Albedo for Band 4 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_Band5` | Black-Sky Albedo for Band 5 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_Band6` | Black-Sky Albedo for Band 6 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_Band7` | Black-Sky Albedo for Band 6 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_nir` | Black-Sky Albedo for NIR broadband | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_shortwave` | Black-Sky Albedo for shortwave broadband | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_BSA_vis` | Black-Sky Albedo for VIS broadband | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_Band1` | White-Sky Albedo for Band 1 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_Band2` | White-Sky Albedo for Band2 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_Band3` | White-Sky Albedo for Band3 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_Band4` | White-Sky Albedo for Band4 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_Band5` | White-Sky Albedo for Band5 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_Band6` | White-Sky Albedo for Band6 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_Band7` | White-Sky Albedo for Band7 | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_nir` | White-Sky Albedo for NIR broadband | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_shortwave` | White-Sky Albedo for shortwave broadband | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `Albedo_WSA_vis` | White-Sky Albedo for VIS broadband | 1 (×0.001 stored) | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_Band1` | BRDF_Albedo_Band_Mandatory_Quality_Band1 | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_Band2` | BRDF_Albedo_Band_Mandatory_Quality_Band2 | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_Band3` | BRDF_Albedo_Band_Mandatory_Quality_Band3 | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_Band4` | BRDF_Albedo_Band_Mandatory_Quality_Band4 | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_Band5` | BRDF_Albedo_Band_Mandatory_Quality_Band5 | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_Band6` | BRDF_Albedo_Band_Mandatory_Quality_Band6 | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_Band7` | BRDF_Albedo_Band_Mandatory_Quality_Band7 | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_nir` | BRDF_Albedo_Band_Mandatory_Quality_nir | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_shortwave` | BRDF_Albedo_Band_Mandatory_Quality_shortwave | flag | [Water §5](Variables-Water-Land-Ocean) |
| `BRDF_Albedo_Band_Mandatory_Quality_vis` | BRDF_Albedo_Band_Mandatory_Quality_vis | flag | [Water §5](Variables-Water-Land-Ocean) |

## SWOT Hydrocron fields (`hydrocron_fields`, 277)

Id = `feature: field`; the second column is the field group explained on the topic page.

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `reach: reach_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: time_tai` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: time_str` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_lat` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_lon` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: river_name` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: wse` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: wse_u` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: wse_r_u` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: wse_c` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: wse_c_u` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: slope` | water surface slope |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: slope_u` | water surface slope |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: slope_r_u` | water surface slope |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: slope2` | water surface slope |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: slope2_u` | water surface slope |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: slope2_r_u` | water surface slope |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: width` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: width_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: width_c` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: width_c_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: area_total` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: area_tot_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: area_detct` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: area_det_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: area_wse` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: d_x_area` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: d_x_area_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: layovr_val` | other |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: node_dist` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: loc_offset` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: xtrk_dist` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_c` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_c_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_csf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_c_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gc` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gc_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gcsf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gc_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_m` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_m_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_msf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_m_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gm` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gm_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gmsf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gm_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_b` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_b_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_bsf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_b_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gb` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gb_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gbsf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gb_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_h` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_h_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_hsf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_h_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gh` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gh_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_ghsf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gh_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_o` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_o_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_osf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_o_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_go` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_go_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gosf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_go_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_s` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_s_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_ssf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_s_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gs` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gs_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gssf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gs_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_i` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_i_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_isf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_i_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gi` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gi_u` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gisf` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gi_q` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_q_b` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dschg_gq_b` | discharge (L2 algorithms) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: reach_q` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: reach_q_b` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dark_frac` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: ice_clim_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: ice_dyn_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: partial_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: n_good_nod` | other |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: obs_frac_n` | other |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: xovr_cal_q` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: geoid_hght` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: geoid_slop` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: solid_tide` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: load_tidef` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: load_tideg` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: pole_tide` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: dry_trop_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: wet_trop_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: iono_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: xovr_cal_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: n_reach_up` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: n_reach_dn` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: rch_id_up` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: rch_id_dn` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_wse` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_wse_var` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_width` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_wid_var` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_n_nodes` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_dist_out` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_length` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_maf` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_dam_id` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_n_ch_max` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_n_ch_mod` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: p_low_slp` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: cycle_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: pass_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: continent_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: range_start_time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: range_end_time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: crid` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: geometry` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: sword_version` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: collection_shortname` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: collection_version` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: granuleUR` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `reach: ingest_time` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: reach_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: node_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: time_tai` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: time_str` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: lat` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: lon` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: lat_u` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: lon_u` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: river_name` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: wse` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: wse_u` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: wse_r_u` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: wse_sm` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: wse_sm_u` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: wse_sm_q` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: wse_sm_q_b` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: width` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: width_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: area_total` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: area_tot_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: area_detct` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: area_det_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: area_wse` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: layovr_val` | other |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: node_dist` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: xtrk_dist` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: flow_angle` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: node_q` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: node_q_b` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: dark_frac` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: ice_clim_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: ice_dyn_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: n_good_pix` | other |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: xovr_cal_q` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: rdr_sig0` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: rdr_sig0_u` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: rdr_pol` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: geoid_hght` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: solid_tide` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: load_tidef` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: load_tideg` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: pole_tide` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: dry_trop_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: wet_trop_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: iono_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: xovr_cal_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_wse` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_wse_var` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_width` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_wid_var` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_dist_out` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_length` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_dam_id` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_n_ch_max` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: p_n_ch_mod` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: cycle_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: pass_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: continent_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: range_start_time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: range_end_time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: crid` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: geometry` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: sword_version` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: collection_shortname` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: collection_version` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: granuleUR` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `node: ingest_time` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: lake_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: reach_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: obs_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: overlap` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: n_overlap` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: time_tai` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: time_str` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: wse` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: wse_u` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: wse_r_u` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: wse_std` | water surface elevation |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: area_total` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: area_tot_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: area_detct` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: area_det_u` | width / area |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: layovr_val` | other |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: xtrk_dist` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ds1_l` | lake storage change |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ds1_l_u` | lake storage change |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ds1_q` | lake storage change |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ds1_q_u` | lake storage change |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ds2_l` | lake storage change |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ds2_l_u` | lake storage change |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ds2_q` | lake storage change |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ds2_q_u` | lake storage change |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: qual_f_b` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: quality_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: dark_frac` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ice_clim_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ice_dyn_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: partial_f` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: xovr_cal_q` | quality |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: geoid_hght` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: solid_tide` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: load_tidef` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: load_tideg` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: pole_tide` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: dry_trop_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: wet_trop_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: iono_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: xovr_cal_c` | correction |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: lake_name` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: p_res_id` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: p_lon` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: p_lat` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: p_ref_wse` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: p_ref_area` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: p_date_t0` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: p_ds_t0` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: p_storage` | prior database (SWORD/PLD) |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: cycle_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: pass_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: continent_id` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: range_start_time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: range_end_time` | identity / time |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: crid` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: geometry` | geometry |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: PLD_version` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: collection_shortname` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: collection_version` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: granuleUR` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `lake: ingest_time` | provenance |  | [Water §3](Variables-Water-Land-Ocean) |
| `sos discharge: sos_consensus_q` | discharge (L4 SoS) |  | [Water §3](Variables-Water-Land-Ocean) |
| `sos discharge: sos_hivdi_q` | discharge (L4 SoS) |  | [Water §3](Variables-Water-Land-Ocean) |
| `sos discharge: sos_metroman_q` | discharge (L4 SoS) |  | [Water §3](Variables-Water-Land-Ocean) |
| `sos discharge: sos_momma_q` | discharge (L4 SoS) |  | [Water §3](Variables-Water-Land-Ocean) |
| `sos discharge: sos_sad_q` | discharge (L4 SoS) |  | [Water §3](Variables-Water-Land-Ocean) |
| `sos discharge: sos_sic4dvar_q` | discharge (L4 SoS) |  | [Water §3](Variables-Water-Land-Ocean) |
| `sos discharge: sos_lakeflow_q` | discharge (L4 SoS) |  | [Water §3](Variables-Water-Land-Ocean) |
| `sos discharge: swot_discharge_reanalysis` | discharge (L4 SoS) |  | [Water §3](Variables-Water-Land-Ocean) |

## NASA POWER (`power_parameters`, 1388)

Suffixes `_00`…`_23`, `_MAX`, `_SD`, … are explained in [Weather §3](Variables-Weather-Clouds-Radiation).

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `AIRMASS` | Air Mass | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_00` | Air Mass at 00 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_01` | Air Mass at 01 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_02` | Air Mass at 02 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_03` | Air Mass at 03 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_04` | Air Mass at 04 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_05` | Air Mass at 05 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_06` | Air Mass at 06 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_07` | Air Mass at 07 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_08` | Air Mass at 08 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_09` | Air Mass at 09 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_10` | Air Mass at 10 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_11` | Air Mass at 11 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_12` | Air Mass at 12 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_13` | Air Mass at 13 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_14` | Air Mass at 14 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_15` | Air Mass at 15 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_16` | Air Mass at 16 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_17` | Air Mass at 17 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_18` | Air Mass at 18 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_19` | Air Mass at 19 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_20` | Air Mass at 20 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_21` | Air Mass at 21 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_22` | Air Mass at 22 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_23` | Air Mass at 23 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AIRMASS_HR` | Air Mass (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_KT` | All Sky Insolation Clearness Index | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_KT_MAX` | All Sky Insolation Clearness Index Maximum | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_KT_MIN` | All Sky Insolation Clearness Index Minimum | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_KT_SD` | All Sky Insolation Clearness Index Standard Deviation | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_NKT` | All Sky Normalized Insolation Clearness Index | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN` | All Sky Surface Longwave Downward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_00` | All Sky Surface Longwave Downward Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_01` | All Sky Surface Longwave Downward Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_02` | All Sky Surface Longwave Downward Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_03` | All Sky Surface Longwave Downward Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_04` | All Sky Surface Longwave Downward Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_05` | All Sky Surface Longwave Downward Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_06` | All Sky Surface Longwave Downward Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_07` | All Sky Surface Longwave Downward Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_08` | All Sky Surface Longwave Downward Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_09` | All Sky Surface Longwave Downward Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_10` | All Sky Surface Longwave Downward Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_11` | All Sky Surface Longwave Downward Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_12` | All Sky Surface Longwave Downward Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_13` | All Sky Surface Longwave Downward Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_14` | All Sky Surface Longwave Downward Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_15` | All Sky Surface Longwave Downward Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_16` | All Sky Surface Longwave Downward Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_17` | All Sky Surface Longwave Downward Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_18` | All Sky Surface Longwave Downward Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_19` | All Sky Surface Longwave Downward Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_20` | All Sky Surface Longwave Downward Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_21` | All Sky Surface Longwave Downward Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_22` | All Sky Surface Longwave Downward Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_23` | All Sky Surface Longwave Downward Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_HR` | All Sky Surface Longwave Downward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_MAX` | All Sky Surface Longwave Downward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_MIN` | All Sky Surface Longwave Downward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_DWN_SD` | All Sky Surface Longwave Downward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP` | All Sky Surface Longwave Upward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_00` | All Sky Surface Longwave Upward Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_01` | All Sky Surface Longwave Upward Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_02` | All Sky Surface Longwave Upward Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_03` | All Sky Surface Longwave Upward Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_04` | All Sky Surface Longwave Upward Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_05` | All Sky Surface Longwave Upward Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_06` | All Sky Surface Longwave Upward Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_07` | All Sky Surface Longwave Upward Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_08` | All Sky Surface Longwave Upward Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_09` | All Sky Surface Longwave Upward Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_10` | All Sky Surface Longwave Upward Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_11` | All Sky Surface Longwave Upward Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_12` | All Sky Surface Longwave Upward Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_13` | All Sky Surface Longwave Upward Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_14` | All Sky Surface Longwave Upward Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_15` | All Sky Surface Longwave Upward Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_16` | All Sky Surface Longwave Upward Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_17` | All Sky Surface Longwave Upward Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_18` | All Sky Surface Longwave Upward Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_19` | All Sky Surface Longwave Upward Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_20` | All Sky Surface Longwave Upward Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_21` | All Sky Surface Longwave Upward Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_22` | All Sky Surface Longwave Upward Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_23` | All Sky Surface Longwave Upward Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_HR` | All Sky Surface Longwave Upward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_MAX` | All Sky Surface Longwave Upward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_MIN` | All Sky Surface Longwave Upward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_LW_UP_SD` | All Sky Surface Longwave Upward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF` | All Sky Surface Diffuse PAR | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_00` | All Sky Surface Diffuse PAR at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_01` | All Sky Surface Diffuse PAR at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_02` | All Sky Surface Diffuse PAR at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_03` | All Sky Surface Diffuse PAR at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_04` | All Sky Surface Diffuse PAR at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_05` | All Sky Surface Diffuse PAR at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_06` | All Sky Surface Diffuse PAR at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_07` | All Sky Surface Diffuse PAR at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_08` | All Sky Surface Diffuse PAR at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_09` | All Sky Surface Diffuse PAR at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_10` | All Sky Surface Diffuse PAR at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_11` | All Sky Surface Diffuse PAR at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_12` | All Sky Surface Diffuse PAR at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_13` | All Sky Surface Diffuse PAR at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_14` | All Sky Surface Diffuse PAR at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_15` | All Sky Surface Diffuse PAR at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_16` | All Sky Surface Diffuse PAR at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_17` | All Sky Surface Diffuse PAR at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_18` | All Sky Surface Diffuse PAR at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_19` | All Sky Surface Diffuse PAR at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_20` | All Sky Surface Diffuse PAR at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_21` | All Sky Surface Diffuse PAR at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_22` | All Sky Surface Diffuse PAR at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_23` | All Sky Surface Diffuse PAR at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_HR` | All Sky Surface Diffuse PAR (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_MAX` | All Sky Surface Diffuse PAR Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_MIN` | All Sky Surface Diffuse PAR Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIFF_SD` | All Sky Surface Diffuse PAR Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH` | All Sky Surface Direct Horizontal PAR | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_00` | All Sky Surface Direct Horizontal PAR at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_01` | All Sky Surface Direct Horizontal PAR at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_02` | All Sky Surface Direct Horizontal PAR at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_03` | All Sky Surface Direct Horizontal PAR at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_04` | All Sky Surface Direct Horizontal PAR at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_05` | All Sky Surface Direct Horizontal PAR at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_06` | All Sky Surface Direct Horizontal PAR at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_07` | All Sky Surface Direct Horizontal PAR at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_08` | All Sky Surface Direct Horizontal PAR at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_09` | All Sky Surface Direct Horizontal PAR at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_10` | All Sky Surface Direct Horizontal PAR at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_11` | All Sky Surface Direct Horizontal PAR at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_12` | All Sky Surface Direct Horizontal PAR at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_13` | All Sky Surface Direct Horizontal PAR at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_14` | All Sky Surface Direct Horizontal PAR at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_15` | All Sky Surface Direct Horizontal PAR at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_16` | All Sky Surface Direct Horizontal PAR at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_17` | All Sky Surface Direct Horizontal PAR at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_18` | All Sky Surface Direct Horizontal PAR at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_19` | All Sky Surface Direct Horizontal PAR at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_20` | All Sky Surface Direct Horizontal PAR at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_21` | All Sky Surface Direct Horizontal PAR at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_22` | All Sky Surface Direct Horizontal PAR at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_23` | All Sky Surface Direct Horizontal PAR at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_HR` | All Sky Surface Direct Horizontal PAR (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_MAX` | All Sky Surface Direct Horizontal PAR Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_MIN` | All Sky Surface Direct Horizontal PAR Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_DIRH_SD` | All Sky Surface Direct Horizontal PAR Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT` | All Sky Surface Total PAR | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_00` | All Sky Surface Total PAR at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_01` | All Sky Surface Total PAR at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_02` | All Sky Surface Total PAR at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_03` | All Sky Surface Total PAR at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_04` | All Sky Surface Total PAR at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_05` | All Sky Surface Total PAR at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_06` | All Sky Surface Total PAR at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_07` | All Sky Surface Total PAR at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_08` | All Sky Surface Total PAR at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_09` | All Sky Surface Total PAR at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_10` | All Sky Surface Total PAR at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_11` | All Sky Surface Total PAR at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_12` | All Sky Surface Total PAR at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_13` | All Sky Surface Total PAR at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_14` | All Sky Surface Total PAR at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_15` | All Sky Surface Total PAR at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_16` | All Sky Surface Total PAR at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_17` | All Sky Surface Total PAR at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_18` | All Sky Surface Total PAR at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_19` | All Sky Surface Total PAR at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_20` | All Sky Surface Total PAR at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_21` | All Sky Surface Total PAR at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_22` | All Sky Surface Total PAR at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_23` | All Sky Surface Total PAR at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_HR` | All Sky Surface Total PAR (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_MAX` | All Sky Surface Total PAR Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_MIN` | All Sky Surface Total PAR Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_PAR_TOT_SD` | All Sky Surface Total PAR Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF` | All Sky Surface Shortwave Diffuse Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_00` | All Sky Surface Shortwave Diffuse Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_01` | All Sky Surface Shortwave Diffuse Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_02` | All Sky Surface Shortwave Diffuse Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_03` | All Sky Surface Shortwave Diffuse Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_04` | All Sky Surface Shortwave Diffuse Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_05` | All Sky Surface Shortwave Diffuse Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_06` | All Sky Surface Shortwave Diffuse Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_07` | All Sky Surface Shortwave Diffuse Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_08` | All Sky Surface Shortwave Diffuse Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_09` | All Sky Surface Shortwave Diffuse Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_10` | All Sky Surface Shortwave Diffuse Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_11` | All Sky Surface Shortwave Diffuse Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_12` | All Sky Surface Shortwave Diffuse Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_13` | All Sky Surface Shortwave Diffuse Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_14` | All Sky Surface Shortwave Diffuse Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_15` | All Sky Surface Shortwave Diffuse Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_16` | All Sky Surface Shortwave Diffuse Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_17` | All Sky Surface Shortwave Diffuse Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_18` | All Sky Surface Shortwave Diffuse Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_19` | All Sky Surface Shortwave Diffuse Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_20` | All Sky Surface Shortwave Diffuse Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_21` | All Sky Surface Shortwave Diffuse Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_22` | All Sky Surface Shortwave Diffuse Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_23` | All Sky Surface Shortwave Diffuse Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_HR` | All Sky Surface Shortwave Diffuse Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_HR_MAX` | Climatological Maximum All Sky Surface Shortwave Diffuse Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_HR_MIN` | Climatological Minimum All Sky Surface Shortwave Diffuse Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_MAX` | All Sky Surface Shortwave Diffuse Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_MIN` | All Sky Surface Shortwave Diffuse Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIFF_SD` | All Sky Surface Shortwave Diffuse Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH` | All Sky Surface Shortwave Direct Horizontal Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_00` | All Sky Surface Shortwave Direct Horizontal Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_01` | All Sky Surface Shortwave Direct Horizontal Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_02` | All Sky Surface Shortwave Direct Horizontal Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_03` | All Sky Surface Shortwave Direct Horizontal Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_04` | All Sky Surface Shortwave Direct Horizontal Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_05` | All Sky Surface Shortwave Direct Horizontal Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_06` | All Sky Surface Shortwave Direct Horizontal Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_07` | All Sky Surface Shortwave Direct Horizontal Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_08` | All Sky Surface Shortwave Direct Horizontal Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_09` | All Sky Surface Shortwave Direct Horizontal Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_10` | All Sky Surface Shortwave Direct Horizontal Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_11` | All Sky Surface Shortwave Direct Horizontal Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_12` | All Sky Surface Shortwave Direct Horizontal Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_13` | All Sky Surface Shortwave Direct Horizontal Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_14` | All Sky Surface Shortwave Direct Horizontal Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_15` | All Sky Surface Shortwave Direct Horizontal Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_16` | All Sky Surface Shortwave Direct Horizontal Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_17` | All Sky Surface Shortwave Direct Horizontal Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_18` | All Sky Surface Shortwave Direct Horizontal Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_19` | All Sky Surface Shortwave Direct Horizontal Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_20` | All Sky Surface Shortwave Direct Horizontal Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_21` | All Sky Surface Shortwave Direct Horizontal Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_22` | All Sky Surface Shortwave Direct Horizontal Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_23` | All Sky Surface Shortwave Direct Horizontal Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_HR` | All Sky Surface Shortwave Direct Horizontal Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_MAX` | All Sky Surface Shortwave Direct Horizontal Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_MIN` | All Sky Surface Shortwave Direct Horizontal Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DIRH_SD` | All Sky Surface Shortwave Direct Horizontal Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI` | All Sky Surface Shortwave Downward Direct Normal Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_00` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_01` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_02` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_03` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_04` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_05` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_06` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_07` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_08` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_09` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_10` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_11` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_12` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_13` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_14` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_15` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_16` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_17` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_18` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_19` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_20` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_21` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_22` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_23` | All Sky Surface Shortwave Downward Direct Normal Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_HR` | All Sky Surface Shortwave Downward Direct Normal Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_HR_MAX` | Climatological Maximum All Sky Surface Shortwave Downward Direct Normal Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_HR_MIN` | Climatological Minimum All Sky Surface Shortwave Downward Direct Normal Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_MAX` | All Sky Surface Shortwave Downward Direct Normal Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_MIN` | All Sky Surface Shortwave Downward Direct Normal Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DNI_SD` | All Sky Surface Shortwave Downward Direct Normal Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN` | All Sky Surface Shortwave Downward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_00` | All Sky Surface Shortwave Downward Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_01` | All Sky Surface Shortwave Downward Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_02` | All Sky Surface Shortwave Downward Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_03` | All Sky Surface Shortwave Downward Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_04` | All Sky Surface Shortwave Downward Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_05` | All Sky Surface Shortwave Downward Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_06` | All Sky Surface Shortwave Downward Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_07` | All Sky Surface Shortwave Downward Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_08` | All Sky Surface Shortwave Downward Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_09` | All Sky Surface Shortwave Downward Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_10` | All Sky Surface Shortwave Downward Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_11` | All Sky Surface Shortwave Downward Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_12` | All Sky Surface Shortwave Downward Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_13` | All Sky Surface Shortwave Downward Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_14` | All Sky Surface Shortwave Downward Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_15` | All Sky Surface Shortwave Downward Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_16` | All Sky Surface Shortwave Downward Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_17` | All Sky Surface Shortwave Downward Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_18` | All Sky Surface Shortwave Downward Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_19` | All Sky Surface Shortwave Downward Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_20` | All Sky Surface Shortwave Downward Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_21` | All Sky Surface Shortwave Downward Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_22` | All Sky Surface Shortwave Downward Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_23` | All Sky Surface Shortwave Downward Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_HR` | All Sky Surface Shortwave Downward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_HR_MAX` | Climatological Maximum All Sky Surface Shortwave Downward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_HR_MIN` | Climatological Minimum All Sky Surface Shortwave Downward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_MAX` | All Sky Surface Shortwave Downward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_MIN` | All Sky Surface Shortwave Downward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_DWN_SD` | All Sky Surface Shortwave Downward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP` | All Sky Surface Shortwave Upward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_00` | All Sky Surface Shortwave Upward Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_01` | All Sky Surface Shortwave Upward Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_02` | All Sky Surface Shortwave Upward Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_03` | All Sky Surface Shortwave Upward Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_04` | All Sky Surface Shortwave Upward Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_05` | All Sky Surface Shortwave Upward Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_06` | All Sky Surface Shortwave Upward Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_07` | All Sky Surface Shortwave Upward Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_08` | All Sky Surface Shortwave Upward Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_09` | All Sky Surface Shortwave Upward Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_10` | All Sky Surface Shortwave Upward Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_11` | All Sky Surface Shortwave Upward Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_12` | All Sky Surface Shortwave Upward Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_13` | All Sky Surface Shortwave Upward Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_14` | All Sky Surface Shortwave Upward Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_15` | All Sky Surface Shortwave Upward Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_16` | All Sky Surface Shortwave Upward Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_17` | All Sky Surface Shortwave Upward Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_18` | All Sky Surface Shortwave Upward Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_19` | All Sky Surface Shortwave Upward Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_20` | All Sky Surface Shortwave Upward Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_21` | All Sky Surface Shortwave Upward Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_22` | All Sky Surface Shortwave Upward Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_23` | All Sky Surface Shortwave Upward Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_HR` | All Sky Surface Shortwave Upward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_MAX` | All Sky Surface Shortwave Upward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_MIN` | All Sky Surface Shortwave Upward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_SW_UP_SD` | All Sky Surface Shortwave Upward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA` | All Sky Surface UVA Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_00` | All Sky Surface UVA Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_01` | All Sky Surface UVA Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_02` | All Sky Surface UVA Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_03` | All Sky Surface UVA Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_04` | All Sky Surface UVA Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_05` | All Sky Surface UVA Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_06` | All Sky Surface UVA Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_07` | All Sky Surface UVA Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_08` | All Sky Surface UVA Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_09` | All Sky Surface UVA Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_10` | All Sky Surface UVA Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_11` | All Sky Surface UVA Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_12` | All Sky Surface UVA Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_13` | All Sky Surface UVA Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_14` | All Sky Surface UVA Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_15` | All Sky Surface UVA Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_16` | All Sky Surface UVA Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_17` | All Sky Surface UVA Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_18` | All Sky Surface UVA Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_19` | All Sky Surface UVA Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_20` | All Sky Surface UVA Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_21` | All Sky Surface UVA Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_22` | All Sky Surface UVA Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_23` | All Sky Surface UVA Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_HR` | All Sky Surface UVA Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_MAX` | All Sky Surface UVA Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_MIN` | All Sky Surface UVA Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVA_SD` | All Sky Surface UVA Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB` | All Sky Surface UVB Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_00` | All Sky Surface UVB Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_01` | All Sky Surface UVB Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_02` | All Sky Surface UVB Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_03` | All Sky Surface UVB Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_04` | All Sky Surface UVB Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_05` | All Sky Surface UVB Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_06` | All Sky Surface UVB Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_07` | All Sky Surface UVB Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_08` | All Sky Surface UVB Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_09` | All Sky Surface UVB Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_10` | All Sky Surface UVB Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_11` | All Sky Surface UVB Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_12` | All Sky Surface UVB Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_13` | All Sky Surface UVB Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_14` | All Sky Surface UVB Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_15` | All Sky Surface UVB Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_16` | All Sky Surface UVB Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_17` | All Sky Surface UVB Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_18` | All Sky Surface UVB Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_19` | All Sky Surface UVB Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_20` | All Sky Surface UVB Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_21` | All Sky Surface UVB Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_22` | All Sky Surface UVB Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_23` | All Sky Surface UVB Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_HR` | All Sky Surface UVB Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_MAX` | All Sky Surface UVB Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_MIN` | All Sky Surface UVB Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UVB_SD` | All Sky Surface UVB Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX` | All Sky Surface UV Index | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_00` | All Sky Surface UV Index at 00 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_01` | All Sky Surface UV Index at 01 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_02` | All Sky Surface UV Index at 02 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_03` | All Sky Surface UV Index at 03 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_04` | All Sky Surface UV Index at 04 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_05` | All Sky Surface UV Index at 05 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_06` | All Sky Surface UV Index at 06 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_07` | All Sky Surface UV Index at 07 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_08` | All Sky Surface UV Index at 08 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_09` | All Sky Surface UV Index at 09 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_10` | All Sky Surface UV Index at 10 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_11` | All Sky Surface UV Index at 11 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_12` | All Sky Surface UV Index at 12 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_13` | All Sky Surface UV Index at 13 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_14` | All Sky Surface UV Index at 14 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_15` | All Sky Surface UV Index at 15 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_16` | All Sky Surface UV Index at 16 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_17` | All Sky Surface UV Index at 17 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_18` | All Sky Surface UV Index at 18 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_19` | All Sky Surface UV Index at 19 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_20` | All Sky Surface UV Index at 20 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_21` | All Sky Surface UV Index at 21 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_22` | All Sky Surface UV Index at 22 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_23` | All Sky Surface UV Index at 23 Hour | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_HR` | All Sky Surface UV Index (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_MAX` | All Sky Surface UV Index Maximum | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_MIN` | All Sky Surface UV Index Minimum | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SFC_UV_INDEX_SD` | All Sky Surface UV Index Standard Deviation | W m-2 x 40 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB` | All Sky Surface Albedo | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_00` | All Sky Surface Albedo at 00 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_01` | All Sky Surface Albedo at 01 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_02` | All Sky Surface Albedo at 02 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_03` | All Sky Surface Albedo at 03 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_04` | All Sky Surface Albedo at 04 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_05` | All Sky Surface Albedo at 05 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_06` | All Sky Surface Albedo at 06 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_07` | All Sky Surface Albedo at 07 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_08` | All Sky Surface Albedo at 08 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_09` | All Sky Surface Albedo at 09 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_10` | All Sky Surface Albedo at 10 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_11` | All Sky Surface Albedo at 11 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_12` | All Sky Surface Albedo at 12 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_13` | All Sky Surface Albedo at 13 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_14` | All Sky Surface Albedo at 14 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_15` | All Sky Surface Albedo at 15 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_16` | All Sky Surface Albedo at 16 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_17` | All Sky Surface Albedo at 17 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_18` | All Sky Surface Albedo at 18 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_19` | All Sky Surface Albedo at 19 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_20` | All Sky Surface Albedo at 20 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_21` | All Sky Surface Albedo at 21 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_22` | All Sky Surface Albedo at 22 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_23` | All Sky Surface Albedo at 23 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `ALLSKY_SRF_ALB_HR` | All Sky Surface Albedo (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `AOD_55` | Aerosol Optical Depth 55 | dimensionless | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `AOD_55_ADJ` | Adjusted Aerosol Optical Depth 55 | dimensionless | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `AOD_84` | Aerosol Optical Depth 84 | dimensionless | [Air §7](Variables-Air-Pollutants-and-Aerosols) |
| `CDD0` | Cooling Degree Days Above 0 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CDD10` | Cooling Degree Days Above 10 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CDD18_3` | Cooling Degree Days Above 18.3 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT` | Cloud Amount | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_00` | Cloud Amount at 00 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_01` | Cloud Amount at 01 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_02` | Cloud Amount at 02 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_03` | Cloud Amount at 03 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_04` | Cloud Amount at 04 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_05` | Cloud Amount at 05 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_06` | Cloud Amount at 06 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_07` | Cloud Amount at 07 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_08` | Cloud Amount at 08 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_09` | Cloud Amount at 09 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_10` | Cloud Amount at 10 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_11` | Cloud Amount at 11 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_12` | Cloud Amount at 12 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_13` | Cloud Amount at 13 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_14` | Cloud Amount at 14 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_15` | Cloud Amount at 15 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_16` | Cloud Amount at 16 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_17` | Cloud Amount at 17 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_18` | Cloud Amount at 18 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_19` | Cloud Amount at 19 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_20` | Cloud Amount at 20 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_21` | Cloud Amount at 21 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_22` | Cloud Amount at 22 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_23` | Cloud Amount at 23 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_DAY` | Cloud Amount at Daytime | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_HR` | Cloud Amount (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_AMT_NIGHT` | Cloud Amount at Nighttime | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD` | Cloud Optical Visible Depth | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_00` | Cloud Optical Visible Depth at 00 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_01` | Cloud Optical Visible Depth at 01 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_02` | Cloud Optical Visible Depth at 02 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_03` | Cloud Optical Visible Depth at 03 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_04` | Cloud Optical Visible Depth at 04 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_05` | Cloud Optical Visible Depth at 05 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_06` | Cloud Optical Visible Depth at 06 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_07` | Cloud Optical Visible Depth at 07 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_08` | Cloud Optical Visible Depth at 08 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_09` | Cloud Optical Visible Depth at 09 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_10` | Cloud Optical Visible Depth at 10 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_11` | Cloud Optical Visible Depth at 11 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_12` | Cloud Optical Visible Depth at 12 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_13` | Cloud Optical Visible Depth at 13 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_14` | Cloud Optical Visible Depth at 14 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_15` | Cloud Optical Visible Depth at 15 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_16` | Cloud Optical Visible Depth at 16 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_17` | Cloud Optical Visible Depth at 17 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_18` | Cloud Optical Visible Depth at 18 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_19` | Cloud Optical Visible Depth at 19 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_20` | Cloud Optical Visible Depth at 20 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_21` | Cloud Optical Visible Depth at 21 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_22` | Cloud Optical Visible Depth at 22 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_23` | Cloud Optical Visible Depth at 23 Hour | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLOUD_OD_HR` | Cloud Optical Visible Depth (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_DAYS` | Clear Sky Days | Days | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_KT` | Clear Sky Insolation Clearness Index | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_KT_MAX` | Clear Sky Insolation Clearness Index Maximum | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_KT_MIN` | Clear Sky Insolation Clearness Index Minimum | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_KT_SD` | Clear Sky Insolation Clearness Index Standard Deviation | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_NKT` | Clear Sky Normalized Insolation Clearness Index | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN` | Clear Sky Surface Longwave Downward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_00` | Clear Sky Surface Longwave Downward Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_01` | Clear Sky Surface Longwave Downward Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_02` | Clear Sky Surface Longwave Downward Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_03` | Clear Sky Surface Longwave Downward Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_04` | Clear Sky Surface Longwave Downward Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_05` | Clear Sky Surface Longwave Downward Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_06` | Clear Sky Surface Longwave Downward Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_07` | Clear Sky Surface Longwave Downward Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_08` | Clear Sky Surface Longwave Downward Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_09` | Clear Sky Surface Longwave Downward Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_10` | Clear Sky Surface Longwave Downward Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_11` | Clear Sky Surface Longwave Downward Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_12` | Clear Sky Surface Longwave Downward Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_13` | Clear Sky Surface Longwave Downward Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_14` | Clear Sky Surface Longwave Downward Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_15` | Clear Sky Surface Longwave Downward Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_16` | Clear Sky Surface Longwave Downward Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_17` | Clear Sky Surface Longwave Downward Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_18` | Clear Sky Surface Longwave Downward Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_19` | Clear Sky Surface Longwave Downward Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_20` | Clear Sky Surface Longwave Downward Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_21` | Clear Sky Surface Longwave Downward Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_22` | Clear Sky Surface Longwave Downward Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_23` | Clear Sky Surface Longwave Downward Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_HR` | Clear Sky Surface Longwave Downward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_MAX` | Clear Sky Surface Longwave Downward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_MIN` | Clear Sky Surface Longwave Downward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_DWN_SD` | Clear Sky Surface Longwave Downward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP` | Clear Sky Surface Longwave Upward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_00` | Clear Sky Surface Longwave Upward Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_01` | Clear Sky Surface Longwave Upward Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_02` | Clear Sky Surface Longwave Upward Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_03` | Clear Sky Surface Longwave Upward Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_04` | Clear Sky Surface Longwave Upward Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_05` | Clear Sky Surface Longwave Upward Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_06` | Clear Sky Surface Longwave Upward Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_07` | Clear Sky Surface Longwave Upward Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_08` | Clear Sky Surface Longwave Upward Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_09` | Clear Sky Surface Longwave Upward Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_10` | Clear Sky Surface Longwave Upward Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_11` | Clear Sky Surface Longwave Upward Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_12` | Clear Sky Surface Longwave Upward Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_13` | Clear Sky Surface Longwave Upward Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_14` | Clear Sky Surface Longwave Upward Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_15` | Clear Sky Surface Longwave Upward Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_16` | Clear Sky Surface Longwave Upward Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_17` | Clear Sky Surface Longwave Upward Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_18` | Clear Sky Surface Longwave Upward Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_19` | Clear Sky Surface Longwave Upward Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_20` | Clear Sky Surface Longwave Upward Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_21` | Clear Sky Surface Longwave Upward Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_22` | Clear Sky Surface Longwave Upward Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_23` | Clear Sky Surface Longwave Upward Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_HR` | Clear Sky Surface Longwave Upward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_MAX` | Clear Sky Surface Longwave Upward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_MIN` | Clear Sky Surface Longwave Upward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_LW_UP_SD` | Clear Sky Surface Longwave Upward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF` | Clear Sky Surface Diffuse PAR | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_00` | Clear Sky Surface Diffuse PAR at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_01` | Clear Sky Surface Diffuse PAR at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_02` | Clear Sky Surface Diffuse PAR at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_03` | Clear Sky Surface Diffuse PAR at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_04` | Clear Sky Surface Diffuse PAR at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_05` | Clear Sky Surface Diffuse PAR at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_06` | Clear Sky Surface Diffuse PAR at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_07` | Clear Sky Surface Diffuse PAR at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_08` | Clear Sky Surface Diffuse PAR at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_09` | Clear Sky Surface Diffuse PAR at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_10` | Clear Sky Surface Diffuse PAR at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_11` | Clear Sky Surface Diffuse PAR at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_12` | Clear Sky Surface Diffuse PAR at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_13` | Clear Sky Surface Diffuse PAR at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_14` | Clear Sky Surface Diffuse PAR at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_15` | Clear Sky Surface Diffuse PAR at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_16` | Clear Sky Surface Diffuse PAR at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_17` | Clear Sky Surface Diffuse PAR at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_18` | Clear Sky Surface Diffuse PAR at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_19` | Clear Sky Surface Diffuse PAR at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_20` | Clear Sky Surface Diffuse PAR at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_21` | Clear Sky Surface Diffuse PAR at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_22` | Clear Sky Surface Diffuse PAR at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_23` | Clear Sky Surface Diffuse PAR at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_HR` | Clear Sky Surface Diffuse PAR (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_MAX` | Clear Sky Surface Diffuse PAR Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_MIN` | Clear Sky Surface Diffuse PAR Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIFF_SD` | Clear Sky Surface Diffuse PAR Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH` | Clear Sky Surface Direct Horizontal PAR | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_00` | Clear Sky Surface Direct Horizontal PAR at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_01` | Clear Sky Surface Direct Horizontal PAR at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_02` | Clear Sky Surface Direct Horizontal PAR at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_03` | Clear Sky Surface Direct Horizontal PAR at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_04` | Clear Sky Surface Direct Horizontal PAR at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_05` | Clear Sky Surface Direct Horizontal PAR at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_06` | Clear Sky Surface Direct Horizontal PAR at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_07` | Clear Sky Surface Direct Horizontal PAR at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_08` | Clear Sky Surface Direct Horizontal PAR at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_09` | Clear Sky Surface Direct Horizontal PAR at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_10` | Clear Sky Surface Direct Horizontal PAR at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_11` | Clear Sky Surface Direct Horizontal PAR at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_12` | Clear Sky Surface Direct Horizontal PAR at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_13` | Clear Sky Surface Direct Horizontal PAR at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_14` | Clear Sky Surface Direct Horizontal PAR at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_15` | Clear Sky Surface Direct Horizontal PAR at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_16` | Clear Sky Surface Direct Horizontal PAR at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_17` | Clear Sky Surface Direct Horizontal PAR at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_18` | Clear Sky Surface Direct Horizontal PAR at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_19` | Clear Sky Surface Direct Horizontal PAR at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_20` | Clear Sky Surface Direct Horizontal PAR at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_21` | Clear Sky Surface Direct Horizontal PAR at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_22` | Clear Sky Surface Direct Horizontal PAR at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_23` | Clear Sky Surface Direct Horizontal PAR at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_HR` | Clear Sky Surface Direct Horizontal PAR (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_MAX` | Clear Sky Surface Direct Horizontal PAR Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_MIN` | Clear Sky Surface Direct Horizontal PAR Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_DIRH_SD` | Clear Sky Surface Direct Horizontal PAR Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT` | Clear Sky Surface Total PAR | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_00` | Clear Sky Surface Total PAR at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_01` | Clear Sky Surface Total PAR at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_02` | Clear Sky Surface Total PAR at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_03` | Clear Sky Surface Total PAR at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_04` | Clear Sky Surface Total PAR at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_05` | Clear Sky Surface Total PAR at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_06` | Clear Sky Surface Total PAR at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_07` | Clear Sky Surface Total PAR at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_08` | Clear Sky Surface Total PAR at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_09` | Clear Sky Surface Total PAR at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_10` | Clear Sky Surface Total PAR at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_11` | Clear Sky Surface Total PAR at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_12` | Clear Sky Surface Total PAR at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_13` | Clear Sky Surface Total PAR at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_14` | Clear Sky Surface Total PAR at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_15` | Clear Sky Surface Total PAR at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_16` | Clear Sky Surface Total PAR at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_17` | Clear Sky Surface Total PAR at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_18` | Clear Sky Surface Total PAR at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_19` | Clear Sky Surface Total PAR at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_20` | Clear Sky Surface Total PAR at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_21` | Clear Sky Surface Total PAR at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_22` | Clear Sky Surface Total PAR at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_23` | Clear Sky Surface Total PAR at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_HR` | Clear Sky Surface Total PAR (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_MAX` | Clear Sky Surface Total PAR Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_MIN` | Clear Sky Surface Total PAR Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_PAR_TOT_SD` | Clear Sky Surface Total PAR Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF` | Clear Sky Surface Shortwave Downward Diffuse Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_00` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_01` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_02` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_03` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_04` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_05` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_06` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_07` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_08` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_09` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_10` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_11` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_12` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_13` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_14` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_15` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_16` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_17` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_18` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_19` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_20` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_21` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_22` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_23` | Clear Sky Surface Shortwave Downward Diffuse Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_HR` | Clear Sky Surface Shortwave Downward Diffuse Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_MAX` | Clear Sky Surface Shortwave Downward Diffuse Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_MIN` | Clear Sky Surface Shortwave Downward Diffuse Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIFF_SD` | Clear Sky Surface Shortwave Downward Diffuse Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH` | Clear Sky Surface Shortwave Direct Horizontal Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_00` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_01` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_02` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_03` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_04` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_05` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_06` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_07` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_08` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_09` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_10` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_11` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_12` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_13` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_14` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_15` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_16` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_17` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_18` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_19` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_20` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_21` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_22` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_23` | Clear Sky Surface Shortwave Direct Horizontal Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_HR` | Clear Sky Surface Shortwave Direct Horizontal Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_MAX` | Clear Sky Surface Shortwave Direct Horizontal Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_MIN` | Clear Sky Surface Shortwave Direct Horizontal Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DIRH_SD` | Clear Sky Surface Shortwave Direct Horizontal Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_00` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_01` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_02` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_03` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_04` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_05` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_06` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_07` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_08` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_09` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_10` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_11` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_12` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_13` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_14` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_15` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_16` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_17` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_18` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_19` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_20` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_21` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_22` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_23` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_HR` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_MAX` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_MIN` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DNI_SD` | Clear Sky Surface Shortwave Downward Direct Normal Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN` | Clear Sky Surface Shortwave Downward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_00` | Clear Sky Surface Shortwave Downward Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_01` | Clear Sky Surface Shortwave Downward Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_02` | Clear Sky Surface Shortwave Downward Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_03` | Clear Sky Surface Shortwave Downward Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_04` | Clear Sky Surface Shortwave Downward Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_05` | Clear Sky Surface Shortwave Downward Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_06` | Clear Sky Surface Shortwave Downward Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_07` | Clear Sky Surface Shortwave Downward Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_08` | Clear Sky Surface Shortwave Downward Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_09` | Clear Sky Surface Shortwave Downward Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_10` | Clear Sky Surface Shortwave Downward Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_11` | Clear Sky Surface Shortwave Downward Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_12` | Clear Sky Surface Shortwave Downward Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_13` | Clear Sky Surface Shortwave Downward Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_14` | Clear Sky Surface Shortwave Downward Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_15` | Clear Sky Surface Shortwave Downward Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_16` | Clear Sky Surface Shortwave Downward Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_17` | Clear Sky Surface Shortwave Downward Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_18` | Clear Sky Surface Shortwave Downward Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_19` | Clear Sky Surface Shortwave Downward Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_20` | Clear Sky Surface Shortwave Downward Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_21` | Clear Sky Surface Shortwave Downward Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_22` | Clear Sky Surface Shortwave Downward Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_23` | Clear Sky Surface Shortwave Downward Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_HR` | Clear Sky Surface Shortwave Downward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_MAX` | Clear Sky Surface Shortwave Downward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_MIN` | Clear Sky Surface Shortwave Downward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_DWN_SD` | Clear Sky Surface Shortwave Downward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP` | Clear Sky Surface Shortwave Upward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_00` | Clear Sky Surface Shortwave Upward Irradiance at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_01` | Clear Sky Surface Shortwave Upward Irradiance at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_02` | Clear Sky Surface Shortwave Upward Irradiance at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_03` | Clear Sky Surface Shortwave Upward Irradiance at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_04` | Clear Sky Surface Shortwave Upward Irradiance at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_05` | Clear Sky Surface Shortwave Upward Irradiance at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_06` | Clear Sky Surface Shortwave Upward Irradiance at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_07` | Clear Sky Surface Shortwave Upward Irradiance at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_08` | Clear Sky Surface Shortwave Upward Irradiance at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_09` | Clear Sky Surface Shortwave Upward Irradiance at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_10` | Clear Sky Surface Shortwave Upward Irradiance at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_11` | Clear Sky Surface Shortwave Upward Irradiance at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_12` | Clear Sky Surface Shortwave Upward Irradiance at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_13` | Clear Sky Surface Shortwave Upward Irradiance at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_14` | Clear Sky Surface Shortwave Upward Irradiance at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_15` | Clear Sky Surface Shortwave Upward Irradiance at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_16` | Clear Sky Surface Shortwave Upward Irradiance at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_17` | Clear Sky Surface Shortwave Upward Irradiance at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_18` | Clear Sky Surface Shortwave Upward Irradiance at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_19` | Clear Sky Surface Shortwave Upward Irradiance at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_20` | Clear Sky Surface Shortwave Upward Irradiance at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_21` | Clear Sky Surface Shortwave Upward Irradiance at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_22` | Clear Sky Surface Shortwave Upward Irradiance at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_23` | Clear Sky Surface Shortwave Upward Irradiance at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_HR` | Clear Sky Surface Shortwave Upward Irradiance (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_MAX` | Clear Sky Surface Shortwave Upward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_MIN` | Clear Sky Surface Shortwave Upward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SFC_SW_UP_SD` | Clear Sky Surface Shortwave Upward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `CLRSKY_SRF_ALB` | Clear Sky Surface Albedo | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `DISPH` | Zero Plane Displacement Height | m | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND` | Evaporation Land | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_00` | Evaporation Land at 00 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_01` | Evaporation Land at 01 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_02` | Evaporation Land at 02 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_03` | Evaporation Land at 03 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_04` | Evaporation Land at 04 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_05` | Evaporation Land at 05 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_06` | Evaporation Land at 06 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_07` | Evaporation Land at 07 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_08` | Evaporation Land at 08 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_09` | Evaporation Land at 09 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_10` | Evaporation Land at 10 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_11` | Evaporation Land at 11 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_12` | Evaporation Land at 12 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_13` | Evaporation Land at 13 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_14` | Evaporation Land at 14 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_15` | Evaporation Land at 15 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_16` | Evaporation Land at 16 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_17` | Evaporation Land at 17 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_18` | Evaporation Land at 18 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_19` | Evaporation Land at 19 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_20` | Evaporation Land at 20 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_21` | Evaporation Land at 21 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_22` | Evaporation Land at 22 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_23` | Evaporation Land at 23 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVLAND_HR` | Evaporation Land (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS` | Evapotranspiration Energy Flux | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_00` | Evapotranspiration Energy Flux at 00 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_01` | Evapotranspiration Energy Flux at 01 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_02` | Evapotranspiration Energy Flux at 02 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_03` | Evapotranspiration Energy Flux at 03 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_04` | Evapotranspiration Energy Flux at 04 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_05` | Evapotranspiration Energy Flux at 05 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_06` | Evapotranspiration Energy Flux at 06 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_07` | Evapotranspiration Energy Flux at 07 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_08` | Evapotranspiration Energy Flux at 08 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_09` | Evapotranspiration Energy Flux at 09 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_10` | Evapotranspiration Energy Flux at 10 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_11` | Evapotranspiration Energy Flux at 11 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_12` | Evapotranspiration Energy Flux at 12 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_13` | Evapotranspiration Energy Flux at 13 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_14` | Evapotranspiration Energy Flux at 14 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_15` | Evapotranspiration Energy Flux at 15 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_16` | Evapotranspiration Energy Flux at 16 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_17` | Evapotranspiration Energy Flux at 17 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_18` | Evapotranspiration Energy Flux at 18 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_19` | Evapotranspiration Energy Flux at 19 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_20` | Evapotranspiration Energy Flux at 20 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_21` | Evapotranspiration Energy Flux at 21 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_22` | Evapotranspiration Energy Flux at 22 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_23` | Evapotranspiration Energy Flux at 23 Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `EVPTRNS_HR` | Evapotranspiration Energy Flux (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `FROST_DAYS` | Frost Days | Days | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `FRSEAICE` | Ice Covered Fraction | 1 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `FRSNO` | Land Snowcover Fraction | 1 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `GDD10` | Growing Degree Days Above 10 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `GDD13_3` | Growing Degree Days Above 13.3 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `GDD15_6` | Growing Degree Days Above 15.6 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `GDD4_4` | Growing Degree Days Above 4.4 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `GDD7_2` | Growing Degree Days Above 7.2 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `GWETPROF` | Profile Soil Moisture | 1 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `GWETROOT` | Root Zone Soil Wetness | 1 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `GWETTOP` | Surface Soil Wetness | 1 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `HDD0` | Heating Degree Days Below 0 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `HDD10` | Heating Degree Days Below 10 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `HDD18_3` | Heating Degree Days Below 18.3 C | degree-day-c | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `IMERG_PRECTOT` | Total Precipitation | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `LWLAND` | Downward Longwave Flux Land | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `MIDDAY_INSOL` | Midday Insolation Incident | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `MIDDAY_INSOL_MAX` | Midday Insolation Incident Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `MIDDAY_INSOL_MIN` | Midday Insolation Incident Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `MIDDAY_INSOL_SD` | Midday Insolation Incident Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PBLTOP` | Planetary Boundary Layer Top Pressure | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECSNO` | Snow Precipitation | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECSNOLAND` | Snow Precipitation Land | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECSNOLAND_SUM` | Snow Precipitation Land Sum | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR` | Precipitation Corrected | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_00` | Precipitation Corrected at 00 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_01` | Precipitation Corrected at 01 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_02` | Precipitation Corrected at 02 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_03` | Precipitation Corrected at 03 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_04` | Precipitation Corrected at 04 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_05` | Precipitation Corrected at 05 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_06` | Precipitation Corrected at 06 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_07` | Precipitation Corrected at 07 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_08` | Precipitation Corrected at 08 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_09` | Precipitation Corrected at 09 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_10` | Precipitation Corrected at 10 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_11` | Precipitation Corrected at 11 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_12` | Precipitation Corrected at 12 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_13` | Precipitation Corrected at 13 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_14` | Precipitation Corrected at 14 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_15` | Precipitation Corrected at 15 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_16` | Precipitation Corrected at 16 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_17` | Precipitation Corrected at 17 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_18` | Precipitation Corrected at 18 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_19` | Precipitation Corrected at 19 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_20` | Precipitation Corrected at 20 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_21` | Precipitation Corrected at 21 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_22` | Precipitation Corrected at 22 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_23` | Precipitation Corrected at 23 Hour | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_HR` | Precipitation Corrected (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRECTOTCORR_SUM` | Precipitation Corrected Sum | mm/day | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRMC` | Profile Soil Moisture | m3 m-3 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PRMC_PRCNTL` | Profile Soil Moisture (Percentile) | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS` | Surface Pressure | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PSC` | Corrected Atmospheric Pressure (Adjusted For Site Elevation) | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PSH` | Peak Sun Hour | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_00` | Surface Pressure at 00 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_01` | Surface Pressure at 01 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_02` | Surface Pressure at 02 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_03` | Surface Pressure at 03 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_04` | Surface Pressure at 04 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_05` | Surface Pressure at 05 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_06` | Surface Pressure at 06 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_07` | Surface Pressure at 07 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_08` | Surface Pressure at 08 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_09` | Surface Pressure at 09 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_10` | Surface Pressure at 10 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_11` | Surface Pressure at 11 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_12` | Surface Pressure at 12 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_13` | Surface Pressure at 13 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_14` | Surface Pressure at 14 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_15` | Surface Pressure at 15 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_16` | Surface Pressure at 16 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_17` | Surface Pressure at 17 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_18` | Surface Pressure at 18 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_19` | Surface Pressure at 19 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_20` | Surface Pressure at 20 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_21` | Surface Pressure at 21 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_22` | Surface Pressure at 22 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_23` | Surface Pressure at 23 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PS_HR` | Surface Pressure (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `PW` | Precipitable Water | cm | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M` | Specific Humidity at 10 Meters | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_00` | Specific Humidity at 10 Meters at 00 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_01` | Specific Humidity at 10 Meters at 01 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_02` | Specific Humidity at 10 Meters at 02 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_03` | Specific Humidity at 10 Meters at 03 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_04` | Specific Humidity at 10 Meters at 04 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_05` | Specific Humidity at 10 Meters at 05 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_06` | Specific Humidity at 10 Meters at 06 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_07` | Specific Humidity at 10 Meters at 07 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_08` | Specific Humidity at 10 Meters at 08 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_09` | Specific Humidity at 10 Meters at 09 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_10` | Specific Humidity at 10 Meters at 10 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_11` | Specific Humidity at 10 Meters at 11 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_12` | Specific Humidity at 10 Meters at 12 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_13` | Specific Humidity at 10 Meters at 13 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_14` | Specific Humidity at 10 Meters at 14 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_15` | Specific Humidity at 10 Meters at 15 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_16` | Specific Humidity at 10 Meters at 16 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_17` | Specific Humidity at 10 Meters at 17 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_18` | Specific Humidity at 10 Meters at 18 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_19` | Specific Humidity at 10 Meters at 19 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_20` | Specific Humidity at 10 Meters at 20 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_21` | Specific Humidity at 10 Meters at 21 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_22` | Specific Humidity at 10 Meters at 22 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_23` | Specific Humidity at 10 Meters at 23 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV10M_HR` | Specific Humidity at 10 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M` | Specific Humidity at 2 Meters | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_00` | Specific Humidity at 2 Meters at 00 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_01` | Specific Humidity at 2 Meters at 01 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_02` | Specific Humidity at 2 Meters at 02 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_03` | Specific Humidity at 2 Meters at 03 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_04` | Specific Humidity at 2 Meters at 04 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_05` | Specific Humidity at 2 Meters at 05 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_06` | Specific Humidity at 2 Meters at 06 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_07` | Specific Humidity at 2 Meters at 07 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_08` | Specific Humidity at 2 Meters at 08 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_09` | Specific Humidity at 2 Meters at 09 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_10` | Specific Humidity at 2 Meters at 10 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_11` | Specific Humidity at 2 Meters at 11 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_12` | Specific Humidity at 2 Meters at 12 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_13` | Specific Humidity at 2 Meters at 13 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_14` | Specific Humidity at 2 Meters at 14 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_15` | Specific Humidity at 2 Meters at 15 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_16` | Specific Humidity at 2 Meters at 16 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_17` | Specific Humidity at 2 Meters at 17 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_18` | Specific Humidity at 2 Meters at 18 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_19` | Specific Humidity at 2 Meters at 19 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_20` | Specific Humidity at 2 Meters at 20 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_21` | Specific Humidity at 2 Meters at 21 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_22` | Specific Humidity at 2 Meters at 22 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_23` | Specific Humidity at 2 Meters at 23 Hour | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `QV2M_HR` | Specific Humidity at 2 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M` | Relative Humidity at 2 Meters | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_00` | Relative Humidity at 2 Meters at 00 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_01` | Relative Humidity at 2 Meters at 01 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_02` | Relative Humidity at 2 Meters at 02 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_03` | Relative Humidity at 2 Meters at 03 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_04` | Relative Humidity at 2 Meters at 04 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_05` | Relative Humidity at 2 Meters at 05 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_06` | Relative Humidity at 2 Meters at 06 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_07` | Relative Humidity at 2 Meters at 07 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_08` | Relative Humidity at 2 Meters at 08 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_09` | Relative Humidity at 2 Meters at 09 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_10` | Relative Humidity at 2 Meters at 10 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_11` | Relative Humidity at 2 Meters at 11 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_12` | Relative Humidity at 2 Meters at 12 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_13` | Relative Humidity at 2 Meters at 13 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_14` | Relative Humidity at 2 Meters at 14 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_15` | Relative Humidity at 2 Meters at 15 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_16` | Relative Humidity at 2 Meters at 16 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_17` | Relative Humidity at 2 Meters at 17 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_18` | Relative Humidity at 2 Meters at 18 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_19` | Relative Humidity at 2 Meters at 19 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_20` | Relative Humidity at 2 Meters at 20 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_21` | Relative Humidity at 2 Meters at 21 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_22` | Relative Humidity at 2 Meters at 22 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_23` | Relative Humidity at 2 Meters at 23 Hour | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RH2M_HR` | Relative Humidity at 2 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RHOA` | Surface Air Density | kg m-3 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RZMC` | Root Zone Soil Moisture | m3 m-3 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `RZMC_PRCNTL` | Root Zone Soil Moisture (Percentile) | % | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SFMC` | Surface Soil Moisture | m3 m-3 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_00` | Average Solar Azimuth Angle at 00 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_01` | Average Solar Azimuth Angle at 01 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_02` | Average Solar Azimuth Angle at 02 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_03` | Average Solar Azimuth Angle at 03 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_04` | Average Solar Azimuth Angle at 04 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_05` | Average Solar Azimuth Angle at 05 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_06` | Average Solar Azimuth Angle at 06 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_07` | Average Solar Azimuth Angle at 07 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_08` | Average Solar Azimuth Angle at 08 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_09` | Average Solar Azimuth Angle at 09 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_10` | Average Solar Azimuth Angle at 10 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_11` | Average Solar Azimuth Angle at 11 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_12` | Average Solar Azimuth Angle at 12 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_13` | Average Solar Azimuth Angle at 13 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_14` | Average Solar Azimuth Angle at 14 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_15` | Average Solar Azimuth Angle at 15 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_16` | Average Solar Azimuth Angle at 16 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_17` | Average Solar Azimuth Angle at 17 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_18` | Average Solar Azimuth Angle at 18 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_19` | Average Solar Azimuth Angle at 19 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_20` | Average Solar Azimuth Angle at 20 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_21` | Average Solar Azimuth Angle at 21 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_22` | Average Solar Azimuth Angle at 22 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_23` | Average Solar Azimuth Angle at 23 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SAA_HR` | Average Solar Azimuth Angle (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_00` | Average Solar Zenith Angle at 00 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_01` | Average Solar Zenith Angle at 01 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_02` | Average Solar Zenith Angle at 02 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_03` | Average Solar Zenith Angle at 03 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_04` | Average Solar Zenith Angle at 04 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_05` | Average Solar Zenith Angle at 05 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_06` | Average Solar Zenith Angle at 06 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_07` | Average Solar Zenith Angle at 07 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_08` | Average Solar Zenith Angle at 08 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_09` | Average Solar Zenith Angle at 09 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_10` | Average Solar Zenith Angle at 10 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_11` | Average Solar Zenith Angle at 11 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_12` | Average Solar Zenith Angle at 12 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_13` | Average Solar Zenith Angle at 13 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_14` | Average Solar Zenith Angle at 14 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_15` | Average Solar Zenith Angle at 15 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_16` | Average Solar Zenith Angle at 16 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_17` | Average Solar Zenith Angle at 17 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_18` | Average Solar Zenith Angle at 18 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_19` | Average Solar Zenith Angle at 19 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_20` | Average Solar Zenith Angle at 20 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_21` | Average Solar Zenith Angle at 21 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_22` | Average Solar Zenith Angle at 22 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_23` | Average Solar Zenith Angle at 23 Hour | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SG_SZA_HR` | Average Solar Zenith Angle (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP` | Sea Level Pressure | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_00` | Sea Level Pressure at 00 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_01` | Sea Level Pressure at 01 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_02` | Sea Level Pressure at 02 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_03` | Sea Level Pressure at 03 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_04` | Sea Level Pressure at 04 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_05` | Sea Level Pressure at 05 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_06` | Sea Level Pressure at 06 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_07` | Sea Level Pressure at 07 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_08` | Sea Level Pressure at 08 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_09` | Sea Level Pressure at 09 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_10` | Sea Level Pressure at 10 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_11` | Sea Level Pressure at 11 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_12` | Sea Level Pressure at 12 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_13` | Sea Level Pressure at 13 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_14` | Sea Level Pressure at 14 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_15` | Sea Level Pressure at 15 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_16` | Sea Level Pressure at 16 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_17` | Sea Level Pressure at 17 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_18` | Sea Level Pressure at 18 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_19` | Sea Level Pressure at 19 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_20` | Sea Level Pressure at 20 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_21` | Sea Level Pressure at 21 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_22` | Sea Level Pressure at 22 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_23` | Sea Level Pressure at 23 Hour | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SLP_HR` | Sea Level Pressure (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SNODP` | Snow Depth | cm | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SRF_ALB_ADJ` | Surface Albedo Adjusted | dimensionless | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `SWLAND` | Downward Shortwave Flux Land | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M` | Temperature at 10 Meters | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_00` | Temperature at 10 Meters at 00 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_01` | Temperature at 10 Meters at 01 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_02` | Temperature at 10 Meters at 02 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_03` | Temperature at 10 Meters at 03 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_04` | Temperature at 10 Meters at 04 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_05` | Temperature at 10 Meters at 05 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_06` | Temperature at 10 Meters at 06 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_07` | Temperature at 10 Meters at 07 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_08` | Temperature at 10 Meters at 08 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_09` | Temperature at 10 Meters at 09 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_10` | Temperature at 10 Meters at 10 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_11` | Temperature at 10 Meters at 11 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_12` | Temperature at 10 Meters at 12 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_13` | Temperature at 10 Meters at 13 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_14` | Temperature at 10 Meters at 14 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_15` | Temperature at 10 Meters at 15 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_16` | Temperature at 10 Meters at 16 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_17` | Temperature at 10 Meters at 17 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_18` | Temperature at 10 Meters at 18 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_19` | Temperature at 10 Meters at 19 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_20` | Temperature at 10 Meters at 20 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_21` | Temperature at 10 Meters at 21 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_22` | Temperature at 10 Meters at 22 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_23` | Temperature at 10 Meters at 23 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_HR` | Temperature at 10 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_MAX` | Temperature at 10 Meters Maximum | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_MAX_AVG` | Temperature at 10 Meters Maximum Average | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_MIN` | Temperature at 10 Meters Minimum | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_MIN_AVG` | Temperature at 10 Meters Minimum Average | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T10M_RANGE` | Temperature at 10 Meters Range | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M` | Temperature at 2 Meters | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW` | Dew/Frost Point at 2 Meters | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_00` | Dew/Frost Point at 2 Meters at 00 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_01` | Dew/Frost Point at 2 Meters at 01 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_02` | Dew/Frost Point at 2 Meters at 02 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_03` | Dew/Frost Point at 2 Meters at 03 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_04` | Dew/Frost Point at 2 Meters at 04 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_05` | Dew/Frost Point at 2 Meters at 05 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_06` | Dew/Frost Point at 2 Meters at 06 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_07` | Dew/Frost Point at 2 Meters at 07 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_08` | Dew/Frost Point at 2 Meters at 08 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_09` | Dew/Frost Point at 2 Meters at 09 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_10` | Dew/Frost Point at 2 Meters at 10 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_11` | Dew/Frost Point at 2 Meters at 11 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_12` | Dew/Frost Point at 2 Meters at 12 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_13` | Dew/Frost Point at 2 Meters at 13 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_14` | Dew/Frost Point at 2 Meters at 14 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_15` | Dew/Frost Point at 2 Meters at 15 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_16` | Dew/Frost Point at 2 Meters at 16 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_17` | Dew/Frost Point at 2 Meters at 17 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_18` | Dew/Frost Point at 2 Meters at 18 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_19` | Dew/Frost Point at 2 Meters at 19 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_20` | Dew/Frost Point at 2 Meters at 20 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_21` | Dew/Frost Point at 2 Meters at 21 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_22` | Dew/Frost Point at 2 Meters at 22 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_23` | Dew/Frost Point at 2 Meters at 23 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MDEW_HR` | Dew/Frost Point at 2 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET` | Wet Bulb Temperature at 2 Meters | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_00` | Wet Bulb Temperature at 2 Meters at 00 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_01` | Wet Bulb Temperature at 2 Meters at 01 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_02` | Wet Bulb Temperature at 2 Meters at 02 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_03` | Wet Bulb Temperature at 2 Meters at 03 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_04` | Wet Bulb Temperature at 2 Meters at 04 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_05` | Wet Bulb Temperature at 2 Meters at 05 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_06` | Wet Bulb Temperature at 2 Meters at 06 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_07` | Wet Bulb Temperature at 2 Meters at 07 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_08` | Wet Bulb Temperature at 2 Meters at 08 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_09` | Wet Bulb Temperature at 2 Meters at 09 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_10` | Wet Bulb Temperature at 2 Meters at 10 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_11` | Wet Bulb Temperature at 2 Meters at 11 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_12` | Wet Bulb Temperature at 2 Meters at 12 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_13` | Wet Bulb Temperature at 2 Meters at 13 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_14` | Wet Bulb Temperature at 2 Meters at 14 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_15` | Wet Bulb Temperature at 2 Meters at 15 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_16` | Wet Bulb Temperature at 2 Meters at 16 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_17` | Wet Bulb Temperature at 2 Meters at 17 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_18` | Wet Bulb Temperature at 2 Meters at 18 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_19` | Wet Bulb Temperature at 2 Meters at 19 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_20` | Wet Bulb Temperature at 2 Meters at 20 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_21` | Wet Bulb Temperature at 2 Meters at 21 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_22` | Wet Bulb Temperature at 2 Meters at 22 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_23` | Wet Bulb Temperature at 2 Meters at 23 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2MWET_HR` | Wet Bulb Temperature at 2 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_00` | Temperature at 2 Meters at 00 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_01` | Temperature at 2 Meters at 01 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_02` | Temperature at 2 Meters at 02 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_03` | Temperature at 2 Meters at 03 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_04` | Temperature at 2 Meters at 04 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_05` | Temperature at 2 Meters at 05 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_06` | Temperature at 2 Meters at 06 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_07` | Temperature at 2 Meters at 07 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_08` | Temperature at 2 Meters at 08 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_09` | Temperature at 2 Meters at 09 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_10` | Temperature at 2 Meters at 10 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_11` | Temperature at 2 Meters at 11 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_12` | Temperature at 2 Meters at 12 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_13` | Temperature at 2 Meters at 13 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_14` | Temperature at 2 Meters at 14 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_15` | Temperature at 2 Meters at 15 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_16` | Temperature at 2 Meters at 16 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_17` | Temperature at 2 Meters at 17 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_18` | Temperature at 2 Meters at 18 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_19` | Temperature at 2 Meters at 19 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_20` | Temperature at 2 Meters at 20 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_21` | Temperature at 2 Meters at 21 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_22` | Temperature at 2 Meters at 22 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_23` | Temperature at 2 Meters at 23 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_HR` | Temperature at 2 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_MAX` | Temperature at 2 Meters Maximum | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_MAX_AVG` | Temperature at 2 Meters Maximum Average | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_MIN` | Temperature at 2 Meters Minimum | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_MIN_AVG` | Temperature at 2 Meters Minimum Average | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `T2M_RANGE` | Temperature at 2 Meters Range | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TO3` | Total Column Ozone | Dobsons | [Air §10](Variables-Air-Pollutants-and-Aerosols) |
| `TOA_SW_DNI` | Top-Of-Atmosphere Shortwave Direct Normal Radiation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TOA_SW_DNI_MAX` | Top-Of-Atmosphere Shortwave Direct Normal Radiation Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TOA_SW_DNI_MIN` | Top-Of-Atmosphere Shortwave Direct Normal Radiation Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TOA_SW_DNI_SD` | Top-Of-Atmosphere Shortwave Direct Normal Radiation Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TOA_SW_DWN` | Top-Of-Atmosphere Shortwave Downward Irradiance | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TOA_SW_DWN_MAX` | Top-Of-Atmosphere Shortwave Downward Irradiance Maximum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TOA_SW_DWN_MIN` | Top-Of-Atmosphere Shortwave Downward Irradiance Minimum | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TOA_SW_DWN_SD` | Top-Of-Atmosphere Shortwave Downward Irradiance Standard Deviation | W m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TQV` | Total Column Precipitable Water | kg m-2 | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TROPPB` | Tropopause Pressure based on blended estimate. | kPa | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TROPQ` | Tropopause Specific Humidity using blended TROPP estimate. | g/kg | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TROPT` | Tropopause Temperature using blended TROPP estimate. | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS` | Earth Skin Temperature | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TSOIL1` | Soil Temperatures Layer 1 | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TSOIL2` | Soil Temperatures Layer 2 | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TSOIL3` | Soil Temperatures Layer 3 | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TSOIL4` | Soil Temperatures Layer 4 | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TSOIL5` | Soil Temperatures Layer 5 | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TSOIL6` | Soil Temperatures Layer 6 | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TSURF` | Surface Temperature of Land and Snow | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_00` | Earth Skin Temperature at 00 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_01` | Earth Skin Temperature at 01 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_02` | Earth Skin Temperature at 02 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_03` | Earth Skin Temperature at 03 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_04` | Earth Skin Temperature at 04 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_05` | Earth Skin Temperature at 05 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_06` | Earth Skin Temperature at 06 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_07` | Earth Skin Temperature at 07 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_08` | Earth Skin Temperature at 08 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_09` | Earth Skin Temperature at 09 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_10` | Earth Skin Temperature at 10 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_11` | Earth Skin Temperature at 11 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_12` | Earth Skin Temperature at 12 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_13` | Earth Skin Temperature at 13 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_14` | Earth Skin Temperature at 14 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_15` | Earth Skin Temperature at 15 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_16` | Earth Skin Temperature at 16 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_17` | Earth Skin Temperature at 17 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_18` | Earth Skin Temperature at 18 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_19` | Earth Skin Temperature at 19 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_20` | Earth Skin Temperature at 20 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_21` | Earth Skin Temperature at 21 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_22` | Earth Skin Temperature at 22 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_23` | Earth Skin Temperature at 23 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ` | Earth Skin Temperature Adjusted | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_00` | Earth Skin Temperature Adjusted at 00 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_01` | Earth Skin Temperature Adjusted at 01 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_02` | Earth Skin Temperature Adjusted at 02 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_03` | Earth Skin Temperature Adjusted at 03 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_04` | Earth Skin Temperature Adjusted at 04 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_05` | Earth Skin Temperature Adjusted at 05 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_06` | Earth Skin Temperature Adjusted at 06 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_07` | Earth Skin Temperature Adjusted at 07 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_08` | Earth Skin Temperature Adjusted at 08 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_09` | Earth Skin Temperature Adjusted at 09 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_10` | Earth Skin Temperature Adjusted at 10 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_11` | Earth Skin Temperature Adjusted at 11 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_12` | Earth Skin Temperature Adjusted at 12 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_13` | Earth Skin Temperature Adjusted at 13 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_14` | Earth Skin Temperature Adjusted at 14 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_15` | Earth Skin Temperature Adjusted at 15 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_16` | Earth Skin Temperature Adjusted at 16 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_17` | Earth Skin Temperature Adjusted at 17 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_18` | Earth Skin Temperature Adjusted at 18 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_19` | Earth Skin Temperature Adjusted at 19 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_20` | Earth Skin Temperature Adjusted at 20 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_21` | Earth Skin Temperature Adjusted at 21 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_22` | Earth Skin Temperature Adjusted at 22 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_23` | Earth Skin Temperature Adjusted at 23 Hour | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_ADJ_HR` | Earth Skin Temperature Adjusted (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_HR` | Earth Skin Temperature (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_MAX` | Earth Skin Temperature Maximum | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_MAX_AVG` | Earth Skin Temperature Maximum Average | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_MIN` | Earth Skin Temperature Minimum | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_MIN_AVG` | Earth Skin Temperature Minimum Average | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `TS_RANGE` | Earth Skin Temperature Range | C | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `U10M` | Eastward Wind at 10 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `U2M` | Eastward Wind at 2 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `U50M` | Eastward Wind at 50 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `V10M` | Northward Wind at 10 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `V2M` | Northward Wind at 2 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `V50M` | Northward Wind at 50 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WD10M` | Wind Direction at 10 Meters | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WD2M` | Wind Direction at 2 Meters | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WD50M` | Wind Direction at 50 Meters | Degrees | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M` | Wind Speed at 10 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_00` | Wind Speed at 10 Meters at 00 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_01` | Wind Speed at 10 Meters at 01 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_02` | Wind Speed at 10 Meters at 02 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_03` | Wind Speed at 10 Meters at 03 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_04` | Wind Speed at 10 Meters at 04 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_05` | Wind Speed at 10 Meters at 05 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_06` | Wind Speed at 10 Meters at 06 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_07` | Wind Speed at 10 Meters at 07 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_08` | Wind Speed at 10 Meters at 08 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_09` | Wind Speed at 10 Meters at 09 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_10` | Wind Speed at 10 Meters at 10 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_11` | Wind Speed at 10 Meters at 11 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_12` | Wind Speed at 10 Meters at 12 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_13` | Wind Speed at 10 Meters at 13 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_14` | Wind Speed at 10 Meters at 14 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_15` | Wind Speed at 10 Meters at 15 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_16` | Wind Speed at 10 Meters at 16 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_17` | Wind Speed at 10 Meters at 17 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_18` | Wind Speed at 10 Meters at 18 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_19` | Wind Speed at 10 Meters at 19 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_20` | Wind Speed at 10 Meters at 20 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_21` | Wind Speed at 10 Meters at 21 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_22` | Wind Speed at 10 Meters at 22 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_23` | Wind Speed at 10 Meters at 23 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_HR` | Wind Speed at 10 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_MAX` | Wind Speed at 10 Meters Maximum | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_MAX_AVG` | Wind Speed at 10 Meters Maximum Average | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_MIN` | Wind Speed at 10 Meters Minimum | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_MIN_AVG` | Wind Speed at 10 Meters Minimum Average | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS10M_RANGE` | Wind Speed at 10 Meters Range | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M` | Wind Speed at 2 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_00` | Wind Speed at 2 Meters at 00 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_01` | Wind Speed at 2 Meters at 01 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_02` | Wind Speed at 2 Meters at 02 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_03` | Wind Speed at 2 Meters at 03 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_04` | Wind Speed at 2 Meters at 04 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_05` | Wind Speed at 2 Meters at 05 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_06` | Wind Speed at 2 Meters at 06 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_07` | Wind Speed at 2 Meters at 07 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_08` | Wind Speed at 2 Meters at 08 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_09` | Wind Speed at 2 Meters at 09 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_10` | Wind Speed at 2 Meters at 10 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_11` | Wind Speed at 2 Meters at 11 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_12` | Wind Speed at 2 Meters at 12 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_13` | Wind Speed at 2 Meters at 13 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_14` | Wind Speed at 2 Meters at 14 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_15` | Wind Speed at 2 Meters at 15 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_16` | Wind Speed at 2 Meters at 16 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_17` | Wind Speed at 2 Meters at 17 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_18` | Wind Speed at 2 Meters at 18 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_19` | Wind Speed at 2 Meters at 19 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_20` | Wind Speed at 2 Meters at 20 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_21` | Wind Speed at 2 Meters at 21 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_22` | Wind Speed at 2 Meters at 22 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_23` | Wind Speed at 2 Meters at 23 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_HR` | Wind Speed at 2 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_MAX` | Wind Speed at 2 Meters Maximum | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_MAX_AVG` | Wind Speed at 2 Meters Maximum Average | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_MIN` | Wind Speed at 2 Meters Minimum | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_MIN_AVG` | Wind Speed at 2 Meters Minimum Average | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS2M_RANGE` | Wind Speed at 2 Meters Range | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M` | Wind Speed at 50 Meters | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_00` | Wind Speed at 50 Meters at 00 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_01` | Wind Speed at 50 Meters at 01 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_02` | Wind Speed at 50 Meters at 02 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_03` | Wind Speed at 50 Meters at 03 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_04` | Wind Speed at 50 Meters at 04 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_05` | Wind Speed at 50 Meters at 05 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_06` | Wind Speed at 50 Meters at 06 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_07` | Wind Speed at 50 Meters at 07 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_08` | Wind Speed at 50 Meters at 08 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_09` | Wind Speed at 50 Meters at 09 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_10` | Wind Speed at 50 Meters at 10 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_11` | Wind Speed at 50 Meters at 11 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_12` | Wind Speed at 50 Meters at 12 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_13` | Wind Speed at 50 Meters at 13 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_14` | Wind Speed at 50 Meters at 14 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_15` | Wind Speed at 50 Meters at 15 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_16` | Wind Speed at 50 Meters at 16 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_17` | Wind Speed at 50 Meters at 17 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_18` | Wind Speed at 50 Meters at 18 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_19` | Wind Speed at 50 Meters at 19 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_20` | Wind Speed at 50 Meters at 20 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_21` | Wind Speed at 50 Meters at 21 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_22` | Wind Speed at 50 Meters at 22 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_23` | Wind Speed at 50 Meters at 23 Hour | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_HR` | Wind Speed at 50 Meters (Hour-Based Parameter Set) |  | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_MAX` | Wind Speed at 50 Meters Maximum | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_MAX_AVG` | Wind Speed at 50 Meters Maximum Average | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_MIN` | Wind Speed at 50 Meters Minimum | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_MIN_AVG` | Wind Speed at 50 Meters Minimum Average | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WS50M_RANGE` | Wind Speed at 50 Meters Range | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `WSC` | Corrected Wind Speed (Adjusted For Elevation) | m/s | [Weather §3](Variables-Weather-Clouds-Radiation) |
| `Z0M` | Surface Roughness | m | [Weather §3](Variables-Weather-Clouds-Radiation) |

## NOAA GSOM data types (`ncei_datatypes global-summary-of-the-month`, 133)

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `AWND` | Average Wind Speed for the month | meters per second | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `CDSD` | Cooling Degree Days Season to Date | celsius@18.3 | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `CLDD` | Cooling Degree Days | celsius@18.3 | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DP01` | Number days with greater than 0.01 inch (0.25mm) of precipitation | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DP05` | Number of days with greater than 0.5 inch (12.7mm) of precipitation | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DP10` | Number days with greater than 0.10 inch (2.54mm) of precipitation | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DP1X` | Number days with greater than 1.00 inch (25.4mm) of precipitation | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DSND` | Number days with greater than 1.0 inch (25.4mm) of snow depth | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DSNW` | Number of days with greater than or equal to 1.0 inch (25.4mm) of snowfall | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DT00` | Number days with minimum temperature less than 0F (-17.6C) | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DT32` | Number days with minimum temperature less than 32F (0C) | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DX32` | Number days with maximum temperature less than 32F (0C) | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DX70` | Number days with maximum temperature greater than 70F (21.1C) | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `DX90` | Number days with maximum temperature greater than 90F (32.2C) | days | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `EMNT` | Extreme minimum temperature | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `EMSD` | Extreme maximum snow depth | millimeters | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `EMSN` | Extreme maximum snowfall | millimeters | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `EMXP` | Extreme maximum precipitation | millimeters | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `EMXT` | Extreme maximum temperature | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `EVAP` | Total Evaporation | millimeters | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HDSD` | Heating Degree Days Season to TIME | celsius@18.3 | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN01` | Highest minimum soil temperature – cover unknown, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN02` | Highest minimum soil temperature – cover unknown, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN03` | Highest minimum soil temperature – cover unknown, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN04` | Highest minimum soil temperature – cover unknown, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN05` | Highest minimum soil temperature – cover unknown, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN06` | Highest minimum soil temperature – cover unknown, depth 150 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN07` | Highest minimum soil temperature – cover unknown, depth 180 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN08` | Highest minimum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN09` | Highest minimum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN10` | Highest minimum soil temperature – cover grass, depth unknown | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN11` | Highest minimum soil temperature – cover grass, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN12` | Highest minimum soil temperature – cover grass, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN13` | Highest minimum soil temperature – cover grass, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN14` | Highest minimum soil temperature – cover grass, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HN15` | Highest minimum soil temperature – cover grass, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HTDD` | Heating Degree Days | celsius@18.3 | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX01` | Highest maximum soil temperature – cover unknown, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX02` | Highest maximum soil temperature – cover unknown, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX03` | Highest maximum soil temperature – cover unknown, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX04` | Highest maximum soil temperature – cover unknown, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX05` | Highest maximum soil temperature – cover unknown, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX06` | Highest maximum soil temperature – cover unknown, depth 150 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX07` | Highest maximum soil temperature – cover unknown, depth 180 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX08` | Highest maximum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX09` | Highest maximum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX10` | Highest maximum soil temperature – cover grass, depth unknown | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX11` | Highest maximum soil temperature – cover grass, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX12` | Highest maximum soil temperature – cover grass, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX13` | Highest maximum soil temperature – cover grass, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX14` | Highest maximum soil temperature – cover grass, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `HX15` | Highest maximum soil temperature – cover grass, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN01` | Lowest minimum soil temperature – cover unknown, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN02` | Lowest minimum soil temperature – cover unknown, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN03` | Lowest minimum soil temperature – cover unknown, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN04` | Lowest minimum soil temperature – cover unknown, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN05` | Lowest minimum soil temperature – cover unknown, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN06` | Lowest minimum soil temperature – cover unknown, depth 150 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN07` | Lowest minimum soil temperature – cover unknown, depth 180 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN08` | Lowest minimum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN09` | Lowest minimum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN10` | Lowest minimum soil temperature – cover grass, depth unknown | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN11` | Lowest minimum soil temperature – cover grass, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN12` | Lowest minimum soil temperature – cover grass, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN13` | Lowest minimum soil temperature – cover grass, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN14` | Lowest minimum soil temperature – cover grass, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LN15` | Lowest minimum soil temperature – cover grass, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX01` | Lowest maximum soil temperature – cover unknown, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX02` | Lowest maximum soil temperature – cover unknown, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX03` | Lowest maximum soil temperature – cover unknown, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX04` | Lowest maximum soil temperature – cover unknown, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX05` | Lowest maximum soil temperature – cover unknown, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX06` | Lowest maximum soil temperature – cover unknown, depth 150 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX07` | Lowest maximum soil temperature – cover unknown, depth 180 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX08` | Lowest maximum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX09` | Lowest maximum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX10` | Lowest maximum soil temperature – cover grass, depth unknown | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX11` | Lowest maximum soil temperature – cover grass, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX12` | Lowest maximum soil temperature – cover grass, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX13` | Lowest maximum soil temperature – cover grass, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX14` | Lowest maximum soil temperature – cover grass, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `LX15` | Lowest maximum soil temperature – cover grass, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN01` | Monthly mean minimum soil temperature – cover unknown, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN02` | Monthly mean minimum soil temperature – cover unknown, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN03` | Monthly mean minimum soil temperature – cover unknown, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN04` | Monthly mean minimum soil temperature – cover unknown, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN05` | Monthly mean minimum soil temperature – cover unknown, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN06` | Monthly mean minimum soil temperature – cover unknown, depth 150 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN07` | Monthly mean minimum soil temperature – cover unknown, depth 180 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN08` | Monthly mean minimum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN09` | Monthly mean minimum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN10` | Monthly mean minimum soil temperature – cover grass, depth unknown | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN11` | Monthly mean minimum soil temperature – cover grass, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN12` | Monthly mean minimum soil temperature – cover grass, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN13` | Monthly mean minimum soil temperature – cover grass, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN14` | Monthly mean minimum soil temperature – cover grass, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MN15` | Monthly mean minimum soil temperature – cover grass, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MNPN` | Monthly mean minimum evaporation pan water temperature | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX01` | Monthly mean maximum soil temperature – cover unknown, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX02` | Monthly mean maximum soil temperature – cover unknown, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX03` | Monthly mean maximum soil temperature – cover unknown, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX04` | Monthly mean maximum soil temperature – cover unknown, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX05` | Monthly mean maximum soil temperature – cover unknown, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX06` | Monthly mean maximum soil temperature – cover unknown, depth 150 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX07` | Monthly mean maximum soil temperature – cover unknown, depth 180 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX08` | Monthly mean maximum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX09` | Monthly mean maximum soil temperature – cover unknown, depth ? | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX10` | Monthly mean maximum soil temperature – cover grass, depth unknown | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX11` | Monthly mean maximum soil temperature – cover grass, depth 5 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX12` | Monthly mean maximum soil temperature – cover grass, depth 10 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX13` | Monthly mean maximum soil temperature – cover grass, depth 20 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX14` | Monthly mean maximum soil temperature – cover grass, depth 50 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MX15` | Monthly mean maximum soil temperature – cover grass, depth 100 cm | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `MXPN` | Monthly mean maximum evaporation pan water temperature | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `PRCP` | Precipitation | millimeters | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `PSUN` | Percent of possible sunshine | percent | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `SNOW` | Total Monthly Snowfall | millimeters | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `TAVG` | Average Average Temperature | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `TIME` | time of observation | minutes since 1970-01-01 00:00:00 | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `TMAX` | Average Maximum Temperature | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `TMIN` | Average Minimum Temperature | celsius | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `TSUN` | Total sunshine | minutes | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WDF1` | Direction of Maximum 1 Minute Wind Speed | degrees | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WDF2` | Direction of Maximum 2 Minute Wind Speed | degrees | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WDF5` | Direction of Maximum 5 Second Wind Speed | degrees | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WDFG` | Direction of Peak Gust Wind Speed | degrees | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WDFM` | Direction of Maximum Fastest Mile Wind Speed | degrees | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WDMV` | Total wind movement over evaporation pan | kilometers | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WSF1` | Maximum 1 Minute Wind Speed | meters per second | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WSF2` | Maximum 2 Minute Wind Speed | meters per second | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WSF5` | Maximum 5 Second Wind Speed | meters per second | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WSFG` | Peak Gust Wind Speed | meters per second | [Weather §4](Variables-Weather-Clouds-Radiation) |
| `WSFM` | Maximum Fastest Mile Wind Speed | meters per second | [Weather §4](Variables-Weather-Clouds-Radiation) |

## SoilGrids coverages (`soilgrids_coverages`, 395)

`all_vars` contains only the 30 `bdod` ids (server error 503 during that run); the full set is listed here as returned by the script on 2026-11-15.

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `bdod_0-5cm_mean` | bulk density of the fine earth, 0-5cm, mean | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_0-5cm_Q0.05` | bulk density of the fine earth, 0-5cm, 5 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_0-5cm_Q0.5` | bulk density of the fine earth, 0-5cm, median | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_0-5cm_Q0.95` | bulk density of the fine earth, 0-5cm, 95 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_0-5cm_uncertainty` | bulk density of the fine earth, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `bdod_5-15cm_mean` | bulk density of the fine earth, 5-15cm, mean | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_5-15cm_Q0.05` | bulk density of the fine earth, 5-15cm, 5 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_5-15cm_Q0.5` | bulk density of the fine earth, 5-15cm, median | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_5-15cm_Q0.95` | bulk density of the fine earth, 5-15cm, 95 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_5-15cm_uncertainty` | bulk density of the fine earth, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `bdod_15-30cm_mean` | bulk density of the fine earth, 15-30cm, mean | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_15-30cm_Q0.05` | bulk density of the fine earth, 15-30cm, 5 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_15-30cm_Q0.5` | bulk density of the fine earth, 15-30cm, median | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_15-30cm_Q0.95` | bulk density of the fine earth, 15-30cm, 95 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_15-30cm_uncertainty` | bulk density of the fine earth, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `bdod_30-60cm_mean` | bulk density of the fine earth, 30-60cm, mean | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_30-60cm_Q0.05` | bulk density of the fine earth, 30-60cm, 5 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_30-60cm_Q0.5` | bulk density of the fine earth, 30-60cm, median | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_30-60cm_Q0.95` | bulk density of the fine earth, 30-60cm, 95 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_30-60cm_uncertainty` | bulk density of the fine earth, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `bdod_60-100cm_mean` | bulk density of the fine earth, 60-100cm, mean | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_60-100cm_Q0.05` | bulk density of the fine earth, 60-100cm, 5 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_60-100cm_Q0.5` | bulk density of the fine earth, 60-100cm, median | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_60-100cm_Q0.95` | bulk density of the fine earth, 60-100cm, 95 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_60-100cm_uncertainty` | bulk density of the fine earth, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `bdod_100-200cm_mean` | bulk density of the fine earth, 100-200cm, mean | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_100-200cm_Q0.05` | bulk density of the fine earth, 100-200cm, 5 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_100-200cm_Q0.5` | bulk density of the fine earth, 100-200cm, median | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_100-200cm_Q0.95` | bulk density of the fine earth, 100-200cm, 95 % quantile | cg cm⁻³ | [Soil §2](Variables-Soil) |
| `bdod_100-200cm_uncertainty` | bulk density of the fine earth, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cec_0-5cm_mean` | cation exchange capacity pH 7, 0-5cm, mean | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_0-5cm_Q0.05` | cation exchange capacity pH 7, 0-5cm, 5 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_0-5cm_Q0.5` | cation exchange capacity pH 7, 0-5cm, median | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_0-5cm_Q0.95` | cation exchange capacity pH 7, 0-5cm, 95 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_0-5cm_uncertainty` | cation exchange capacity pH 7, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cec_5-15cm_mean` | cation exchange capacity pH 7, 5-15cm, mean | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_5-15cm_Q0.05` | cation exchange capacity pH 7, 5-15cm, 5 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_5-15cm_Q0.5` | cation exchange capacity pH 7, 5-15cm, median | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_5-15cm_Q0.95` | cation exchange capacity pH 7, 5-15cm, 95 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_5-15cm_uncertainty` | cation exchange capacity pH 7, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cec_15-30cm_mean` | cation exchange capacity pH 7, 15-30cm, mean | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_15-30cm_Q0.05` | cation exchange capacity pH 7, 15-30cm, 5 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_15-30cm_Q0.5` | cation exchange capacity pH 7, 15-30cm, median | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_15-30cm_Q0.95` | cation exchange capacity pH 7, 15-30cm, 95 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_15-30cm_uncertainty` | cation exchange capacity pH 7, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cec_30-60cm_mean` | cation exchange capacity pH 7, 30-60cm, mean | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_30-60cm_Q0.05` | cation exchange capacity pH 7, 30-60cm, 5 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_30-60cm_Q0.5` | cation exchange capacity pH 7, 30-60cm, median | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_30-60cm_Q0.95` | cation exchange capacity pH 7, 30-60cm, 95 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_30-60cm_uncertainty` | cation exchange capacity pH 7, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cec_60-100cm_mean` | cation exchange capacity pH 7, 60-100cm, mean | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_60-100cm_Q0.05` | cation exchange capacity pH 7, 60-100cm, 5 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_60-100cm_Q0.5` | cation exchange capacity pH 7, 60-100cm, median | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_60-100cm_Q0.95` | cation exchange capacity pH 7, 60-100cm, 95 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_60-100cm_uncertainty` | cation exchange capacity pH 7, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cec_100-200cm_mean` | cation exchange capacity pH 7, 100-200cm, mean | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_100-200cm_Q0.05` | cation exchange capacity pH 7, 100-200cm, 5 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_100-200cm_Q0.5` | cation exchange capacity pH 7, 100-200cm, median | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_100-200cm_Q0.95` | cation exchange capacity pH 7, 100-200cm, 95 % quantile | mmol(c) kg⁻¹ | [Soil §2](Variables-Soil) |
| `cec_100-200cm_uncertainty` | cation exchange capacity pH 7, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cfvo_0-5cm_mean` | coarse fragments, volume, 0-5cm, mean | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_0-5cm_Q0.05` | coarse fragments, volume, 0-5cm, 5 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_0-5cm_Q0.5` | coarse fragments, volume, 0-5cm, median | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_0-5cm_Q0.95` | coarse fragments, volume, 0-5cm, 95 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_0-5cm_uncertainty` | coarse fragments, volume, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cfvo_5-15cm_mean` | coarse fragments, volume, 5-15cm, mean | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_5-15cm_Q0.05` | coarse fragments, volume, 5-15cm, 5 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_5-15cm_Q0.5` | coarse fragments, volume, 5-15cm, median | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_5-15cm_Q0.95` | coarse fragments, volume, 5-15cm, 95 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_5-15cm_uncertainty` | coarse fragments, volume, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cfvo_15-30cm_mean` | coarse fragments, volume, 15-30cm, mean | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_15-30cm_Q0.05` | coarse fragments, volume, 15-30cm, 5 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_15-30cm_Q0.5` | coarse fragments, volume, 15-30cm, median | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_15-30cm_Q0.95` | coarse fragments, volume, 15-30cm, 95 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_15-30cm_uncertainty` | coarse fragments, volume, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cfvo_30-60cm_mean` | coarse fragments, volume, 30-60cm, mean | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_30-60cm_Q0.05` | coarse fragments, volume, 30-60cm, 5 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_30-60cm_Q0.5` | coarse fragments, volume, 30-60cm, median | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_30-60cm_Q0.95` | coarse fragments, volume, 30-60cm, 95 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_30-60cm_uncertainty` | coarse fragments, volume, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cfvo_60-100cm_mean` | coarse fragments, volume, 60-100cm, mean | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_60-100cm_Q0.05` | coarse fragments, volume, 60-100cm, 5 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_60-100cm_Q0.5` | coarse fragments, volume, 60-100cm, median | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_60-100cm_Q0.95` | coarse fragments, volume, 60-100cm, 95 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_60-100cm_uncertainty` | coarse fragments, volume, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `cfvo_100-200cm_mean` | coarse fragments, volume, 100-200cm, mean | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_100-200cm_Q0.05` | coarse fragments, volume, 100-200cm, 5 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_100-200cm_Q0.5` | coarse fragments, volume, 100-200cm, median | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_100-200cm_Q0.95` | coarse fragments, volume, 100-200cm, 95 % quantile | cm³ dm⁻³ | [Soil §2](Variables-Soil) |
| `cfvo_100-200cm_uncertainty` | coarse fragments, volume, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `clay_0-5cm_mean` | clay content, 0-5cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_0-5cm_Q0.05` | clay content, 0-5cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_0-5cm_Q0.5` | clay content, 0-5cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_0-5cm_Q0.95` | clay content, 0-5cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_0-5cm_uncertainty` | clay content, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `clay_5-15cm_mean` | clay content, 5-15cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_5-15cm_Q0.05` | clay content, 5-15cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_5-15cm_Q0.5` | clay content, 5-15cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_5-15cm_Q0.95` | clay content, 5-15cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_5-15cm_uncertainty` | clay content, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `clay_15-30cm_mean` | clay content, 15-30cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_15-30cm_Q0.05` | clay content, 15-30cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_15-30cm_Q0.5` | clay content, 15-30cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_15-30cm_Q0.95` | clay content, 15-30cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_15-30cm_uncertainty` | clay content, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `clay_30-60cm_mean` | clay content, 30-60cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_30-60cm_Q0.05` | clay content, 30-60cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_30-60cm_Q0.5` | clay content, 30-60cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_30-60cm_Q0.95` | clay content, 30-60cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_30-60cm_uncertainty` | clay content, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `clay_60-100cm_mean` | clay content, 60-100cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_60-100cm_Q0.05` | clay content, 60-100cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_60-100cm_Q0.5` | clay content, 60-100cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_60-100cm_Q0.95` | clay content, 60-100cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_60-100cm_uncertainty` | clay content, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `clay_100-200cm_mean` | clay content, 100-200cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_100-200cm_Q0.05` | clay content, 100-200cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_100-200cm_Q0.5` | clay content, 100-200cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_100-200cm_Q0.95` | clay content, 100-200cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `clay_100-200cm_uncertainty` | clay content, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `nitrogen_0-5cm_mean` | total nitrogen, 0-5cm, mean | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_0-5cm_Q0.05` | total nitrogen, 0-5cm, 5 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_0-5cm_Q0.5` | total nitrogen, 0-5cm, median | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_0-5cm_Q0.95` | total nitrogen, 0-5cm, 95 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_0-5cm_uncertainty` | total nitrogen, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `nitrogen_5-15cm_mean` | total nitrogen, 5-15cm, mean | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_5-15cm_Q0.05` | total nitrogen, 5-15cm, 5 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_5-15cm_Q0.5` | total nitrogen, 5-15cm, median | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_5-15cm_Q0.95` | total nitrogen, 5-15cm, 95 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_5-15cm_uncertainty` | total nitrogen, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `nitrogen_15-30cm_mean` | total nitrogen, 15-30cm, mean | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_15-30cm_Q0.05` | total nitrogen, 15-30cm, 5 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_15-30cm_Q0.5` | total nitrogen, 15-30cm, median | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_15-30cm_Q0.95` | total nitrogen, 15-30cm, 95 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_15-30cm_uncertainty` | total nitrogen, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `nitrogen_30-60cm_mean` | total nitrogen, 30-60cm, mean | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_30-60cm_Q0.05` | total nitrogen, 30-60cm, 5 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_30-60cm_Q0.5` | total nitrogen, 30-60cm, median | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_30-60cm_Q0.95` | total nitrogen, 30-60cm, 95 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_30-60cm_uncertainty` | total nitrogen, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `nitrogen_60-100cm_mean` | total nitrogen, 60-100cm, mean | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_60-100cm_Q0.05` | total nitrogen, 60-100cm, 5 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_60-100cm_Q0.5` | total nitrogen, 60-100cm, median | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_60-100cm_Q0.95` | total nitrogen, 60-100cm, 95 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_60-100cm_uncertainty` | total nitrogen, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `nitrogen_100-200cm_mean` | total nitrogen, 100-200cm, mean | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_100-200cm_Q0.05` | total nitrogen, 100-200cm, 5 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_100-200cm_Q0.5` | total nitrogen, 100-200cm, median | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_100-200cm_Q0.95` | total nitrogen, 100-200cm, 95 % quantile | cg kg⁻¹ | [Soil §2](Variables-Soil) |
| `nitrogen_100-200cm_uncertainty` | total nitrogen, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `ocd_0-5cm_mean` | organic carbon density, 0-5cm, mean | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_0-5cm_Q0.05` | organic carbon density, 0-5cm, 5 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_0-5cm_Q0.5` | organic carbon density, 0-5cm, median | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_0-5cm_Q0.95` | organic carbon density, 0-5cm, 95 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_0-5cm_uncertainty` | organic carbon density, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `ocd_5-15cm_mean` | organic carbon density, 5-15cm, mean | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_5-15cm_Q0.05` | organic carbon density, 5-15cm, 5 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_5-15cm_Q0.5` | organic carbon density, 5-15cm, median | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_5-15cm_Q0.95` | organic carbon density, 5-15cm, 95 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_5-15cm_uncertainty` | organic carbon density, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `ocd_15-30cm_mean` | organic carbon density, 15-30cm, mean | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_15-30cm_Q0.05` | organic carbon density, 15-30cm, 5 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_15-30cm_Q0.5` | organic carbon density, 15-30cm, median | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_15-30cm_Q0.95` | organic carbon density, 15-30cm, 95 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_15-30cm_uncertainty` | organic carbon density, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `ocd_30-60cm_mean` | organic carbon density, 30-60cm, mean | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_30-60cm_Q0.05` | organic carbon density, 30-60cm, 5 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_30-60cm_Q0.5` | organic carbon density, 30-60cm, median | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_30-60cm_Q0.95` | organic carbon density, 30-60cm, 95 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_30-60cm_uncertainty` | organic carbon density, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `ocd_60-100cm_mean` | organic carbon density, 60-100cm, mean | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_60-100cm_Q0.05` | organic carbon density, 60-100cm, 5 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_60-100cm_Q0.5` | organic carbon density, 60-100cm, median | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_60-100cm_Q0.95` | organic carbon density, 60-100cm, 95 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_60-100cm_uncertainty` | organic carbon density, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `ocd_100-200cm_mean` | organic carbon density, 100-200cm, mean | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_100-200cm_Q0.05` | organic carbon density, 100-200cm, 5 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_100-200cm_Q0.5` | organic carbon density, 100-200cm, median | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_100-200cm_Q0.95` | organic carbon density, 100-200cm, 95 % quantile | hg m⁻³ | [Soil §2](Variables-Soil) |
| `ocd_100-200cm_uncertainty` | organic carbon density, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `ocs_0-30cm_mean` | organic carbon stock, 0-30cm, mean | t ha⁻¹ | [Soil §2](Variables-Soil) |
| `ocs_0-30cm_Q0.05` | organic carbon stock, 0-30cm, 5 % quantile | t ha⁻¹ | [Soil §2](Variables-Soil) |
| `ocs_0-30cm_Q0.5` | organic carbon stock, 0-30cm, median | t ha⁻¹ | [Soil §2](Variables-Soil) |
| `ocs_0-30cm_Q0.95` | organic carbon stock, 0-30cm, 95 % quantile | t ha⁻¹ | [Soil §2](Variables-Soil) |
| `ocs_0-30cm_uncertainty` | organic carbon stock, 0-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `phh2o_0-5cm_mean` | pH in water, 0-5cm, mean | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_0-5cm_Q0.05` | pH in water, 0-5cm, 5 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_0-5cm_Q0.5` | pH in water, 0-5cm, median | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_0-5cm_Q0.95` | pH in water, 0-5cm, 95 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_0-5cm_uncertainty` | pH in water, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `phh2o_5-15cm_mean` | pH in water, 5-15cm, mean | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_5-15cm_Q0.05` | pH in water, 5-15cm, 5 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_5-15cm_Q0.5` | pH in water, 5-15cm, median | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_5-15cm_Q0.95` | pH in water, 5-15cm, 95 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_5-15cm_uncertainty` | pH in water, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `phh2o_15-30cm_mean` | pH in water, 15-30cm, mean | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_15-30cm_Q0.05` | pH in water, 15-30cm, 5 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_15-30cm_Q0.5` | pH in water, 15-30cm, median | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_15-30cm_Q0.95` | pH in water, 15-30cm, 95 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_15-30cm_uncertainty` | pH in water, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `phh2o_30-60cm_mean` | pH in water, 30-60cm, mean | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_30-60cm_Q0.05` | pH in water, 30-60cm, 5 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_30-60cm_Q0.5` | pH in water, 30-60cm, median | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_30-60cm_Q0.95` | pH in water, 30-60cm, 95 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_30-60cm_uncertainty` | pH in water, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `phh2o_60-100cm_mean` | pH in water, 60-100cm, mean | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_60-100cm_Q0.05` | pH in water, 60-100cm, 5 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_60-100cm_Q0.5` | pH in water, 60-100cm, median | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_60-100cm_Q0.95` | pH in water, 60-100cm, 95 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_60-100cm_uncertainty` | pH in water, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `phh2o_100-200cm_mean` | pH in water, 100-200cm, mean | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_100-200cm_Q0.05` | pH in water, 100-200cm, 5 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_100-200cm_Q0.5` | pH in water, 100-200cm, median | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_100-200cm_Q0.95` | pH in water, 100-200cm, 95 % quantile | pH × 10 | [Soil §2](Variables-Soil) |
| `phh2o_100-200cm_uncertainty` | pH in water, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `sand_0-5cm_mean` | sand content, 0-5cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_0-5cm_Q0.05` | sand content, 0-5cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_0-5cm_Q0.5` | sand content, 0-5cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_0-5cm_Q0.95` | sand content, 0-5cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_0-5cm_uncertainty` | sand content, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `sand_5-15cm_mean` | sand content, 5-15cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_5-15cm_Q0.05` | sand content, 5-15cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_5-15cm_Q0.5` | sand content, 5-15cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_5-15cm_Q0.95` | sand content, 5-15cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_5-15cm_uncertainty` | sand content, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `sand_15-30cm_mean` | sand content, 15-30cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_15-30cm_Q0.05` | sand content, 15-30cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_15-30cm_Q0.5` | sand content, 15-30cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_15-30cm_Q0.95` | sand content, 15-30cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_15-30cm_uncertainty` | sand content, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `sand_30-60cm_mean` | sand content, 30-60cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_30-60cm_Q0.05` | sand content, 30-60cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_30-60cm_Q0.5` | sand content, 30-60cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_30-60cm_Q0.95` | sand content, 30-60cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_30-60cm_uncertainty` | sand content, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `sand_60-100cm_mean` | sand content, 60-100cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_60-100cm_Q0.05` | sand content, 60-100cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_60-100cm_Q0.5` | sand content, 60-100cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_60-100cm_Q0.95` | sand content, 60-100cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_60-100cm_uncertainty` | sand content, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `sand_100-200cm_mean` | sand content, 100-200cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_100-200cm_Q0.05` | sand content, 100-200cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_100-200cm_Q0.5` | sand content, 100-200cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_100-200cm_Q0.95` | sand content, 100-200cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `sand_100-200cm_uncertainty` | sand content, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `silt_0-5cm_mean` | silt content, 0-5cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_0-5cm_Q0.05` | silt content, 0-5cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_0-5cm_Q0.5` | silt content, 0-5cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_0-5cm_Q0.95` | silt content, 0-5cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_0-5cm_uncertainty` | silt content, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `silt_5-15cm_mean` | silt content, 5-15cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_5-15cm_Q0.05` | silt content, 5-15cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_5-15cm_Q0.5` | silt content, 5-15cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_5-15cm_Q0.95` | silt content, 5-15cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_5-15cm_uncertainty` | silt content, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `silt_15-30cm_mean` | silt content, 15-30cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_15-30cm_Q0.05` | silt content, 15-30cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_15-30cm_Q0.5` | silt content, 15-30cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_15-30cm_Q0.95` | silt content, 15-30cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_15-30cm_uncertainty` | silt content, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `silt_30-60cm_mean` | silt content, 30-60cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_30-60cm_Q0.05` | silt content, 30-60cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_30-60cm_Q0.5` | silt content, 30-60cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_30-60cm_Q0.95` | silt content, 30-60cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_30-60cm_uncertainty` | silt content, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `silt_60-100cm_mean` | silt content, 60-100cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_60-100cm_Q0.05` | silt content, 60-100cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_60-100cm_Q0.5` | silt content, 60-100cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_60-100cm_Q0.95` | silt content, 60-100cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_60-100cm_uncertainty` | silt content, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `silt_100-200cm_mean` | silt content, 100-200cm, mean | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_100-200cm_Q0.05` | silt content, 100-200cm, 5 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_100-200cm_Q0.5` | silt content, 100-200cm, median | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_100-200cm_Q0.95` | silt content, 100-200cm, 95 % quantile | g kg⁻¹ | [Soil §2](Variables-Soil) |
| `silt_100-200cm_uncertainty` | silt content, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `soc_0-5cm_mean` | soil organic carbon, 0-5cm, mean | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_0-5cm_Q0.05` | soil organic carbon, 0-5cm, 5 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_0-5cm_Q0.5` | soil organic carbon, 0-5cm, median | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_0-5cm_Q0.95` | soil organic carbon, 0-5cm, 95 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_0-5cm_uncertainty` | soil organic carbon, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `soc_5-15cm_mean` | soil organic carbon, 5-15cm, mean | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_5-15cm_Q0.05` | soil organic carbon, 5-15cm, 5 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_5-15cm_Q0.5` | soil organic carbon, 5-15cm, median | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_5-15cm_Q0.95` | soil organic carbon, 5-15cm, 95 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_5-15cm_uncertainty` | soil organic carbon, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `soc_15-30cm_mean` | soil organic carbon, 15-30cm, mean | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_15-30cm_Q0.05` | soil organic carbon, 15-30cm, 5 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_15-30cm_Q0.5` | soil organic carbon, 15-30cm, median | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_15-30cm_Q0.95` | soil organic carbon, 15-30cm, 95 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_15-30cm_uncertainty` | soil organic carbon, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `soc_30-60cm_mean` | soil organic carbon, 30-60cm, mean | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_30-60cm_Q0.05` | soil organic carbon, 30-60cm, 5 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_30-60cm_Q0.5` | soil organic carbon, 30-60cm, median | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_30-60cm_Q0.95` | soil organic carbon, 30-60cm, 95 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_30-60cm_uncertainty` | soil organic carbon, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `soc_60-100cm_mean` | soil organic carbon, 60-100cm, mean | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_60-100cm_Q0.05` | soil organic carbon, 60-100cm, 5 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_60-100cm_Q0.5` | soil organic carbon, 60-100cm, median | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_60-100cm_Q0.95` | soil organic carbon, 60-100cm, 95 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_60-100cm_uncertainty` | soil organic carbon, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `soc_100-200cm_mean` | soil organic carbon, 100-200cm, mean | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_100-200cm_Q0.05` | soil organic carbon, 100-200cm, 5 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_100-200cm_Q0.5` | soil organic carbon, 100-200cm, median | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_100-200cm_Q0.95` | soil organic carbon, 100-200cm, 95 % quantile | dg kg⁻¹ | [Soil §2](Variables-Soil) |
| `soc_100-200cm_uncertainty` | soil organic carbon, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0010_0-5cm_mean` | water content at 10 kPa, 0-5cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_0-5cm_Q0.05` | water content at 10 kPa, 0-5cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_0-5cm_Q0.5` | water content at 10 kPa, 0-5cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_0-5cm_Q0.95` | water content at 10 kPa, 0-5cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_0-5cm_uncertainty` | water content at 10 kPa, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0010_5-15cm_mean` | water content at 10 kPa, 5-15cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_5-15cm_Q0.05` | water content at 10 kPa, 5-15cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_5-15cm_Q0.5` | water content at 10 kPa, 5-15cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_5-15cm_Q0.95` | water content at 10 kPa, 5-15cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_5-15cm_uncertainty` | water content at 10 kPa, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0010_15-30cm_mean` | water content at 10 kPa, 15-30cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_15-30cm_Q0.05` | water content at 10 kPa, 15-30cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_15-30cm_Q0.5` | water content at 10 kPa, 15-30cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_15-30cm_Q0.95` | water content at 10 kPa, 15-30cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_15-30cm_uncertainty` | water content at 10 kPa, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0010_30-60cm_mean` | water content at 10 kPa, 30-60cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_30-60cm_Q0.05` | water content at 10 kPa, 30-60cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_30-60cm_Q0.5` | water content at 10 kPa, 30-60cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_30-60cm_Q0.95` | water content at 10 kPa, 30-60cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_30-60cm_uncertainty` | water content at 10 kPa, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0010_60-100cm_mean` | water content at 10 kPa, 60-100cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_60-100cm_Q0.05` | water content at 10 kPa, 60-100cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_60-100cm_Q0.5` | water content at 10 kPa, 60-100cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_60-100cm_Q0.95` | water content at 10 kPa, 60-100cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_60-100cm_uncertainty` | water content at 10 kPa, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0010_100-200cm_mean` | water content at 10 kPa, 100-200cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_100-200cm_Q0.05` | water content at 10 kPa, 100-200cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_100-200cm_Q0.5` | water content at 10 kPa, 100-200cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_100-200cm_Q0.95` | water content at 10 kPa, 100-200cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0010_100-200cm_uncertainty` | water content at 10 kPa, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0033_0-5cm_mean` | water content at 33 kPa, 0-5cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_0-5cm_Q0.05` | water content at 33 kPa, 0-5cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_0-5cm_Q0.5` | water content at 33 kPa, 0-5cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_0-5cm_Q0.95` | water content at 33 kPa, 0-5cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_0-5cm_uncertainty` | water content at 33 kPa, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0033_5-15cm_mean` | water content at 33 kPa, 5-15cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_5-15cm_Q0.05` | water content at 33 kPa, 5-15cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_5-15cm_Q0.5` | water content at 33 kPa, 5-15cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_5-15cm_Q0.95` | water content at 33 kPa, 5-15cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_5-15cm_uncertainty` | water content at 33 kPa, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0033_15-30cm_mean` | water content at 33 kPa, 15-30cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_15-30cm_Q0.05` | water content at 33 kPa, 15-30cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_15-30cm_Q0.5` | water content at 33 kPa, 15-30cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_15-30cm_Q0.95` | water content at 33 kPa, 15-30cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_15-30cm_uncertainty` | water content at 33 kPa, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0033_30-60cm_mean` | water content at 33 kPa, 30-60cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_30-60cm_Q0.05` | water content at 33 kPa, 30-60cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_30-60cm_Q0.5` | water content at 33 kPa, 30-60cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_30-60cm_Q0.95` | water content at 33 kPa, 30-60cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_30-60cm_uncertainty` | water content at 33 kPa, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0033_60-100cm_mean` | water content at 33 kPa, 60-100cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_60-100cm_Q0.05` | water content at 33 kPa, 60-100cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_60-100cm_Q0.5` | water content at 33 kPa, 60-100cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_60-100cm_Q0.95` | water content at 33 kPa, 60-100cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_60-100cm_uncertainty` | water content at 33 kPa, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv0033_100-200cm_mean` | water content at 33 kPa, 100-200cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_100-200cm_Q0.05` | water content at 33 kPa, 100-200cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_100-200cm_Q0.5` | water content at 33 kPa, 100-200cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_100-200cm_Q0.95` | water content at 33 kPa, 100-200cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv0033_100-200cm_uncertainty` | water content at 33 kPa, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv1500_0-5cm_mean` | water content at 1500 kPa, 0-5cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_0-5cm_Q0.05` | water content at 1500 kPa, 0-5cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_0-5cm_Q0.5` | water content at 1500 kPa, 0-5cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_0-5cm_Q0.95` | water content at 1500 kPa, 0-5cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_0-5cm_uncertainty` | water content at 1500 kPa, 0-5cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv1500_5-15cm_mean` | water content at 1500 kPa, 5-15cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_5-15cm_Q0.05` | water content at 1500 kPa, 5-15cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_5-15cm_Q0.5` | water content at 1500 kPa, 5-15cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_5-15cm_Q0.95` | water content at 1500 kPa, 5-15cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_5-15cm_uncertainty` | water content at 1500 kPa, 5-15cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv1500_15-30cm_mean` | water content at 1500 kPa, 15-30cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_15-30cm_Q0.05` | water content at 1500 kPa, 15-30cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_15-30cm_Q0.5` | water content at 1500 kPa, 15-30cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_15-30cm_Q0.95` | water content at 1500 kPa, 15-30cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_15-30cm_uncertainty` | water content at 1500 kPa, 15-30cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv1500_30-60cm_mean` | water content at 1500 kPa, 30-60cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_30-60cm_Q0.05` | water content at 1500 kPa, 30-60cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_30-60cm_Q0.5` | water content at 1500 kPa, 30-60cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_30-60cm_Q0.95` | water content at 1500 kPa, 30-60cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_30-60cm_uncertainty` | water content at 1500 kPa, 30-60cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv1500_60-100cm_mean` | water content at 1500 kPa, 60-100cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_60-100cm_Q0.05` | water content at 1500 kPa, 60-100cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_60-100cm_Q0.5` | water content at 1500 kPa, 60-100cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_60-100cm_Q0.95` | water content at 1500 kPa, 60-100cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_60-100cm_uncertainty` | water content at 1500 kPa, 60-100cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |
| `wv1500_100-200cm_mean` | water content at 1500 kPa, 100-200cm, mean | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_100-200cm_Q0.05` | water content at 1500 kPa, 100-200cm, 5 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_100-200cm_Q0.5` | water content at 1500 kPa, 100-200cm, median | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_100-200cm_Q0.95` | water content at 1500 kPa, 100-200cm, 95 % quantile | 10⁻³ cm³ cm⁻³ | [Soil §2](Variables-Soil) |
| `wv1500_100-200cm_uncertainty` | water content at 1500 kPa, 100-200cm, (Q0.95−Q0.05)/Q0.5 | ratio | [Soil §2](Variables-Soil) |

## WoSIS fields (`wosis_fields`, 106)

Id = `type: field`; property codes are explained in [Soil §1](Variables-Soil).

| Id | Long name | Unit | Explained in |
|---|---|---|---|
| `site: siteId` |  |  | [Soil §1](Variables-Soil) |
| `site: geom` |  |  | [Soil §1](Variables-Soil) |
| `site: longitude` |  |  | [Soil §1](Variables-Soil) |
| `site: latitude` |  |  | [Soil §1](Variables-Soil) |
| `site: positionalUncertainty` |  |  | [Soil §1](Variables-Soil) |
| `site: countryName` |  |  | [Soil §1](Variables-Soil) |
| `site: region` |  |  | [Soil §1](Variables-Soil) |
| `site: continent` |  |  | [Soil §1](Variables-Soil) |
| `site: profiles` |  |  | [Soil §1](Variables-Soil) |
| `profile: profileId` |  |  | [Soil §1](Variables-Soil) |
| `profile: profileCode` |  |  | [Soil §1](Variables-Soil) |
| `profile: datasetCode` |  |  | [Soil §1](Variables-Soil) |
| `profile: year` |  |  | [Soil §1](Variables-Soil) |
| `profile: month` |  |  | [Soil §1](Variables-Soil) |
| `profile: day` |  |  | [Soil §1](Variables-Soil) |
| `profile: siteId` |  |  | [Soil §1](Variables-Soil) |
| `profile: geom` |  |  | [Soil §1](Variables-Soil) |
| `profile: positionalUncertainty` |  |  | [Soil §1](Variables-Soil) |
| `profile: countryName` |  |  | [Soil §1](Variables-Soil) |
| `profile: region` |  |  | [Soil §1](Variables-Soil) |
| `profile: continent` |  |  | [Soil §1](Variables-Soil) |
| `profile: longitude` |  |  | [Soil §1](Variables-Soil) |
| `profile: latitude` |  |  | [Soil §1](Variables-Soil) |
| `profile: wrbReferenceSoilGroupCode` |  |  | [Soil §1](Variables-Soil) |
| `profile: wrbReferenceSoilGroup` |  |  | [Soil §1](Variables-Soil) |
| `profile: wrbPrefixQualifiers` |  |  | [Soil §1](Variables-Soil) |
| `profile: wrbSuffixQualifiers` |  |  | [Soil §1](Variables-Soil) |
| `profile: wrbPrincipalQualifiers` |  |  | [Soil §1](Variables-Soil) |
| `profile: wrbSupplementaryQualifiers` |  |  | [Soil §1](Variables-Soil) |
| `profile: wrbPublicationYear` |  |  | [Soil §1](Variables-Soil) |
| `profile: faoMajorGroupCode` |  |  | [Soil §1](Variables-Soil) |
| `profile: faoMajorGroup` |  |  | [Soil §1](Variables-Soil) |
| `profile: faoSoilUnitCode` |  |  | [Soil §1](Variables-Soil) |
| `profile: faoSoilUnit` |  |  | [Soil §1](Variables-Soil) |
| `profile: faoPublicationYear` |  |  | [Soil §1](Variables-Soil) |
| `profile: usdaOrderName` |  |  | [Soil §1](Variables-Soil) |
| `profile: usdaSuborder` |  |  | [Soil §1](Variables-Soil) |
| `profile: usdaSubgroup` |  |  | [Soil §1](Variables-Soil) |
| `profile: usdaGreatGroup` |  |  | [Soil §1](Variables-Soil) |
| `profile: usdaPublicationYear` |  |  | [Soil §1](Variables-Soil) |
| `profile: site` |  |  | [Soil §1](Variables-Soil) |
| `profile: layers` |  |  | [Soil §1](Variables-Soil) |
| `layer: profileId` |  |  | [Soil §1](Variables-Soil) |
| `layer: layerId` |  |  | [Soil §1](Variables-Soil) |
| `layer: profileCode` |  |  | [Soil §1](Variables-Soil) |
| `layer: siteId` |  |  | [Soil §1](Variables-Soil) |
| `layer: layerName` |  |  | [Soil §1](Variables-Soil) |
| `layer: upperDepth` |  |  | [Soil §1](Variables-Soil) |
| `layer: lowerDepth` |  |  | [Soil §1](Variables-Soil) |
| `layer: layerNumber` |  |  | [Soil §1](Variables-Soil) |
| `layer: organicSurface` |  |  | [Soil §1](Variables-Soil) |
| `layer: datasetId` |  |  | [Soil §1](Variables-Soil) |
| `layer: date` |  |  | [Soil §1](Variables-Soil) |
| `layer: licence` |  |  | [Soil §1](Variables-Soil) |
| `layer: profile` |  |  | [Soil §1](Variables-Soil) |
| `layer: bdfi33lValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: bdfiadlValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: bdfifmValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: bdfiodValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: bdwsodValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: cecph7Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: cecph8Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: cfgrValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: cfvoValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: clayValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: ececValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: elco20Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: elco25Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: elco50Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: elcospValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: nitkjdValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: orgcValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: orgmValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: phaqValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: phcaValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: phetb1Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: phetm3Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: phetolValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: phkcValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: phnfValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: phprtnValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: phptotValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: phpwslValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: sandValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: siltValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: tceqValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: totcValues` |  |  | [Soil §1](Variables-Soil) |
| `layer: wg0006Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wg0010Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wg0033Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wg0100Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wg0200Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wg0500Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wg1500Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wv0010Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wv0033Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wv0100Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wv0500Values` |  |  | [Soil §1](Variables-Soil) |
| `layer: wv1500Values` |  |  | [Soil §1](Variables-Soil) |
| `observation: code` |  |  | [Soil §1](Variables-Soil) |
| `observation: property` |  |  | [Soil §1](Variables-Soil) |
| `observation: procedure` |  |  | [Soil §1](Variables-Soil) |
| `observation: unit` |  |  | [Soil §1](Variables-Soil) |
| `observation: profiles` |  |  | [Soil §1](Variables-Soil) |
| `observation: layers` |  |  | [Soil §1](Variables-Soil) |
| `observation: accuracy` |  |  | [Soil §1](Variables-Soil) |
