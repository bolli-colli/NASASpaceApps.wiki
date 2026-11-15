# Catalogues: Map Layers and Stations

NASA GIBS map layers and AERONET ground stations.

3006 entries, listed with the catalogue scripts on 2026-11-15 (`research/all_vars`). Use the browser search (Ctrl/Cmd + F) to find an entry. Overview of all catalogues: [Catalogues Index](Catalogues-Index); APIs and tokens: [API Endpoints](API-Endpoints).


## 1. GIBS map layers (1330)

Script: `gibs_layers.py`. Ready-made map tiles (WMTS, EPSG:4326) as in NASA Worldview – pictures, not numbers: good for the app's maps, not for statistics. Tile URL: `https://gibs.earthdata.nasa.gov/wmts/epsg4326/best/{LAYER}/default/{DATE}/{TileMatrixSet}/{z}/{y}/{x}.png` (format and matrix set per layer in `WMTSCapabilities.xml`).

| Layer id | Title |
|---|---|
| `MERRA2_2m_Air_Temperature_Monthly` | 2-meter Air Temperature, (Monthly, MERRA2) |
| `MERRA2_2m_Air_Temperature_Assimilated_Monthly` | 2-meter Air Temperature, Assimilated (Monthly, MERRA2) |
| `GEDI_ISS_L4B_Aboveground_Biomass_Density_Mean_201904-202303` | Aboveground Biomass Density Mean (L4B, 201904-202303, GEDI, ISS) |
| `GEDI_ISS_L4B_Aboveground_Biomass_Density_PercentStandardError_201904-202303` | Aboveground Biomass Density Percent Standard Error (L4B, 201904-202303, GEDI, ISS) |
| `GEDI_ISS_L4B_Aboveground_Biomass_Density_StandardError_201904-202303` | Aboveground Biomass Density Standard Error (L4B, 201904-202303, GEDI, ISS) |
| `AVISO_Absolute_Dynamic_Topography` | Absolute Dynamic Topography (Monthly, AVISO) |
| `SWDB_Aerosol_Angstrom_Exponent_Daily` | Aerosol Angstrom Exponent (Daily, SeaWiFS Deep Blue) |
| `SWDB_Aerosol_Angstrom_Exponent_Monthly` | Aerosol Angstrom Exponent (Monthly, SeaWiFS Deep Blue) |
| `OMPS_NOAA21_LimbProfiler_Aerosol_ExtinctionCoefficient_12KM` | Aerosol Extinction Vertical Profile (11.5 - 12.5 km, OMPS Limb Profiler, NOAA-21) |
| `OMPS_SNPP_LimbProfiler_Aerosol_ExtinctionCoefficient_12KM` | Aerosol Extinction Vertical Profile (11.5 - 12.5 km, OMPS Limb Profiler, Suomi NPP) |
| `OMPS_NOAA21_LimbProfiler_Aerosol_ExtinctionCoefficient_14KM` | Aerosol Extinction Vertical Profile (13.5 - 14.5 km, OMPS Limb Profiler, NOAA-21) |
| `OMPS_SNPP_LimbProfiler_Aerosol_ExtinctionCoefficient_14KM` | Aerosol Extinction Vertical Profile (13.5 - 14.5 km, OMPS Limb Profiler, Suomi NPP) |
| `OMPS_NOAA21_LimbProfiler_Aerosol_ExtinctionCoefficient_16KM` | Aerosol Extinction Vertical Profile (15.5 - 16.5 km, OMPS Limb Profiler, NOAA-21) |
| `OMPS_SNPP_LimbProfiler_Aerosol_ExtinctionCoefficient_16KM` | Aerosol Extinction Vertical Profile (15.5 - 16.5 km, OMPS Limb Profiler, Suomi NPP) |
| `OMPS_NOAA21_LimbProfiler_Aerosol_ExtinctionCoefficient_18KM` | Aerosol Extinction Vertical Profile (17.5 - 18.5 km, OMPS Limb Profiler, NOAA-21) |
| `OMPS_SNPP_LimbProfiler_Aerosol_ExtinctionCoefficient_18KM` | Aerosol Extinction Vertical Profile (17.5 - 18.5 km, OMPS Limb Profiler, Suomi NPP) |
| `OMPS_NOAA21_LimbProfiler_Aerosol_ExtinctionCoefficient_20KM` | Aerosol Extinction Vertical Profile (19.5 - 20.5 km, OMPS Limb Profiler, NOAA-21) |
| `OMPS_SNPP_LimbProfiler_Aerosol_ExtinctionCoefficient_20KM` | Aerosol Extinction Vertical Profile (19.5 - 20.5 km, OMPS Limb Profiler, Suomi NPP) |
| `OMPS_NOAA21_LimbProfiler_AerosolHeight` | Aerosol Extinction Vertical Profile (Aerosol Height, OMPS Limb Profiler, NOAA-21) |
| `OMPS_SNPP_LimbProfiler_AerosolHeight` | Aerosol Extinction Vertical Profile (Aerosol height, OMPS Limb Profiler, Suomi NPP) |
| `OMPS_NOAA20_NadirMapper_AerosolIndex_360` | Aerosol Index (At 360nm, L3, Daily, OMPS Nadir Mapper, NOAA-20) |
| `OMPS_NOAA21_NadirMapper_AerosolIndex_360` | Aerosol Index (At 360nm, L3, Daily, OMPS Nadir Mapper, NOAA-21) |
| `OMPS_NOAA20_NadirMapper_AerosolIndex_380` | Aerosol Index (At 380nm, L3, Daily, OMPS Nadir Mapper, NOAA-20) |
| `OMPS_NOAA21_NadirMapper_AerosolIndex_380` | Aerosol Index (L3, At 380nm, OMPS Nadir Mapper, NOAA-21) |
| `OMPS_NOAA21_NadirMapper_AerosolIndex_PyroCumuloNimbus_380` | Aerosol Index (L3, PyroCumuloNimbus at 380nm, OMPS Nadir Mapper, NOAA-21) |
| `OMI_Aerosol_Index` | Aerosol Index (OMI, Aura) |
| `OMPS_Aerosol_Index` | Aerosol Index (OMPS, Suomi NPP) |
| `OMPS_NOAA20_NadirMapper_AerosolIndex_PyroCumuloNimbus_360` | Aerosol Index (PyroCumuloNimbus at 360nm, L3, Daily, OMPS Nadir Mapper, NOAA-20) |
| `OMPS_NOAA21_NadirMapper_AerosolIndex_PyroCumuloNimbus_360` | Aerosol Index (PyroCumuloNimbus at 360nm, L3, Daily, OMPS Nadir Mapper, NOAA-21) |
| `OMPS_NOAA20_NadirMapper_AerosolIndex_PyroCumuloNimbus_380` | Aerosol Index (PyroCumuloNimbus at 380nm, L3, Daily, OMPS Nadir Mapper, NOAA-20) |
| `OMPS_Aerosol_Index_PyroCumuloNimbus` | Aerosol Index (PyroCumuloNimbus, OMPS, Suomi NPP) |
| `MODIS_Aqua_Aerosol_Optical_Depth_3km` | Aerosol Optical Depth (3km, MODIS, Aqua) |
| `MODIS_Terra_Aerosol_Optical_Depth_3km` | Aerosol Optical Depth (3km, MODIS, Terra) |
| `OMI_Absorbing_Aerosol_Optical_Thickness_MW_388` | Aerosol Optical Depth (Absorbing, Multi-Wavelength, 388.0 nm, OMI, Aura) |
| `OMI_Aerosol_Optical_Depth` | Aerosol Optical Depth (OMI, Aura) |
| `MODIS_Combined_Value_Added_AOD` | Aerosol Optical Depth (Value Added, MODIS, Combined Aqua and Terra) |
| `MERRA2_Aerosol_Optical_Depth_Analysis_Monthly` | Aerosol Optical Depth Analysis (Monthly, MERRA2) |
| `MISR_Aerosol_Optical_Depth_Avg_Green_Monthly` | Aerosol Optical Depth Average (Green, Monthly, MISR) |
| `OMI_Absorbing_Aerosol_Optical_Depth` | Aerosol Optical Depth, Absorbing (OMI, Aura) |
| `SWDB_Aerosol_Optical_Thickness_550nm_Daily` | Aerosol Optical Thickness 550nm (Daily, SeaWiFS Deep Blue) |
| `SWDB_Aerosol_Optical_Thickness_550nm_Monthly` | Aerosol Optical Thickness 550nm (Monthly, SeaWiFS Deep Blue) |
| `OMI_Single_Scattering_Albedo` | Aerosol Single Scattering Albedo (Near-UV, 388.0nm, OMI, Aura) |
| `GOES-East_ABI_Air_Mass` | Air Mass (ABI, GOES-East) |
| `GOES-West_ABI_Air_Mass` | Air Mass (ABI, GOES-West) |
| `Himawari_AHI_Air_Mass` | Air Mass (AHI, Himawari) |
| `MLS_Temperature_46hPa_Day` | Air Temperature (46 hPa, Day, MLS, Aura) |
| `MLS_Temperature_46hPa_Night` | Air Temperature (46 hPa, Night, MLS, Aura) |
| `GLDAS_Near_Surface_Air_Temperature_Monthly` | Air Temperature (Monthly, Near Surface, Noah LSM, GLDAS) |
| `NLDAS_Near_Surface_Air_Temperature_Primary_Monthly` | Air Temperature (Monthly, Near Surface, Primary Forcing Data, NLDAS) |
| `MERRA2_Air_Temperature_250hPa_Monthly` | Air Temperature at 250hPa (Monthly, MERRA2) |
| `AIRS_L3_Surface_Air_Temperature_Daily_Day` | Air Temperature at Surface (L3, Daytime/Ascending, Daily, AIRS, Aqua) |
| `AIRS_L3_Surface_Air_Temperature_Monthly_Day` | Air Temperature at Surface (L3, Daytime/Ascending, Monthly, AIRS, Aqua) |
| `AIRS_L3_Surface_Air_Temperature_Daily_Night` | Air Temperature at Surface (L3, Nighttime/Descending, Daily, AIRS, Aqua) |
| `AIRS_L3_Surface_Air_Temperature_Monthly_Night` | Air Temperature at Surface (L3, Nighttime/Descending, Monthly, AIRS, Aqua) |
| `Amphibian_Richness_All_Species_2013` | Amphibian Richness - All Species (Species: Global Amphibian Richness Grids, 2013) |
| `Amphibian_Richness_All_Threats_2013` | Amphibian Richness - All Threats (Species: Global Amphibian Richness Grids, 2013) |
| `Amphibian_Richness_Critically_Endangered_Species_2013` | Amphibian Richness - Critically Endangered (Species: Global Amphibian Richness Grids, 2013) |
| `Amphibian_Richness_Endangered_Species_2013` | Amphibian Richness - Endangered (Species: Global Amphibian Richness Grids, 2013) |
| `Amphibian_Richness_Vulnerable_Species_2013` | Amphibian Richness - Vulnerable (Species: Global Amphibian Richness Grids, 2013) |
| `Anthropogenic_Biomes_of_the_World_2001-2006` | Anthropogenic Biomes (Anthropogenic Biomes of the World, 2001-2006) |
| `VIIRS_SNPP_Apparent_Reflectance_VNP02MOD_M09` | Apparent Reflectance (VNP02MOD, Band M09, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_DayNightBand_At_Sensor_Radiance` | At Sensor Radiance (Day/Night Band, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_DayNightBand_At_Sensor_Radiance` | At Sensor Radiance (Day/Night Band, VIIRS, NOAA-21) |
| `VIIRS_SNPP_DayNightBand_At_Sensor_Radiance` | At Sensor Radiance (Day/Night Band, VIIRS, Suomi NPP) |
| `VIIRS_SNPP_DayNightBand_At_Sensor_Radiance_LERC` | At Sensor Radiance (LERC, Day/Night Band, VIIRS, Suomi NPP) |
| `UHI_Avg_Summer_Day_Max_Land_Surface_Temp_2013` | Average Summer Daytime Maximum Land Surface Temperature (Urban Heat Island, 2013) |
| `UHI_Avg_Summer_Night_Min_Land_Surface_Temp_2013` | Average Summer Nighttime Minimum Land Surface Temperature (Urban Heat Island, 2013) |
| `VIIRS_Black_Marble` | Black Marble (VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_DayNightBand_AtSensor_M15` | Black Marble Nighttime Blue/Yellow Composite (Day/Night Band, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_DayNightBand_AtSensor_M15` | Black Marble Nighttime Blue/Yellow Composite (Day/Night Band, VIIRS, NOAA-21) |
| `VIIRS_SNPP_DayNightBand_AtSensor_M15` | Black Marble Nighttime Blue/Yellow Composite (Day/Night Band, VIIRS, Suomi NPP) |
| `MODIS_Combined_L3_Black_Sky_Albedo_Daily` | Black Sky Albedo (L3, Daily, MODIS, Aqua+Terra) |
| `BlueMarble_NextGeneration` | Blue Marble (MODIS) |
| `BlueMarble_ShadedRelief` | Blue Marble Shaded Relief (MODIS) |
| `BlueMarble_ShadedRelief_Bathymetry` | Blue Marble Shaded Relief and Bathymetry (MODIS) |
| `AMSRE_Brightness_Temp_89H_Day` | Brightness Temperature (89H Ghz B Scan, Day, AMSR-E, Aqua) |
| `AMSRE_Brightness_Temp_89H_Night` | Brightness Temperature (89H Ghz B Scan, Night, AMSR-E, Aqua) |
| `AMSRE_Brightness_Temp_89V_Day` | Brightness Temperature (89V Ghz B Scan, Day, AMSR-E, Aqua) |
| `AMSRE_Brightness_Temp_89V_Night` | Brightness Temperature (89V Ghz B Scan, Night, AMSR-E, Aqua) |
| `GMI_Brightness_Temp_Asc` | Brightness Temperature (Ascending, GMI, GPM) |
| `TRMM_Brightness_Temp_Asc` | Brightness Temperature (Ascending, TMI, TRMM) |
| `VIIRS_NOAA20_Brightness_Temp_BandI5_Day` | Brightness Temperature (Band I5, Day, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Brightness_Temp_BandI5_Day` | Brightness Temperature (Band I5, Day, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Brightness_Temp_BandI5_Day` | Brightness Temperature (Band I5, Day, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_Brightness_Temp_BandI5_Night` | Brightness Temperature (Band I5, Night, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Brightness_Temp_BandI5_Night` | Brightness Temperature (Band I5, Night, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Brightness_Temp_BandI5_Night` | Brightness Temperature (Band I5, Night, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Brightness_Temp_Band31_Day` | Brightness Temperature (Band31, Day, MODIS, Aqua) |
| `MODIS_Terra_Brightness_Temp_Band31_Day` | Brightness Temperature (Band31, Day, MODIS, Terra) |
| `MODIS_Aqua_Brightness_Temp_Band31_Night` | Brightness Temperature (Band31, Night, MODIS, Aqua) |
| `MODIS_Terra_Brightness_Temp_Band31_Night` | Brightness Temperature (Band31, Night, MODIS, Terra) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_1` | Brightness Temperature (Channel 01, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_1` | Brightness Temperature (Channel 01, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_1` | Brightness Temperature (Channel 01, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_2` | Brightness Temperature (Channel 02, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_2` | Brightness Temperature (Channel 02, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_2` | Brightness Temperature (Channel 02, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_3` | Brightness Temperature (Channel 03, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_3` | Brightness Temperature (Channel 03, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_3` | Brightness Temperature (Channel 03, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_4` | Brightness Temperature (Channel 04, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_4` | Brightness Temperature (Channel 04, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_4` | Brightness Temperature (Channel 04, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_5` | Brightness Temperature (Channel 05, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_5` | Brightness Temperature (Channel 05, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_5` | Brightness Temperature (Channel 05, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_6` | Brightness Temperature (Channel 06, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_6` | Brightness Temperature (Channel 06, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_6` | Brightness Temperature (Channel 06, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_7` | Brightness Temperature (Channel 07, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_7` | Brightness Temperature (Channel 07, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_7` | Brightness Temperature (Channel 07, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_8` | Brightness Temperature (Channel 08, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_8` | Brightness Temperature (Channel 08, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_8` | Brightness Temperature (Channel 08, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_9` | Brightness Temperature (Channel 09, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_9` | Brightness Temperature (Channel 09, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_9` | Brightness Temperature (Channel 09, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_10` | Brightness Temperature (Channel 10, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_10` | Brightness Temperature (Channel 10, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_10` | Brightness Temperature (Channel 10, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_11` | Brightness Temperature (Channel 11, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_11` | Brightness Temperature (Channel 11, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_11` | Brightness Temperature (Channel 11, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_12` | Brightness Temperature (Channel 12, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_12` | Brightness Temperature (Channel 12, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_12` | Brightness Temperature (Channel 12, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_13` | Brightness Temperature (Channel 13, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_13` | Brightness Temperature (Channel 13, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_13` | Brightness Temperature (Channel 13, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_14` | Brightness Temperature (Channel 14, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_14` | Brightness Temperature (Channel 14, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_14` | Brightness Temperature (Channel 14, AMSU-A / NOAA-17) |
| `AMSUA_NOAA15_Brightness_Temp_Channel_15` | Brightness Temperature (Channel 15, AMSU-A / NOAA-15) |
| `AMSUA_NOAA16_Brightness_Temp_Channel_15` | Brightness Temperature (Channel 15, AMSU-A / NOAA-16) |
| `AMSUA_NOAA17_Brightness_Temp_Channel_15` | Brightness Temperature (Channel 15, AMSU-A / NOAA-17) |
| `GMI_Brightness_Temp_Dsc` | Brightness Temperature (Descending, GMI, GPM) |
| `TRMM_Brightness_Temp_Dsc` | Brightness Temperature (Descending, TMI, TRMM) |
| `CALIPSO_Imaging_Infrared_Radiometer_Brightness_Temperature_Day_CH3` | Brightness Temperature (L2, Day, 12.05um) |
| `CALIPSO_Imaging_Infrared_Radiometer_Brightness_Temperature_Night_CH3` | Brightness Temperature (L2, Night, 12.05um) |
| `CALIPSO_Imaging_Infrared_Radiometer_Brightness_Temperature_Difference_Day_CH2_CH3` | Brightness Temperature Difference (L2, Day, 10.60um-12.05um) |
| `CALIPSO_Imaging_Infrared_Radiometer_Brightness_Temperature_Difference_Day_CH1_CH3` | Brightness Temperature Difference (L2, Day, 8.65um-12.05um) |
| `CALIPSO_Imaging_Infrared_Radiometer_Brightness_Temperature_Difference_Night_CH2_CH3` | Brightness Temperature Difference (L2, Night, 10.60um-12.05um) |
| `CALIPSO_Imaging_Infrared_Radiometer_Brightness_Temperature_Difference_Night_CH1_CH3` | Brightness Temperature Difference (L2, Night, 8.65um-12.05um) |
| `AMSRU2_Sea_Ice_Brightness_Temp_6km_89H` | Brightness Temperature for Sea Ice (6km, 89H Ghz, AMSRU2, GCOM-W1) |
| `AMSRU2_Sea_Ice_Brightness_Temp_6km_89V` | Brightness Temperature for Sea Ice (6km, 89V Ghz, AMSRU2, GCOM-W1) |
| `AMSRE_Sea_Ice_Brightness_Temp_89H` | Brightness Temperature for Sea Ice (89H Ghz, AMSR-E, Aqua) |
| `AMSRUE_Sea_Ice_Brightness_Temp_89H` | Brightness Temperature for Sea Ice (89H Ghz, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRE_Sea_Ice_Brightness_Temp_89V` | Brightness Temperature for Sea Ice (89V Ghz, AMSR-E, Aqua) |
| `AMSRUE_Sea_Ice_Brightness_Temp_89V` | Brightness Temperature for Sea Ice (89V Ghz, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `OTD_OrbView1_Flash_Radiance` | Calibrated Flash Radiance (OTD / Microlab-1) |
| `DISCOVER-AQ_CA_P3B_Ozone` | California Ozone and Flight Track (Per Flight, P-3B Data System (PDS), NCAR-4, DISCOVER-AQ) |
| `GEDI_ISS_L3_Canopy_Height_Mean_RH100_201904-202010` | Canopy Height Mean (L3, RH100, 201904-202010, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_Mean_RH100_201904-202104` | Canopy Height Mean (L3, RH100, 201904-202104, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_Mean_RH100_201904-202108` | Canopy Height Mean (L3, RH100, 201904-202108, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_Mean_RH100_201904-202201` | Canopy Height Mean (L3, RH100, 201904-202201, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_Mean_RH100_201904-202303` | Canopy Height Mean (L3, RH100, 201904-202303, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_StdDev_RH100_201904-202010` | Canopy Height Standard Deviation (L3, RH100, 201904-202010, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_StdDev_RH100_201904-202104` | Canopy Height Standard Deviation (L3, RH100, 201904-202104, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_StdDev_RH100_201904-202108` | Canopy Height Standard Deviation (L3, RH100, 201904-202108, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_StdDev_RH100_201904-202201` | Canopy Height Standard Deviation (L3, RH100, 201904-202201, GEDI, ISS) |
| `GEDI_ISS_L3_Canopy_Height_StdDev_RH100_201904-202303` | Canopy Height Standard Deviation (L3, RH100, 201904-202303, GEDI, ISS) |
| `OCO-2_Carbon_Dioxide_Global_Mean_Difference` | Carbon Dioxide (Difference from Global Mean, OCO-2) |
| `OCO-3_Carbon_Dioxide_Global_Mean_Difference` | Carbon Dioxide (Difference from Global Mean, OCO-3) |
| `OCO-2_Carbon_Dioxide_Total_Column_Average` | Carbon Dioxide (Total Column Average, OCO-2) |
| `OCO-3_Carbon_Dioxide_Total_Column_Average` | Carbon Dioxide (Total Column Average, OCO-3) |
| `MLS_CO_215hPa_Day` | Carbon Monoxide (215 hPa, Day, MLS, Aura) |
| `MLS_CO_215hPa_Night` | Carbon Monoxide (215 hPa, Night, MLS, Aura) |
| `AIRS_L2_Carbon_Monoxide_500hPa_Volume_Mixing_Ratio_Day` | Carbon Monoxide (L2, 500 hPa, Day, AIRS, Aqua) |
| `AIRS_L2_Carbon_Monoxide_500hPa_Volume_Mixing_Ratio_Night` | Carbon Monoxide (L2, 500 hPa, Night, AIRS, Aqua) |
| `MOPITT_CO_Daily_Total_Column_L2` | Carbon Monoxide (L2, Daily, Total Column, MOPITT, Terra) |
| `MOPITT_CO_Daily_Surface_Mixing_Ratio_Day` | Carbon Monoxide (L3, Day, Daily, Surface Mixing Ratio, MOPITT, Terra) |
| `MOPITT_CO_Daily_Total_Column_Day` | Carbon Monoxide (L3, Day, Daily, Total Column, MOPITT, Terra) |
| `MOPITT_CO_Monthly_Surface_Mixing_Ratio_Day` | Carbon Monoxide (L3, Day, Monthly, Surface Mixing Ratio, MOPITT, Terra) |
| `MOPITT_CO_Monthly_Total_Column_Day` | Carbon Monoxide (L3, Day, Monthly, Total Column, MOPITT, Terra) |
| `MOPITT_CO_Daily_Surface_Mixing_Ratio_Night` | Carbon Monoxide (L3, Night, Daily, Surface Mixing Ratio, MOPITT, Terra) |
| `MOPITT_CO_Daily_Total_Column_Night` | Carbon Monoxide (L3, Night, Daily, Total Column, MOPITT, Terra) |
| `MOPITT_CO_Monthly_Surface_Mixing_Ratio_Night` | Carbon Monoxide (L3, Night, Monthly, Surface Mixing Ratio, MOPITT, Terra) |
| `MOPITT_CO_Monthly_Total_Column_Night` | Carbon Monoxide (L3, Night, Monthly, Total Column, MOPITT, Terra) |
| `MERRA2_Carbon_Monoxide_Emission_Monthly` | Carbon Monoxide Emission (Monthly, MERRA2) |
| `AIRS_L3_Carbon_Monoxide_500hPa_Volume_Mixing_Ratio_Daily_Day` | Carbon Monoxide Volume Mixing Ratio at 500hPa (L3, Daytime/Ascending, Daily, AIRS, Aqua) |
| `AIRS_L3_Carbon_Monoxide_500hPa_Volume_Mixing_Ratio_Monthly_Day` | Carbon Monoxide Volume Mixing Ratio at 500hPa (L3, Daytime/Ascending, Monthly, AIRS, Aqua) |
| `AIRS_L3_Carbon_Monoxide_500hPa_Volume_Mixing_Ratio_Daily_Night` | Carbon Monoxide Volume Mixing Ratio at 500hPa (L3, Nighttime/Descending, Daily, AIRS, Aqua) |
| `AIRS_L3_Carbon_Monoxide_500hPa_Volume_Mixing_Ratio_Monthly_Night` | Carbon Monoxide Volume Mixing Ratio at 500hPa (L3, Nighttime/Descending, Monthly, AIRS, Aqua) |
| `MODIS_Aqua_L2_Chlorophyll_A` | Chlorophyll A (L2, MODIS, Aqua) |
| `MODIS_Terra_L2_Chlorophyll_A` | Chlorophyll A (L2, MODIS, Terra) |
| `VIIRS_SNPP_L2_Chlorophyll_A` | Chlorophyll A (L2, VIIRS, Suomi NPP) |
| `MERIS_ENVISAT_Chlorophyll_a` | Chlorophyll a ( MERIS, ENVISAT) |
| `OCI_PACE_Chlorophyll_a` | Chlorophyll a (OCI, PACE) |
| `S3A_OLCI_Chlorophyll_a` | Chlorophyll a (OLCI, Sentinel-3A) |
| `S3B_OLCI_Chlorophyll_a` | Chlorophyll a (OLCI, Sentinel-3B) |
| `SEAWIFS_ORBVIEW-2_GAC_Chlorophyll_a` | Chlorophyll a (SeaWiFS) |
| `SEAWIFS_ORBVIEW-2_MLAC_Chlorophyll_a` | Chlorophyll a (SeaWiFS) |
| `VIIRS_NOAA20_Chlorophyll_a` | Chlorophyll a (VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Chlorophyll_a` | Chlorophyll a (VIIRS, NOAA-21) |
| `VIIRS_SNPP_Cirrus_Reflectance_SWIR_M11` | Cirrus Reflectance (SWIR, Band M11, VIIRS, Suomi NPP) |
| `VIIRS_SNPP_Cirrus_Reflectance_VIS_NIR` | Cirrus Reflectance (Visible and NIR, VIIRS, Suomi NPP) |
| `GOES-East_ABI_Band13_Clean_Infrared` | Clean Infrared (10.3 µm, Band 13, ABI, GOES-East) |
| `GOES-West_ABI_Band13_Clean_Infrared` | Clean Infrared (10.3 µm, Band 13, ABI, GOES-West) |
| `Himawari_AHI_Band13_Clean_Infrared` | Clean Infrared (10.3 µm, Band 13, AHI, Himawari) |
| `VIIRS_NOAA20_Clear_Sky_Confidence_Day` | Clear Sky Confidence (Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_Clear_Sky_Confidence_Day` | Clear Sky Confidence (Day, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_Clear_Sky_Confidence_Night` | Clear Sky Confidence (Night, VIIRS, NOAA-20) |
| `VIIRS_SNPP_Clear_Sky_Confidence_Night` | Clear Sky Confidence (Night, VIIRS, Suomi NPP) |
| `AIRS_L3_Clear_Sky_Outgoing_Longwave_Radiation_Daily_Day` | Clear Sky Outgoing Longwave Radiation (L3, Daytime/Ascending, Daily, AIRS, Aqua) |
| `AIRS_L3_Clear_Sky_Outgoing_Longwave_Radiation_Monthly_Day` | Clear Sky Outgoing Longwave Radiation (L3, Daytime/Ascending, Monthly, AIRS, Aqua) |
| `AIRS_L3_Clear_Sky_Outgoing_Longwave_Radiation_Daily_Night` | Clear Sky Outgoing Longwave Radiation (L3, Nighttime/Descending, Daily, AIRS, Aqua) |
| `AIRS_L3_Clear_Sky_Outgoing_Longwave_Radiation_Monthly_Night` | Clear Sky Outgoing Longwave Radiation (L3, Nighttime/Descending, Monthly, AIRS, Aqua) |
| `MODIS_Aqua_Cloud_Effective_Radius_16` | Cloud Effective Radius (1.6µm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Effective_Radius_16` | Cloud Effective Radius (1.6µm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Effective_Radius_16_PCL` | Cloud Effective Radius (1.6µm, PCL, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Effective_Radius_16_PCL` | Cloud Effective Radius (1.6µm, PCL, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Effective_Radius_1621` | Cloud Effective Radius (2.1µm, 1621 Algorithm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Effective_Radius_1621` | Cloud Effective Radius (2.1µm, 1621 Algorithm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Effective_Radius` | Cloud Effective Radius (2.1µm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Effective_Radius` | Cloud Effective Radius (2.1µm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Effective_Radius_PCL_1621` | Cloud Effective Radius (2.1µm, PCL, 1621 Algorithm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Effective_Radius_PCL_1621` | Cloud Effective Radius (2.1µm, PCL, 1621 Algorithm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Effective_Radius_PCL` | Cloud Effective Radius (2.1µm, PCL, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Effective_Radius_PCL` | Cloud Effective Radius (2.1µm, PCL, MODIS, Terra) |
| `MODIS_Terra_Cloud_Effective_Radius_37_PCL` | Cloud Effective Radius (3.7µm, PCL, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Effective_Radius_37` | Cloud Effective Radius (3.7µm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Effective_Radius_37` | Cloud Effective Radius (3.7µm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Effective_Radius_37_PCL` | Cloud Effective Radius (3.7µm, PCL, MODIS, Aqua) |
| `VIIRS_NOAA20_Cloud_Effective_Radius` | Cloud Effective Radius (VIIRS, NOAA-20) |
| `VIIRS_SNPP_Cloud_Effective_Radius` | Cloud Effective Radius (VIIRS, Suomi NPP) |
| `MODIS_Aqua_Cloud_Fraction_Day` | Cloud Fraction (Day, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Fraction_Day` | Cloud Fraction (Day, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Fraction_Night` | Cloud Fraction (Night, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Fraction_Night` | Cloud Fraction (Night, MODIS, Terra) |
| `SSMI_DMSP_F8_Cloud_Liquid_Water_Over_Oceans_Ascending` | Cloud Liquid Water (Ascending, Local AM, DMSP-F8 / SSMI) |
| `SSMI_DMSP_F10_Cloud_Liquid_Water_Over_Oceans_Ascending` | Cloud Liquid Water (Ascending, Local PM, DMSP-F10 / SSMI) |
| `SSMI_DMSP_F11_Cloud_Liquid_Water_Over_Oceans_Ascending` | Cloud Liquid Water (Ascending, Local PM, DMSP-F11 / SSMI) |
| `SSMI_DMSP_F13_Cloud_Liquid_Water_Over_Oceans_Ascending` | Cloud Liquid Water (Ascending, Local PM, DMSP-F13 / SSMI) |
| `SSMI_DMSP_F14_Cloud_Liquid_Water_Over_Oceans_Ascending` | Cloud Liquid Water (Ascending, Local PM, DMSP-F14 / SSMI) |
| `SSMI_DMSP_F15_Cloud_Liquid_Water_Over_Oceans_Ascending` | Cloud Liquid Water (Ascending, Local PM, DMSP-F15 / SSMI) |
| `SSMI_DMSP_F16_Cloud_Liquid_Water_Over_Oceans_Ascending` | Cloud Liquid Water (Ascending, Local PM, DMSP-F16 / SSMIS) |
| `SSMI_DMSP_F17_Cloud_Liquid_Water_Over_Oceans_Ascending` | Cloud Liquid Water (Ascending, Local PM, DMSP-F17 / SSMIS) |
| `SSMI_DMSP_F10_Cloud_Liquid_Water_Over_Oceans_Descending` | Cloud Liquid Water (Descending, Local AM, DMSP-F10 / SSMI) |
| `SSMI_DMSP_F11_Cloud_Liquid_Water_Over_Oceans_Descending` | Cloud Liquid Water (Descending, Local AM, DMSP-F11 / SSMI) |
| `SSMI_DMSP_F13_Cloud_Liquid_Water_Over_Oceans_Descending` | Cloud Liquid Water (Descending, Local AM, DMSP-F13 / SSMI) |
| `SSMI_DMSP_F14_Cloud_Liquid_Water_Over_Oceans_Descending` | Cloud Liquid Water (Descending, Local AM, DMSP-F14 / SSMI) |
| `SSMI_DMSP_F15_Cloud_Liquid_Water_Over_Oceans_Descending` | Cloud Liquid Water (Descending, Local AM, DMSP-F15 / SSMI) |
| `SSMI_DMSP_F16_Cloud_Liquid_Water_Over_Oceans_Descending` | Cloud Liquid Water (Descending, Local AM, DMSP-F16 / SSMIS) |
| `SSMI_DMSP_F17_Cloud_Liquid_Water_Over_Oceans_Descending` | Cloud Liquid Water (Descending, Local AM, DMSP-F17 / SSMIS) |
| `SSMI_DMSP_F8_Cloud_Liquid_Water_Over_Oceans_Descending` | Cloud Liquid Water (Descending, Local PM, DMSP-F8 / SSMI) |
| `AMSRU2_Cloud_Liquid_Water_Day` | Cloud Liquid Water Path ( Day, AMSRU2, GCOM-W1) |
| `AMSRU2_Cloud_Liquid_Water_Night` | Cloud Liquid Water Path ( Night, AMSRU2, GCOM-W1) |
| `AMSRUE_Cloud_Liquid_Water_Day` | Cloud Liquid Water Path (Day, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_L3_Cloud_Liquid_Water_Daily` | Cloud Liquid Water Path (L3, Daily, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_L3_Cloud_Liquid_Water_Monthly` | Cloud Liquid Water Path (L3, Monthly, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_L3_Cloud_Liquid_Water_Weekly` | Cloud Liquid Water Path (L3, Weekly, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRUE_Cloud_Liquid_Water_Night` | Cloud Liquid Water Path (Night, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `MODIS_Aqua_Cloud_Multi_Layer_Flag` | Cloud Multi Layer Flag (MODIS, Aqua) |
| `MODIS_Terra_Cloud_Multi_Layer_Flag` | Cloud Multi Layer Flag (MODIS, Terra) |
| `MODIS_Aqua_Cloud_Optical_Thickness_16` | Cloud Optical Thickness (1.6µm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Optical_Thickness_16` | Cloud Optical Thickness (1.6µm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Optical_Thickness_16_PCL` | Cloud Optical Thickness (1.6µm, PCL, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Optical_Thickness_16_PCL` | Cloud Optical Thickness (1.6µm, PCL, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Optical_Thickness_1621` | Cloud Optical Thickness (2.1µm, 1621 Algorithm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Optical_Thickness_1621` | Cloud Optical Thickness (2.1µm, 1621 Algorithm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Optical_Thickness` | Cloud Optical Thickness (2.1µm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Optical_Thickness` | Cloud Optical Thickness (2.1µm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Optical_Thickness_PCL_1621` | Cloud Optical Thickness (2.1µm, PCL, 1621 Algorithm, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Optical_Thickness_PCL_1621` | Cloud Optical Thickness (2.1µm, PCL, 1621 Algorithm, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Optical_Thickness_PCL` | Cloud Optical Thickness (2.1µm, PCL, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Optical_Thickness_PCL` | Cloud Optical Thickness (2.1µm, PCL, MODIS, Terra) |
| `VIIRS_NOAA20_Cloud_Optical_Thickness` | Cloud Optical Thickness (VIIRS, NOAA-20) |
| `VIIRS_SNPP_Cloud_Optical_Thickness` | Cloud Optical Thickness (VIIRS, Suomi NPP) |
| `MODIS_Aqua_Cloud_Phase_Infrared_Day` | Cloud Phase (Infrared, Day, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Phase_Infrared_Day` | Cloud Phase (Infrared, Day, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Phase_Infrared_Night` | Cloud Phase (Infrared, Night, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Phase_Infrared_Night` | Cloud Phase (Infrared, Night, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Phase_Optical_Properties` | Cloud Phase Optical Properties (MODIS, Aqua) |
| `MODIS_Terra_Cloud_Phase_Optical_Properties` | Cloud Phase Optical Properties (MODIS, Terra) |
| `OMI_Cloud_Pressure` | Cloud Pressure (OMI, Aura) |
| `MISR_Cloud_Stereo_Height_Histogram_Bin_0.5km_Monthly` | Cloud Stereo Height (No Wind Correction, &lt; 0.5 km, Monthly, MISR, Terra) |
| `MISR_Cloud_Stereo_Height_Histogram_Bin_1.5-2.0km_Monthly` | Cloud Stereo Height (No Wind Correction, 1.5 - 2.0 km, Monthly, MISR, Terra) |
| `MODIS_Aqua_Cloud_Top_Height_Day` | Cloud Top Height (Day, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Top_Height_Day` | Cloud Top Height (Day, MODIS, Terra) |
| `VIIRS_NOAA20_Cloud_Top_Height_Day` | Cloud Top Height (Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_Cloud_Top_Height_Day` | Cloud Top Height (Day, VIIRS, Suomi NPP) |
| `AIRS_L2_Cloud_Top_Height_Day` | Cloud Top Height (L2, Day, AIRS, Aqua) |
| `AIRS_L2_Cloud_Top_Height_Night` | Cloud Top Height (L2, Night, AIRS, Aqua) |
| `MODIS_Aqua_Cloud_Top_Height_Night` | Cloud Top Height (Night, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Top_Height_Night` | Cloud Top Height (Night, MODIS, Terra) |
| `VIIRS_NOAA20_Cloud_Top_Height_Night` | Cloud Top Height (Night, VIIRS, NOAA-20) |
| `VIIRS_SNPP_Cloud_Top_Height_Night` | Cloud Top Height (Night, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Cloud_Top_Pressure_Day` | Cloud Top Pressure (Day, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Top_Pressure_Day` | Cloud Top Pressure (Day, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Top_Pressure_Night` | Cloud Top Pressure (Night, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Top_Pressure_Night` | Cloud Top Pressure (Night, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Top_Temp_Day` | Cloud Top Temperature (Day, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Top_Temp_Day` | Cloud Top Temperature (Day, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Top_Temp_Night` | Cloud Top Temperature (Night, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Top_Temp_Night` | Cloud Top Temperature (Night, MODIS, Terra) |
| `MODIS_Aqua_Cloud_Water_Path` | Cloud Water Path (MODIS, Aqua) |
| `MODIS_Terra_Cloud_Water_Path` | Cloud Water Path (MODIS, Terra) |
| `MODIS_Aqua_Cloud_Water_Path_PCL` | Cloud Water Path (PCL, MODIS, Aqua) |
| `MODIS_Terra_Cloud_Water_Path_PCL` | Cloud Water Path (PCL, MODIS, Terra) |
| `TEMPO_L2_Cloud_Cloud_Fraction_Total_Granule` | Clouds (L2, Cloud Fraction Total, Subdaily, TEMPO) |
| `TEMPO_L2_Cloud_Cloud_Pressure_Total_Granule` | Clouds (L2, Cloud Pressure Total, Subdaily, TEMPO) |
| `TEMPO_L3_Cloud_Cloud_Fraction_Total` | Clouds (L3, Cloud Fraction Total, Subdaily, TEMPO) |
| `TEMPO_L3_Cloud_Cloud_Pressure_Total` | Clouds (L3, Cloud Pressure Total, Subdaily, TEMPO) |
| `Coastlines_15m` | Coastlines (15m, OSM) |
| `Coastlines` | Coastlines (OSM) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_AA` | Color Radiance (Aa, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_AA` | Color Radiance (Aa, RGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_AF` | Color Radiance (Af, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_AF` | Color Radiance (Af, RGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_AN` | Color Radiance (An, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_AN` | Color Radiance (An, RGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_BA` | Color Radiance (Ba, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_BA` | Color Radiance (Ba, RGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_BF` | Color Radiance (Bf, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_BF` | Color Radiance (Bf, RGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_CA` | Color Radiance (Ca, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_CA` | Color Radiance (Ca, RGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_CF` | Color Radiance (Cf, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_CF` | Color Radiance (Cf, RGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_DA` | Color Radiance (Da, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_DA` | Color Radiance (Da, RGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_NGB_DF` | Color Radiance (Df, NGB, MISR, Terra) |
| `MISR_AM1_Ellipsoid_Radiance_RGB_DF` | Color Radiance (Df, RGB, MISR, Terra) |
| `DISCOVER-AQ_CO_P3B_Ozone` | Colorado Ozone and Flight Track (Per Flight, P-3B Data System (PDS), NCAR-4, DISCOVER-AQ) |
| `AMSRE_Columnar_Water_Vapor_Day` | Columnar Water Vapor (Day, AMSR-E, Aqua) |
| `AMSRU2_Columnar_Water_Vapor_Day` | Columnar Water Vapor (Day, AMSRU2, GCOM-W1) |
| `AMSRUE_Columnar_Water_Vapor_Day` | Columnar Water Vapor (Day, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRE_Columnar_Water_Vapor_Night` | Columnar Water Vapor (Night, AMSR-E, Aqua) |
| `AMSRU2_Columnar_Water_Vapor_Night` | Columnar Water Vapor (Night, AMSRU2, GCOM-W1) |
| `AMSRUE_Columnar_Water_Vapor_Night` | Columnar Water Vapor (Night, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `MERRA2_Convective_Rainwater_Source_700hPa_Monthly` | Convective Rainwater Source at 700hPa (Monthly, MERRA2) |
| `SMAP_L3_Passive_Brightness_Temp_H` | Corrected Brightness Temperature (L3, Passive, H Polarization, Radiometer, SMAP) |
| `SMAP_L3_Passive_Brightness_Temp_V` | Corrected Brightness Temperature (L3, Passive, V Polarization, Radiometer, SMAP) |
| `MODIS_Terra_CorrectedReflectance_Bands367` | Corrected Reflectance (Bands 3-6-7, MODIS, Terra) |
| `MODIS_Aqua_CorrectedReflectance_Bands721` | Corrected Reflectance (Bands 7-2-1, MODIS, Aqua) |
| `MODIS_Terra_CorrectedReflectance_Bands721` | Corrected Reflectance (Bands 7-2-1, MODIS, Terra) |
| `VIIRS_NOAA20_CorrectedReflectance_BandsM11-I2-I1` | Corrected Reflectance (Bands M11-I2-I1, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_CorrectedReflectance_BandsM11-I2-I1` | Corrected Reflectance (Bands M11-I2-I1, VIIRS, NOAA-21) |
| `VIIRS_NOAA20_CorrectedReflectance_BandsM3-I3-M11` | Corrected Reflectance (Bands M3-I3-M11, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_CorrectedReflectance_BandsM3-I3-M11` | Corrected Reflectance (Bands M3-I3-M11, VIIRS, NOAA-21) |
| `VIIRS_NOAA20_CorrectedReflectance_BandsM11-I2-I1_Granule` | Corrected Reflectance (M11-I2-I1, Granules, VIIRS, NOAA-20) |
| `VIIRS_SNPP_CorrectedReflectance_BandsM11-I2-I1_Granule` | Corrected Reflectance (M11-I2-I1, Granules, VIIRS, Suomi NPP) |
| `VIIRS_SNPP_CorrectedReflectance_BandsM11-I2-I1` | Corrected Reflectance (M11-I2-I1, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_CorrectedReflectance_BandsM3-I3-M11_Granule` | Corrected Reflectance (M3-I3-M11, Granules, VIIRS, NOAA-20) |
| `VIIRS_SNPP_CorrectedReflectance_BandsM3-I3-M11_Granule` | Corrected Reflectance (M3-I3-M11, Granules, VIIRS, Suomi NPP) |
| `VIIRS_SNPP_CorrectedReflectance_BandsM3-I3-M11` | Corrected Reflectance (M3-I3-M11, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_CorrectedReflectance_TrueColor_Granule` | Corrected Reflectance (True Color, Granules, VIIRS, NOAA-20) |
| `VIIRS_SNPP_CorrectedReflectance_TrueColor_Granule` | Corrected Reflectance (True Color, Granules, VIIRS, Suomi NPP) |
| `HARP2_PACE_True_Color` | Corrected Reflectance (True Color, HARP2, PACE) |
| `MODIS_Aqua_CorrectedReflectance_TrueColor` | Corrected Reflectance (True Color, MODIS, Aqua) |
| `MODIS_Terra_CorrectedReflectance_TrueColor` | Corrected Reflectance (True Color, MODIS, Terra) |
| `OCI_PACE_True_Color` | Corrected Reflectance (True Color, OCI, PACE) |
| `SPEXONE_PACE_True_Color` | Corrected Reflectance (True Color, SPEXone, PACE) |
| `VIIRS_NOAA20_CorrectedReflectance_TrueColor` | Corrected Reflectance (True Color, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_CorrectedReflectance_TrueColor` | Corrected Reflectance (True Color, VIIRS, NOAA-21) |
| `VIIRS_SNPP_CorrectedReflectance_TrueColor` | Corrected Reflectance (True Color, VIIRS, Suomi NPP) |
| `Agricultural_Lands_Croplands_2000` | Croplands (Global Agricultural Lands, 2000) |
| `NDH_Cyclone_Proportional_Economic_Loss_Risk_Deciles_2000` | Cyclone Hazard: Economic Risk (Global Cyclone Proportional Economic Loss Risk Deciles, 2000) |
| `NDH_Cyclone_Hazard_Frequency_Distribution_1980-2000` | Cyclone Hazard: Frequency and Distribution (Global Cyclone Hazard Frequency and Distribution, 1979-2000) |
| `NDH_Cyclone_Mortality_Risks_Distribution_2000` | Cyclone Hazard: Mortality Risk (Global Cyclone Mortality Risks and Distribution, 2000) |
| `MISR_Directional_Hemispherical_Reflectance_Average_Natural_Color_Monthly` | DHR Average (Monthly, Natural Color, MISR, Terra) |
| `OLS_DMSP_F10_Digital_Derived_Lightning` | DMSP-F10 OLS Digital Dervied Lightning (OLS / DMSP-F10) |
| `OLS_DMSP_F12_Digital_Derived_Lightning` | DMSP-F12 OLS Digital Dervied Lightning (OLS / DMSP-F12) |
| `GRanD_Dams` | Dams (Global Reservoir and Dam Database) |
| `MODIS_Aqua_Angstrom_Exponent_Ocean` | Dark Target Aerosol Angstrom Exponent (Ocean, MODIS, Aqua) |
| `MODIS_Terra_Angstrom_Exponent_Ocean` | Dark Target Aerosol Angstrom Exponent (Ocean, MODIS, Terra) |
| `VIIRS_NOAA20_Angstrom_Exponent_Dark_Target_Ocean` | Dark Target Aerosol Angstrom Exponent (Ocean, VIIRS, NOAA-20) |
| `VIIRS_SNPP_Angstrom_Exponent_Dark_Target_Ocean` | Dark Target Aerosol Angstrom Exponent (Ocean, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Aerosol` | Dark Target Aerosol Optical Depth (Land and Ocean, MODIS, Aqua) |
| `MODIS_Terra_Aerosol` | Dark Target Aerosol Optical Depth (Land and Ocean, MODIS, Terra) |
| `VIIRS_NOAA20_AOD_Dark_Target_Land_Ocean` | Dark Target Aerosol Optical Depth (Land and Ocean, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_AOD_Dark_Target_Land_Ocean` | Dark Target Aerosol Optical Depth (Land and Ocean, VIIRS, NOAA-21) |
| `VIIRS_SNPP_AOD_Dark_Target_Land_Ocean` | Dark Target Aerosol Optical Depth (Land and Ocean, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Data_No_Data` | Data/No Data Mask (Day, MODIS, Aqua) |
| `MODIS_Terra_Data_No_Data` | Data/No Data Mask (Day, MODIS, Terra) |
| `VIIRS_NOAA20_DayNightBand` | Day/Night Band (VIIRS, NOAA-20) |
| `VIIRS_NOAA21_DayNightBand` | Day/Night Band (VIIRS, NOAA-21) |
| `VIIRS_SNPP_DayNightBand` | Day/Night Band (VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_Angstrom_Exponent_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Angstrom Exponent (Land and Ocean, VIIRS, NOAA-20) |
| `VIIRS_NOAA20_Angstrom_Exponent_Deep_Blue_Best_Estimate` | Deep Blue Aerosol Angstrom Exponent (Land and Ocean, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Angstrom_Exponent_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Angstrom Exponent (Land and Ocean, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Angstrom_Exponent_Deep_Blue_Best_Estimate` | Deep Blue Aerosol Angstrom Exponent (Land and Ocean, VIIRS, Suomi NPP) |
| `VIIRS_SNPP_Angstrom_Exponent_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Angstrom Exponent (Land and Ocean, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Angstrom_Exponent_Land` | Deep Blue Aerosol Angstrom Exponent (Land, MODIS, Aqua) |
| `MODIS_Terra_Angstrom_Exponent_Land` | Deep Blue Aerosol Angstrom Exponent (Land, MODIS, Terra) |
| `VIIRS_NOAA20_AOD_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Optical Depth (Land and Ocean, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_AOD_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Optical Depth (Land and Ocean, VIIRS, NOAA-21) |
| `VIIRS_SNPP_AOD_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Optical Depth (Land and Ocean, VIIRS, Suomi NPP) |
| `MODIS_Aqua_AOD_Deep_Blue_Land` | Deep Blue Aerosol Optical Depth (Land, MODIS, Aqua) |
| `MODIS_Terra_AOD_Deep_Blue_Land` | Deep Blue Aerosol Optical Depth (Land, MODIS, Terra) |
| `VIIRS_NOAA20_AOT_Deep_Blue_Best_Estimate` | Deep Blue Aerosol Optical Thickness (Land and Ocean, VIIRS, NOAA-20) |
| `VIIRS_SNPP_AOT_Deep_Blue_Best_Estimate` | Deep Blue Aerosol Optical Thickness (Land and Ocean, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_Aerosol_Type_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Type (Land and Ocean, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Aerosol_Type_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Type (Land and Ocean, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Aerosol_Type_Deep_Blue_Land_Ocean` | Deep Blue Aerosol Type (Land and Ocean, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_Aerosol_Type_Deep_Blue_Best_Estimate` | Deep Blue Aerosol Type (VIIRS, NOAA-20) |
| `VIIRS_SNPP_Aerosol_Type_Deep_Blue_Best_Estimate` | Deep Blue Aerosol Type (VIIRS, Suomi NPP) |
| `CERES_Combined_Surface_Shortwave_Flux_Diffuse_All_Sky_Daily` | Diffuse Shortwave Surface Flux (Daily, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Diffuse_Clear_Sky_Daily` | Diffuse Shortwave Surface Flux (Daily, Clear-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Diffuse_All_Sky_Monthly` | Diffuse Shortwave Surface Flux (Monthly, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Diffuse_Clear_Sky_Monthly` | Diffuse Shortwave Surface Flux (Monthly, Clear-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Terra_Surface_Shortwave_Flux_Diffuse_All_Sky_Monthly` | Diffuse Shortwave Surface Flux (Monthly, Direct, All-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Shortwave_Flux_Diffuse_Clear_Sky_Monthly` | Diffuse Shortwave Surface Flux (Monthly, Direct, Clear-Sky, CERES, Aqua+Terra) |
| `ASTER_GDEM_Color_Index` | Digital Elevation Model (Color Index, ASTER, Terra) |
| `SRTM_Color_Index` | Digital Elevation Model (Color Index, SRTM) |
| `ASTER_GDEM_Color_Shaded_Relief` | Digital Elevation Model (Color Shaded Relief, ASTER, Terra) |
| `ASTER_GDEM_Greyscale_Shaded_Relief` | Digital Elevation Model (Greyscale Shaded Relief, ASTER, Terra) |
| `CERES_Combined_Surface_Shortwave_Flux_Direct_All_Sky_Daily` | Direct Shortwave Surface Flux (Daily, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Direct_Clear_Sky_Daily` | Direct Shortwave Surface Flux (Daily, Clear-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Direct_All_Sky_Monthly` | Direct Shortwave Surface Flux (Monthly, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Direct_Clear_Sky_Monthly` | Direct Shortwave Surface Flux (Monthly, Clear-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Terra_Surface_Shortwave_Flux_Direct_All_Sky_Monthly` | Direct Shortwave Surface Flux (Monthly, Direct, All-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Shortwave_Flux_Direct_Clear_Sky_Monthly` | Direct Shortwave Surface Flux (Monthly, Direct, Clear-Sky, CERES, Aqua+Terra) |
| `SMAP_L3_Active_Passive_Brightness_Temp_H` | Disaggregated Brightness Temperature (L3, Active/Passive, H Polarization, Radar/Radiometer, SMAP) |
| `SMAP_L3_Active_Passive_Brightness_Temp_V` | Disaggregated Brightness Temperature (L3, Active/Passive, V Polarization, Radar/Radiometer, SMAP) |
| `NDH_Drought_Hazard_Frequency_Distribution_1980-2000` | Drought Hazard (Global Drought Hazard Frequency and Distribution, 1980-2000) |
| `NDH_Drought_Proportional_Economic_Loss_Risk_Deciles_2000` | Drought Hazard: Economic Risk (Global Drought Proportional Economic Loss Risk Deciles, 2000) |
| `NDH_Drought_Mortality_Risks_Distribution_2000` | Drought Hazard: Mortality Risk (Global Drought Mortality Risks and Distribution, 2000) |
| `GOES-East_ABI_Dust` | Dust (ABI, GOES-East) |
| `GOES-West_ABI_Dust` | Dust (ABI, GOES-West) |
| `AIRS_L2_Dust_Score_Day` | Dust Score (L2, Day, AIRS, Aqua) |
| `AIRS_L2_Dust_Score_Night` | Dust Score (L2, Night, AIRS, Aqua) |
| `MERRA2_Dust_Surface_Mass_Concentration_Monthly` | Dust Surface Mass Concentration (Monthly, MERRA2) |
| `MERRA2_Dust_Surface_Mass_Concentration_PM25_Monthly` | Dust Surface Mass Concentration (Monthly, Particulate Matter 2.5 µm, v5.12.4, Standard, MERRA2) |
| `OPERA_L3_Dynamic_Surface_Water_Extent-HLS` | Dynamic Surface Water Extent (Best, OPERA_L3_DSWx-HLS) |
| `OPERA_L3_Dynamic_Surface_Water_Extent-Sentinel-1` | Dynamic Surface Water Extent (Best, OPERA_L3_DSWx-S1) |
| `VIIRS_CityLights_2012` | Earth at Night (2012, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_EVI_16Day` | Enhanced Vegetation Index (16-Day, MODIS, Aqua) |
| `MODIS_Terra_L3_EVI_16Day` | Enhanced Vegetation Index (16-Day, MODIS, Terra) |
| `VIIRS_NOAA20_L3_EVI_16Day` | Enhanced Vegetation Index (L3, 16-Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_EVI_16Day` | Enhanced Vegetation Index (L3, 16-Day, VIIRS, Suomi NPP) |
| `MODIS_Terra_L3_EVI_Monthly` | Enhanced Vegetation Index (L3, Monthly, MODIS, Terra) |
| `VIIRS_NOAA20_L3_EVI_Monthly` | Enhanced Vegetation Index (L3, Monthly, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_EVI_Monthly` | Enhanced Vegetation Index (L3, Monthly, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_EVI_Monthly` | Enhanced Vegetation Index (Monthly, MODIS, Aqua) |
| `MODIS_Terra_EVI_8Day` | Enhanced Vegetation Index (rolling 8-Day, MODIS, Terra) |
| `VIIRS_NOAA20_EVI_8Day` | Enhanced Vegetation Index (rolling 8-day, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_EVI_8Day` | Enhanced Vegetation Index (rolling 8-day, VIIRS, NOAA-21) |
| `VIIRS_SNPP_EVI_8Day` | Enhanced Vegetation Index (rolling 8-day, VIIRS, Suomi NPP) |
| `OMI_UV_Erythemal_Daily_Dose` | Erythemal Daily Dose (Local Noon, OMI, Aura) |
| `OMI_UV_Erythemal_Dose_Rate` | Erythemal Dose Rate (Local Noon, OMI, Aura) |
| `Estimated_Net_Migration_1970-1980` | Estimated Net Migration by Decade (1970-1980) |
| `Estimated_Net_Migration_1980-1990` | Estimated Net Migration by Decade (1980-1990) |
| `Estimated_Net_Migration_1990-2000` | Estimated Net Migration by Decade (1990-2000) |
| `MERRA2_Evaporation_from_Turbulence_Monthly` | Evaporation from Turbulence (Monthly, MERRA2) |
| `MERRA2_Evaporation_Land_Monthly` | Evaporation over Land (Monthly, MERRA2) |
| `SMAP_L1_Passive_Faraday_Rotation_Aft` | Faraday Rotation Angle (L1, Passive, Aft, Radiometer, SMAP) |
| `SMAP_L1_Passive_Faraday_Rotation_Fore` | Faraday Rotation Angle (L1, Passive, Fore, Radiometer, SMAP) |
| `GOES-East_ABI_FireTemp` | Fire Temperature ( ABI, GOES-East) |
| `GOES-West_ABI_FireTemp` | Fire Temperature ( ABI, GOES-West) |
| `LIS_ISS_Flash_Count` | Flash Count (LIS / ISS) |
| `LIS_ISS_Flash_Radiance` | Flash Radiance (LIS / ISS) |
| `LIS_TRMM_Flash_Radiance` | Flash Radiance (LIS / TRMM) |
| `TRACER-AQ_G-V_Flight_Track` | Flight Track (Per Flight, Aircraft GPS and Navigation Systems, NASA JSC-GV, TRACER-AQ) |
| `ACTIVATE_King_Air_Flight_Track` | Flight Track (Per Flight, Applanix, ACTIVATE, NASA King Air) |
| `KORUS-AQ_B-200_Flight_Track` | Flight Track (Per Flight, Applanix, Beechcraft King Air B-200, KORUS-AQ) |
| `ASIA-AQ_G-III_Flight_Track` | Flight Track (Per Flight, Applanix, NASA LaRC G-III) |
| `STAQS_G-III_Flight_Track` | Flight Track (Per Flight, Applanix, NASA LaRC G-III, STAQS) |
| `PACE-PAX_ER-2_Flight_Track` | Flight Track (Per Flight, ER-2 navigation systems, NASA ER-2, PACE-PAX) |
| `STAQS_G-V_Flight_Track` | Flight Track (Per Flight, IWG1, NASA JSC-GV, STAQS) |
| `ARCSIX_G-III_Flight_Track` | Flight Track (Per Flight, IWG1, NASA LaRC G-III, ARCSIX) |
| `ARCSIX_P-3B_Flight_Track` | Flight Track (Per Flight, LandMark20/UNS-1Fw Flight Management System, NASA P-3B, ARCSIX) |
| `ARCSIX_SPEC-Learjet_Flight_Track` | Flight Track (Per Flight, M300, SPEC-Learjet, ARCSIX) |
| `PACE-PAX_CIRPAS-TO_Flight_Track` | Flight Track (Per Flight, NPS CIRPAS facility instruments, CIRPAS Twin Otter, PACE-PAX) |
| `MODIS_Combined_Flood_1-Day` | Flood (1-Day Window, MODIS, Terra + Aqua) |
| `VIIRS_Combined_Flood_1-Day` | Flood (1-Day Window, VIIRS, NOAA-20 + NOAA-21) |
| `MODIS_Combined_Flood_2-Day` | Flood (2-Day Window, MODIS, Terra + Aqua) |
| `VIIRS_Combined_Flood_2-Day` | Flood (2-Day Window, VIIRS, NOAA-20 + NOAA-21) |
| `MODIS_Combined_Flood_3-Day` | Flood (3-Day Window, MODIS, Terra + Aqua) |
| `VIIRS_Combined_Flood_3-Day` | Flood (3-Day Window, VIIRS, NOAA-20 + NOAA-21) |
| `NDH_Flood_Hazard_Frequency_Distribution_1985-2003` | Flood Hazard (Global Flood Hazard Frequency and Distribution, 1985-2003) |
| `NDH_Flood_Proportional_Economic_Loss_Risk_Deciles_2000` | Flood Hazard: Economic Risk (Global Flood Proportional Economic Loss Risk Deciles, 2000) |
| `NDH_Flood_Mortality_Risks_Distribution_2000` | Flood Hazard: Mortality Risk (Global Flood Mortality Risks and Distribution, 2000) |
| `TEMPO_L2_Formaldehyde_Vertical_Column_Granule` | Formaldehyde (L2, Vertical Column, Subdaily, TEMPO) |
| `TEMPO_L3_Formaldehyde_Vertical_Column` | Formaldehyde (L3, Vertical Column, Subdaily, TEMPO) |
| `MODIS_Combined_L4_FPAR_4Day` | Fraction of Photosynthetically Active Radiation (L4, 4-Day, MODIS, Aqua+Terra) |
| `MODIS_Aqua_L4_FPAR_8Day` | Fraction of Photosynthetically Active Radiation (L4, 8-Day, MODIS, Aqua) |
| `MODIS_Combined_L4_FPAR_8Day` | Fraction of Photosynthetically Active Radiation (L4, 8-Day, MODIS, Aqua+Terra) |
| `MODIS_Terra_L4_FPAR_8Day` | Fraction of Photosynthetically Active Radiation (L4, 8-Day, MODIS, Terra) |
| `VIIRS_NOAA20_L4_FPAR_8Day` | Fraction of Photosynthetically Active Radiation (L4, 8-Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L4_FPAR_8Day` | Fraction of Photosynthetically Active Radiation (L4, 8-Day, VIIRS, Suomi NPP) |
| `MEaSUREs_Daily_Landscape_Freeze_Thaw_AMSRE` | Freeze Thaw (Daily Landscape, AMSR-E, MEaSUREs) |
| `MEaSUREs_Daily_Landscape_Freeze_Thaw_SSMI` | Freeze Thaw (Daily Landscape, SSMI, MEaSUREs) |
| `SMAP_L3_Passive_Enhanced_Day_Freeze_Thaw` | Freeze/Thaw (L3, Passive Enhanced, Day, Radiometer, SMAP) |
| `SMAP_L3_Passive_Enhanced_Night_Freeze_Thaw` | Freeze/Thaw (L3, Passive Enhanced, Night, Radiometer, SMAP) |
| `SMAP_L3_Passive_Day_Freeze_Thaw` | Freeze/Thaw (L3, Passive, Day, Radiometer, SMAP) |
| `SMAP_L3_Passive_Night_Freeze_Thaw` | Freeze/Thaw (L3, Passive, Night, Radiometer, SMAP) |
| `VIIRS_CrIS_NOAA20_BT_Band33_Fusion_Day` | Fusion Brightness Temperature Band 33 (Day, VIIRS+CrIS, NOAA-20) |
| `VIIRS_CrIS_SNPP_BT_Band33_Fusion_Day` | Fusion Brightness Temperature Band 33 (Day, VIIRS+CrIS, Suomi NPP) |
| `VIIRS_CrIS_NOAA20_BT_Band33_Fusion_Night` | Fusion Brightness Temperature Band 33 (Night, VIIRS+CrIS, NOAA-20) |
| `VIIRS_CrIS_SNPP_BT_Band33_Fusion_Night` | Fusion Brightness Temperature Band 33 (Night, VIIRS+CrIS, Suomi NPP) |
| `VIIRS_NOAA20_GapFilled_BRDF_Corrected_DayNightBand_Radiance` | Gap-Filled BRDF Corrected Radiance (Day/Night Band, NOAA-20) |
| `VIIRS_NOAA21_GapFilled_BRDF_Corrected_DayNightBand_Radiance` | Gap-Filled BRDF Corrected Radiance (Day/Night Band, NOAA-21) |
| `VIIRS_SNPP_GapFilled_BRDF_Corrected_DayNightBand_Radiance` | Gap-Filled BRDF Corrected Radiance (Day/Night Band, VIIRS, Suomi NPP) |
| `GOES-East_ABI_GeoColor` | Geo Color ( ABI, GOES-East) |
| `GOES-West_ABI_GeoColor` | Geo Color ( ABI, GOES-West) |
| `Graticule_15m` | Graticule (15m) |
| `MODIS_Aqua_L4_Gross_Primary_Productivity_8Day` | Gross Primary Production (L4, 8-Day, MODIS, Aqua) |
| `MODIS_Terra_L4_Gross_Primary_Productivity_8Day` | Gross Primary Production (L4, 8-Day, MODIS, Terra) |
| `VIIRS_NOAA20_L4_Gross_Primary_Productivity_8Day` | Gross Primary Production (L4, 8-Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L4_Gross_Primary_Productivity_8Day` | Gross Primary Production (L4, 8-Day, VIIRS, Suomi NPP) |
| `SMAP_L4_Mean_Gross_Primary_Productivity` | Gross Primary Production (L4, 9 km Grid Cell Mean, Model Value-Added, SMAP) |
| `GEDI_ISS_L3_Elevation_Mean_Lowest_Mode_201904-202010` | Ground Elevation Mean (L3, Lowest Mode, 201904-202010, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_Mean_Lowest_Mode_201904-202104` | Ground Elevation Mean (L3, Lowest Mode, 201904-202104, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_Mean_Lowest_Mode_201904-202108` | Ground Elevation Mean (L3, Lowest Mode, 201904-202108, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_Mean_Lowest_Mode_201904-202201` | Ground Elevation Mean (L3, Lowest Mode, 201904-202201, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_Mean_Lowest_Mode_201904-202303` | Ground Elevation Mean (L3, Lowest Mode, 201904-202303, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_StdDev_Lowest_Mode_201904-202010` | Ground Elevation Standard Deviation (L3, Lowest Mode, 201904-202010, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_StdDev_Lowest_Mode_201904-202104` | Ground Elevation Standard Deviation (L3, Lowest Mode, 201904-202104, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_StdDev_Lowest_Mode_201904-202108` | Ground Elevation Standard Deviation (L3, Lowest Mode, 201904-202108, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_StdDev_Lowest_Mode_201904-202201` | Ground Elevation Standard Deviation (L3, Lowest Mode, 201904-202201, GEDI, ISS) |
| `GEDI_ISS_L3_Elevation_StdDev_Lowest_Mode_201904-202303` | Ground Elevation Standard Deviation (L3, Lowest Mode, 201904-202303, GEDI, ISS) |
| `Ground_Level_Nitrogen_Dioxide_3_Year_Running_Mean_1996-1998` | Ground-Level NO2 (Global 3-Year Running Mean, 1996-1998, GOME, SCIAMACHY and GOME-2) |
| `Ground_Level_Nitrogen_Dioxide_3_Year_Running_Mean_2010-2012` | Ground-Level NO2 (Global 3-Year Running Mean, 2010-2012, GOME, SCIAMACHY and GOME-2) |
| `SMAP_L4_Mean_Heterotrophic_Respiration` | Heterotrophic Respiration (L4, 9 km Grid Cell Mean, Model Value-Added, SMAP) |
| `Landsat_Human_Built-up_And_Settlement_Extent` | Human Built-up And Settlement Extent (Global Human Built-up And Settlement Extent (HBASE) Dataset From Landsat, 2010) |
| `Human_Footprint_1995-2004` | Human Footprint (Global Human Footprint, 1995-2004) |
| `MERRA2_ISCCP_Cloud_Albedo_Monthly` | ISCCP Cloud Albedo (Monthly, MERRA2) |
| `MODIS_Aqua_Ice_Surface_Temp_Day` | Ice Surface Temperature (Day, MODIS, Aqua) |
| `MODIS_Terra_Ice_Surface_Temp_Day` | Ice Surface Temperature (Day, MODIS, Terra) |
| `VIIRS_NOAA20_Ice_Surface_Temp_Day` | Ice Surface Temperature (Day, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Ice_Surface_Temp_Day` | Ice Surface Temperature (Day, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Ice_Surface_Temp_Day` | Ice Surface Temperature (Day, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_Ice_Surface_Temp_Daily_Day` | Ice Surface Temperature (L3, Daily, Day, MODIS, Aqua) |
| `MODIS_Terra_L3_Ice_Surface_Temp_Daily_Day` | Ice Surface Temperature (L3, Daily, Day, MODIS, Terra) |
| `VIIRS_NOAA20_L3_Ice_Surface_Temp_Daily_Day` | Ice Surface Temperature (L3, Daily, Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Ice_Surface_Temp_Daily_Day` | Ice Surface Temperature (L3, Daily, Day, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_Ice_Surface_Temp_Daily_Night` | Ice Surface Temperature (L3, Daily, Night, MODIS, Aqua) |
| `MODIS_Terra_L3_Ice_Surface_Temp_Daily_Night` | Ice Surface Temperature (L3, Daily, Night, MODIS, Terra) |
| `VIIRS_NOAA20_L3_Ice_Surface_Temp_Daily_Night` | Ice Surface Temperature (L3, Daily, Night, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Ice_Surface_Temp_Daily_Night` | Ice Surface Temperature (L3, Daily, Night, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Ice_Surface_Temp_Night` | Ice Surface Temperature (Night, MODIS, Aqua) |
| `MODIS_Terra_Ice_Surface_Temp_Night` | Ice Surface Temperature (Night, MODIS, Terra) |
| `VIIRS_NOAA20_Ice_Surface_Temp_Night` | Ice Surface Temperature (Night, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Ice_Surface_Temp_Night` | Ice Surface Temperature (Night, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Ice_Surface_Temp_Night` | Ice Surface Temperature (Night, VIIRS, Suomi NPP) |
| `Landsat_Global_Man-made_Impervious_Surface` | Impervious Surface Percentage (Global Man-made Impervious Surface (GMIS) Dataset From Landsat, 2010) |
| `MERRA2_Incident_Shortwave_Over_Land_Monthly` | Incident Shortwave Over Land (Monthly, MERRA2) |
| `CERES_EBAF_TOA_Incoming_Solar_Flux_Monthly` | Incoming Solar Flux (Monthly, Energy Balanced and Filled, CERES, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Longwave_Flux_Down_All_Sky_Daily` | Initial Longwave Surface Flux (Daily, Down, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Longwave_Flux_Down_Clear_Sky_Daily` | Initial Longwave Surface Flux (Daily, Down, Clear-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Longwave_Flux_Up_All_Sky_Daily` | Initial Longwave Surface Flux (Daily, Up, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Longwave_Flux_Up_Clear_Sky_Daily` | Initial Longwave Surface Flux (Daily, Up, Clear-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Longwave_Flux_Down_All_Sky_Monthly` | Initial Longwave Surface Flux (Monthly, Down, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Longwave_Flux_Down_Clear_Sky_Monthly` | Initial Longwave Surface Flux (Monthly, Down, Clear-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Longwave_Flux_Up_All_Sky_Monthly` | Initial Longwave Surface Flux (Monthly, Up, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Longwave_Flux_Up_Clear_Sky_Monthly` | Initial Longwave Surface Flux (Monthly, Up, Clear-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Down_All_Sky_Daily` | Initial Shortwave Surface Flux (Daily, Down, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Down_Clear_Sky_Daily` | Initial Shortwave Surface Flux (Daily, Down, Clear-Sky v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Up_All_Sky_Daily` | Initial Shortwave Surface Flux (Daily, Up, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Up_Clear_Sky_Daily` | Initial Shortwave Surface Flux (Daily, Up, Clear-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Down_All_Sky_Monthly` | Initial Shortwave Surface Flux (Monthly, Down, All-Sky, CERES,Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Down_Clear_Sky_Monthly` | Initial Shortwave Surface Flux (Monthly, Down, Clear-Sky CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Up_All_Sky_Monthly` | Initial Shortwave Surface Flux (Monthly, Up, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_Surface_Shortwave_Flux_Up_Clear_Sky_Monthly` | Initial Shortwave Surface Flux (Monthly, Up, Clear-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `MODIS_Combined_L3_IGBP_Land_Cover_Type_Annual` | Land Cover Type (L3, IGBP, Annual, MODIS, Aqua+Terra) |
| `OSM_Land_Mask` | Land Mask (OSM) |
| `MISR_Land_NDVI_Average_Monthly` | Land NDVI Average (Monthly, MISR, Terra) |
| `MODIS_Aqua_L3_SurfaceReflectance_Bands143_8Day` | Land Surface Reflectance (8-Day, True Color, MODIS, Aqua) |
| `MODIS_Terra_L3_SurfaceReflectance_Bands143_8Day` | Land Surface Reflectance (8-Day, True Color, MODIS, Terra) |
| `MODIS_Aqua_SurfaceReflectance_Bands121` | Land Surface Reflectance (Bands 1-2-1, MODIS, Aqua) |
| `MODIS_Terra_SurfaceReflectance_Bands121` | Land Surface Reflectance (Bands 1-2-1, MODIS, Terra) |
| `MODIS_Aqua_SurfaceReflectance_Bands721` | Land Surface Reflectance (Bands 7-2-1, MODIS, Aqua) |
| `MODIS_Terra_SurfaceReflectance_Bands721` | Land Surface Reflectance (Bands 7-2-1, MODIS, Terra) |
| `VIIRS_NOAA20_SurfaceReflectance_BandsI1-I2-I1` | Land Surface Reflectance (Bands I1-I2-I1 VIIRS, NOAA-20) |
| `VIIRS_SNPP_SurfaceReflectance_BandsI1-I2-I1` | Land Surface Reflectance (Bands I1-I2-I1 VIIRS, Suomi NPP) |
| `VIIRS_NOAA21_SurfaceReflectance_BandsI1-I2-I1` | Land Surface Reflectance (Bands I1-I2-I1, VIIRS, NOAA-21) |
| `VIIRS_NOAA20_SurfaceReflectance_BandsM5-M4-M3` | Land Surface Reflectance (Bands I1-M4-M3, VIIRS, NOAA-20) |
| `VIIRS_NOAA20_SurfaceReflectance_BandsM11-M7-M5` | Land Surface Reflectance (Bands M11-M7-M5, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_SurfaceReflectance_BandsM11-M7-M5` | Land Surface Reflectance (Bands M11-M7-M5, VIIRS, NOAA-21) |
| `VIIRS_SNPP_SurfaceReflectance_BandsM11-M7-M5` | Land Surface Reflectance (Bands M11-M7-M5, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L2G_SurfaceReflectance_Bands143_Daily` | Land Surface Reflectance (L2G, Daily, True Color, MODIS, Aqua) |
| `MODIS_Terra_L2G_SurfaceReflectance_Bands143_Daily` | Land Surface Reflectance (L2G, Daily, True Color, MODIS, Terra) |
| `VIIRS_NOAA20_L3_SurfaceReflectance_BandsI1-I2-I1_8Day` | Land Surface Reflectance (L3, 8-Day, Bands I1-I2-I1, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_SurfaceReflectance_BandsI1-I2-I1_8Day` | Land Surface Reflectance (L3, 8-Day, Bands I1-I2-I1, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_L3_SurfaceReflectance_BandsM11-M7-M5_8Day` | Land Surface Reflectance (L3, 8-Day, Bands M11-M7-M5, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_SurfaceReflectance_BandsM11-M7-M5_8Day` | Land Surface Reflectance (L3, 8-Day, Bands M11-M7-M5, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_SurfaceReflectance_Bands721_8Day` | Land Surface Reflectance (L3, 8-Day, True Color, MODIS, Aqua) |
| `MODIS_Aqua_L3_SurfaceReflectance_Bands121_8Day` | Land Surface Reflectance (L3, 8-Day, True Color, MODIS, Aqua) |
| `MODIS_Terra_L3_SurfaceReflectance_Bands721_8Day` | Land Surface Reflectance (L3, 8-Day, True Color, MODIS, Terra) |
| `MODIS_Terra_L3_SurfaceReflectance_Bands121_8Day` | Land Surface Reflectance (L3, 8-Day, True Color, MODIS, Terra) |
| `VIIRS_NOAA20_L3_SurfaceReflectance_BandsM5-M4-M3_8Day` | Land Surface Reflectance (L3, 8-Day, True Color, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_SurfaceReflectance_BandsM5-M4-M3_8Day` | Land Surface Reflectance (L3, 8-Day, True Color, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_L3_SurfaceReflectance_BandsM5-M4-M3_Daily` | Land Surface Reflectance (L3, Daily, True Color, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_SurfaceReflectance_BandsM5-M4-M3_Daily` | Land Surface Reflectance (L3, Daily, True Color, VIIRS, Suomi NPP) |
| `MODIS_Aqua_SurfaceReflectance_Bands143` | Land Surface Reflectance (True Color, MODIS, Aqua) |
| `MODIS_Terra_SurfaceReflectance_Bands143` | Land Surface Reflectance (True Color, MODIS, Terra) |
| `VIIRS_NOAA21_SurfaceReflectance_BandsM5-M4-M3` | Land Surface Reflectance (True Color, VIIRS, NOAA-21) |
| `VIIRS_SNPP_SurfaceReflectance_BandsM5-M4-M3` | Land Surface Reflectance (True Color, VIIRS, Suomi NPP) |
| `MODIS_Terra_L3_Land_Surface_Temp_8Day_Day` | Land Surface Temperature (8-Day, Day, MODIS, Terra) |
| `MODIS_Aqua_L3_Land_Surface_Temp_8Day_Day_TES` | Land Surface Temperature (ASTER TES L3, 8-Day, Day, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_8Day_Day_TES` | Land Surface Temperature (ASTER TES L3, 8-Day, Day, MODIS, Terra) |
| `MODIS_Aqua_L3_Land_Surface_Temp_8Day_Night_TES` | Land Surface Temperature (ASTER TES L3, 8-Day, Night, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_8Day_Night_TES` | Land Surface Temperature (ASTER TES L3, 8-Day, Night, MODIS, Terra) |
| `MODIS_Aqua_L3_Land_Surface_Temp_Daily_Day_TES` | Land Surface Temperature (ASTER TES L3, Daily, Day, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_Daily_Day_TES` | Land Surface Temperature (ASTER TES L3, Daily, Day, MODIS, Terra) |
| `MODIS_Aqua_L3_Land_Surface_Temp_Daily_Night_TES` | Land Surface Temperature (ASTER TES L3, Daily, Night, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_Daily_Night_TES` | Land Surface Temperature (ASTER TES L3, Daily, Night, MODIS, Terra) |
| `MODIS_Aqua_L3_Land_Surface_Temp_Monthly_CMG_Day_TES` | Land Surface Temperature (ASTER TES L3, Monthly, Day, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_Monthly_CMG_Day_TES` | Land Surface Temperature (ASTER TES L3, Monthly, Day, MODIS, Terra) |
| `MODIS_Aqua_L3_Land_Surface_Temp_Monthly_CMG_Night_TES` | Land Surface Temperature (ASTER TES L3, Monthly, Night, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_Monthly_CMG_Night_TES` | Land Surface Temperature (ASTER TES L3, Monthly, Night, MODIS, Terra) |
| `MODIS_Terra_Land_Surface_Temp_Day_TES` | Land Surface Temperature (ASTER TES, Day, MODIS, Terra) |
| `MODIS_Terra_Land_Surface_Temp_Night_TES` | Land Surface Temperature (ASTER TES, Night, MODIS, Terra) |
| `MODIS_Aqua_Land_Surface_Temp_Day` | Land Surface Temperature (Day, MODIS, Aqua) |
| `MODIS_Aqua_Land_Surface_Temp_Day_TES` | Land Surface Temperature (Day, MODIS, Aqua, ASTER TES) |
| `MODIS_Terra_Land_Surface_Temp_Day` | Land Surface Temperature (Day, MODIS, Terra) |
| `VIIRS_NOAA20_Land_Surface_Temp_Day` | Land Surface Temperature (Day, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Land_Surface_Temp_Day` | Land Surface Temperature (Day, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Land_Surface_Temp_Day` | Land Surface Temperature (Day, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_Land_Surface_Temp_8Day_Day` | Land Surface Temperature (L3, 8-Day, Day, MODIS, Aqua) |
| `VIIRS_NOAA20_L3_Land_Surface_Temp_8Day_Day` | Land Surface Temperature (L3, 8-Day, Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Land_Surface_Temp_8Day_Day` | Land Surface Temperature (L3, 8-Day, Day, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_Land_Surface_Temp_8Day_Night` | Land Surface Temperature (L3, 8-Day, Night, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_8Day_Night` | Land Surface Temperature (L3, 8-Day, Night, MODIS, Terra) |
| `VIIRS_NOAA20_L3_Land_Surface_Temp_8Day_Night` | Land Surface Temperature (L3, 8-Day, Night, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Land_Surface_Temp_8Day_Night` | Land Surface Temperature (L3, 8-Day, Night, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_Land_Surface_Temp_Daily_Day` | Land Surface Temperature (L3, Daily, Day, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_Daily_Day` | Land Surface Temperature (L3, Daily, Day, MODIS, Terra) |
| `VIIRS_NOAA20_L3_Land_Surface_Temp_Daily_Day` | Land Surface Temperature (L3, Daily, Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Land_Surface_Temp_Daily_Day` | Land Surface Temperature (L3, Daily, Day, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_Land_Surface_Temp_Daily_Night` | Land Surface Temperature (L3, Daily, Night, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_Daily_Night` | Land Surface Temperature (L3, Daily, Night, MODIS, Terra) |
| `VIIRS_NOAA20_L3_Land_Surface_Temp_Daily_Night` | Land Surface Temperature (L3, Daily, Night, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Land_Surface_Temp_Daily_Night` | Land Surface Temperature (L3, Daily, Night, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_Land_Surface_Temp_Monthly_Day` | Land Surface Temperature (L3, Monthly, Day, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_Monthly_Day` | Land Surface Temperature (L3, Monthly, Day, MODIS, Terra) |
| `VIIRS_NOAA20_L3_Land_Surface_Temp_Monthly_Day` | Land Surface Temperature (L3, Monthly, Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Land_Surface_Temp_Monthly_Day` | Land Surface Temperature (L3, Monthly, Day, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_Land_Surface_Temp_Monthly_Night` | Land Surface Temperature (L3, Monthly, Night, MODIS, Aqua) |
| `MODIS_Terra_L3_Land_Surface_Temp_Monthly_Night` | Land Surface Temperature (L3, Monthly, Night, MODIS, Terra) |
| `VIIRS_NOAA20_L3_Land_Surface_Temp_Monthly_Night` | Land Surface Temperature (L3, Monthly, Night, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Land_Surface_Temp_Monthly_Night` | Land Surface Temperature (L3, Monthly, Night, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Land_Surface_Temp_Night_TES` | Land Surface Temperature (Night, MODIS, Aqua) |
| `MODIS_Aqua_Land_Surface_Temp_Night` | Land Surface Temperature (Night, MODIS, Aqua) |
| `MODIS_Terra_Land_Surface_Temp_Night` | Land Surface Temperature (Night, MODIS, Terra) |
| `VIIRS_NOAA20_Land_Surface_Temp_Night` | Land Surface Temperature (Night, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Land_Surface_Temp_Night` | Land Surface Temperature (Night, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Land_Surface_Temp_Night` | Land Surface Temperature (Night, VIIRS, Suomi NPP) |
| `OSM_Land_Water_Map` | Land Water Map (OSM) |
| `MODIS_Terra_L3_Land_Water_Mask` | Land/Water Mask (L3, Annual, MODIS, Terra) |
| `NDH_Landslide_Hazard_Distribution_2000` | Landslide Hazard (Global Landslide Hazard Distribution, 2000) |
| `Last_of_the_Wild_1995-2004` | Last of the Wild (Global Human Footprint, 1995-2004) |
| `MODIS_Combined_L4_LAI_4Day` | Leaf Area Index (L4, 4-Day, MODIS, Aqua+Terra) |
| `MODIS_Aqua_L4_LAI_8Day` | Leaf Area Index (L4, 8-Day, MODIS, Aqua) |
| `MODIS_Combined_L4_LAI_8Day` | Leaf Area Index (L4, 8-Day, MODIS, Aqua+Terra) |
| `MODIS_Terra_L4_LAI_8Day` | Leaf Area Index (L4, 8-Day, MODIS, Terra) |
| `VIIRS_NOAA20_L4_LAI_8Day` | Leaf Area Index (L4, 8-Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L4_LAI_8Day` | Leaf Area Index (L4, 8-Day, VIIRS, Suomi NPP) |
| `OTD_High_Resolution_Full_Climatology_OTD_Flash_Rate_Climatology` | Lightning Flash Rate (, OrbView-1 / OTD) |
| `LIS_High_Resolution_Full_Climatology_Combined_Flash_Rate_Climatology` | Lightning Flash Rate (Combined, TRMM / LIS, OrbView-1 / OTD) |
| `LIS_Very_High_Resolution_Lightning_Daily_Climatology_LIS_Mean_Flash_Rate` | Lightning Flash Rate (Daily Mean, LIS / TRMM) |
| `LIS_Very_High_Resolution_Lightning_Full_Climatology_LIS_Mean_Flash_Rate` | Lightning Flash Rate (Full Mean, LIS / TRMM) |
| `LIS_Very_High_Resolution_Lightning_Monthly_Climatology_LIS_Mean_Flash_Rate` | Lightning Flash Rate (Monthly Mean, LIS / TRMM) |
| `LIS_Very_High_Resolution_Lightning_Seasonal_Climatology_LIS_Mean_Flash_Rate` | Lightning Flash Rate (Seasonal Mean, LIS / TRMM) |
| `LIS_High_Resolution_Full_Climatology_LIS_Flash_Rate_Climatology` | Lightning Flash Rate (TRMM / LIS) |
| `OTD_High_Resolution_Full_Climatology_OTD_Raw_Flashes` | Lightning Flashes (Raw, OrbView-1 / OTD) |
| `LIS_High_Resolution_Full_Climatology_LIS_Raw_Flashes` | Lightning Flashes (Raw, TRMM / LIS) |
| `OTD_High_Resolution_Full_Climatology_OTD_Scaled_Flashes` | Lightning Flashes (Scaled, OrbView-1 / OTD) |
| `LIS_High_Resolution_Full_Climatology_LIS_Scaled_Flashes` | Lightning Flashes (Scaled, TRMM / LIS) |
| `GRACE_Tellus_Liquid_Water_Equivalent_Thickness_Mascon_CRI` | Liquid Water Equivalent Thickness (Mascon, CRI, GRACE Tellus) |
| `MODIS_Combined_MAIAC_L2G_AerosolOpticalDepth` | MAIAC Aerosol Optical Depth (MODIS, Combined Aqua and Terra) |
| `MODIS_Combined_MAIAC_L2G_ColumnWaterVapor` | MAIAC Columnar Water Vapor (MODIS, Combined Aqua and Terra) |
| `MODIS_Combined_MAIAC_L3_IsotropicKernelParameters` | MAIAC Isotropic Kernel Parameters (RTLS Model, Daily, MODIS, Combined Aqua and Terra) |
| `MODIS_Combined_MAIAC_L2G_BidirectionalReflectance_Bands143` | MAIAC Reflectance (BRDF-Adjusted, MODIS, Combined Aqua and Terra) |
| `HLS_MGRS_Granule_Grid` | MGRS/HLS Grid |
| `Mammal_Richness_Grids_All_Species_2013` | Mammal Richness - All Species (Species: Global Mammal Richness Grids, 2013) |
| `Mammal_Richness_Grids_All_Threats_2013` | Mammal Richness - All Threats (Species: Global Mammal Richness Grids, 2013) |
| `Mammal_Richness_Grids_Critically_Endangered_Species_2013` | Mammal Richness - Critically Engangered (Species: Global Mammal Richness Grids, 2013) |
| `Mammal_Richness_Grids_Endangered_Species_2013` | Mammal Richness - Endangered (Species: Global Mammal Richness Grids, 2013) |
| `Mammal_Richness_Grids_Vulnerable_Species_2013` | Mammal Richness - Vulnerable (Species: Global Mammal Richness Grids, 2013) |
| `Mangrove_Forest_Distribution_2000` | Mangrove Forest Distribution (2000) |
| `DISCOVER-AQ_MD_P3B_Ozone` | Maryland Ozone and Flight Track (Per Flight, P-3B Data System (PDS), NCAR-4, DISCOVER-AQ) |
| `MODIS_Aqua_AOD_Deep_Blue_Combined` | Merged Aerosol Optical Depth (Deep Blue, Land and Ocean, MODIS, Aqua) |
| `MODIS_Terra_AOD_Deep_Blue_Combined` | Merged Aerosol Optical Depth (Deep Blue, Land and Ocean, MODIS, Terra) |
| `AIRS_L2_Methane_400hPa_Volume_Mixing_Ratio_Day` | Methane (L2, 400 hPa, Day, AIRS, Aqua) |
| `AIRS_L2_Methane_400hPa_Volume_Mixing_Ratio_Night` | Methane (L2, 400 hPa, Night, AIRS, Aqua) |
| `AIRS_L3_Methane_400hPa_Volume_Mixing_Ratio_Daily_Day` | Methane Volume Mixing Ratio at 400hPa (L3, Daytime/Ascending, Daily, AIRS, Aqua) |
| `AIRS_L3_Methane_400hPa_Volume_Mixing_Ratio_Monthly_Day` | Methane Volume Mixing Ratio at 400hPa (L3, Daytime/Ascending, Monthly, AIRS, Aqua) |
| `AIRS_L3_Methane_400hPa_Volume_Mixing_Ratio_Daily_Night` | Methane Volume Mixing Ratio at 400hPa (L3, Nighttime/Descending, Daily, AIRS, Aqua) |
| `AIRS_L3_Methane_400hPa_Volume_Mixing_Ratio_Monthly_Night` | Methane Volume Mixing Ratio at 400hPa (L3, Nighttime/Descending, Monthly, AIRS, Aqua) |
| `AIRS_L3_Carbon_Dioxide_AIRS_AMSU_Monthly` | Mole Fraction of Carbon Dioxide in Free Troposphere (L3, Monthly, AIRS, Aqua) |
| `AIRS_L3_Carbon_Dioxide_IR_Monthly` | Mole Fraction of Carbon Dioxide in Free Troposphere (L3, Monthly, IR-only, Aqua) |
| `NISAR_L2_Geocoded_Polarimetric_Covariance` | NISAR Normalized Radar Backscatter (False Color, GCOV, Best) |
| `SMAP_L4_Mean_Net_Ecosystem_Exchange` | Net Ecosystem CO2 Exchange (L4, 9 km Grid Cell Mean, Model Value-Added, SMAP) |
| `SMAP_L4_Uncertainty_Mean_Net_Ecosystem_Exchange` | Net Ecosystem CO2 Exchange Uncertainty (L4, 9 km Grid Cell Mean, Model Value-Added, SMAP) |
| `MODIS_Aqua_L4_Net_Photosynthesis_8Day` | Net Photosynthesis (L4, 8-Day, MODIS, Aqua) |
| `MODIS_Terra_L4_Net_Photosynthesis_8Day` | Net Photosynthesis (L4, 8-Day, MODIS, Terra) |
| `VIIRS_NOAA20_L4_Net_Photosynthesis_8Day` | Net Photosynthesis (L4, 8-Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L4_Net_Photosynthesis_8Day` | Net Photosynthesis (L4, 8-Day, VIIRS, Suomi NPP) |
| `VIIRS_Night_Lights` | Night Lights (VIIRS, Suomi NPP) |
| `VIIRS_SNPP_DayNightBand_ENCC` | Nighttime Imagery (Day/Night Band, Enhanced Near Constant Contrast, Suomi NPP, VIIRS) |
| `MLS_HNO3_46hPa_Day` | Nitric Acid (46 hPa, Day, MLS, Aura) |
| `MLS_HNO3_46hPa_Night` | Nitric Acid (46 hPa, Night, MLS, Aura) |
| `TROPOMI_L2_Nitrogen_Dioxide_Tropospheric_Column` | Nitrogen Dioxide (L2, Tropospheric Column, TROPOMI, Sentinel-5P) |
| `TEMPO_L2_NO2_Vertical_Column_Stratosphere_Granule` | Nitrogen Dioxide (L2, Vertical Column Stratosphere, Subdaily, TEMPO) |
| `TEMPO_L2_NO2_Vertical_Column_Troposphere_Granule` | Nitrogen Dioxide (L2, Vertical Column Troposphere, Subdaily, TEMPO) |
| `TEMPO_L3_NO2_Vertical_Column_Stratosphere` | Nitrogen Dioxide (L3, Vertical Column Stratosphere, Subdaily, TEMPO) |
| `TEMPO_L3_NO2_Vertical_Column_Troposphere` | Nitrogen Dioxide (L3, Vertical Column Troposphere, Subdaily, TEMPO) |
| `OMI_Nitrogen_Dioxide_Tropo_Column` | Nitrogen Dioxide (Tropospheric Column, OMI, Aura) |
| `ASIA-AQ_DC-8_NO2` | Nitrogen Dioxide and Flight Track (Per Flight, LN-251 INS/GPS, CANOE, DC-8) |
| `MLS_N2O_46hPa_Day` | Nitrous Oxide (46 hPa, Day, MLS, Aura) |
| `MLS_N2O_46hPa_Night` | Nitrous Oxide (46 hPa, Night, MLS, Aura) |
| `VIIRS_NOAA20_NDVI_8Day` | Normalized Difference Vegetation Index (rolling 8-Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_NDVI_8Day` | Normalized Difference Vegetation Index (rolling 8-Day, VIIRS, Suomi NPP) |
| `VIIRS_NOAA21_NDVI_8Day` | Normalized Difference Vegetation Index (rolling 8-day, VIIRS, NOAA-21) |
| `GEDI_ISS_L4B_Number_of_Samples_201904-202303` | Number of High-quality Waveforms (L4B, 201904-202303, GEDI, ISS) |
| `OPERA_L2_Radiometric_Terrain_Corrected_SAR_Sentinel-1` | OPERA Radiometric Terrain Corrected SAR Backscatter from Sentinel-1 (False Color, Validated, v1.0, Best) |
| `AMSRU_Ocean_Wind_Speed_Night` | Ocean Wind Speed ( Night, AMSRU, GCOM-W1) |
| `AMSRUE_Ocean_Wind_Speed_Day` | Ocean Wind Speed (Day, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_Ocean_Wind_Speed_Day` | Ocean Wind Speed (Day, AMSRU, GCOM-W1) |
| `AMSRU_L3_Ocean_Wind_Speed_Daily` | Ocean Wind Speed (L3, Daily, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_L3_Ocean_Wind_Speed_Monthly` | Ocean Wind Speed (L3, Monthly, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_L3_Ocean_Wind_Speed_Weekly` | Ocean Wind Speed (L3, Weekly, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRUE_Ocean_Wind_Speed_Night` | Ocean Wind Speed (Night, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `MERRA2_Open_Water_Latent_Energy_Flux_Monthly` | Open Water Latent Energy Flux (Monthly, MERRA2) |
| `OrbitTracks_Aqua_Ascending` | Orbit Tracks (Ascending, Aqua) |
| `OrbitTracks_Aura_Ascending` | Orbit Tracks (Ascending, Aura) |
| `OrbitTracks_CYGNSS_Ascending` | Orbit Tracks (Ascending, CYGNSS) |
| `OrbitTracks_Calipso_Ascending` | Orbit Tracks (Ascending, Calipso) |
| `OrbitTracks_CloudSat_Ascending` | Orbit Tracks (Ascending, CloudSat) |
| `OrbitTracks_EarthCARE_Ascending` | Orbit Tracks (Ascending, EarthCARE) |
| `OrbitTracks_GCOM-C_Ascending` | Orbit Tracks (Ascending, GCOM-C) |
| `OrbitTracks_GCOM-W1_Ascending` | Orbit Tracks (Ascending, GCOM-W1) |
| `OrbitTracks_GOSAT_Ascending` | Orbit Tracks (Ascending, GOSAT) |
| `OrbitTracks_GOSAT-2_Ascending` | Orbit Tracks (Ascending, GOSAT-2) |
| `OrbitTracks_GPM_Ascending` | Orbit Tracks (Ascending, GPM) |
| `OrbitTracks_ICESAT-2_Ascending` | Orbit Tracks (Ascending, ICESAT-2) |
| `OrbitTracks_ISS_Ascending` | Orbit Tracks (Ascending, ISS) |
| `OrbitTracks_Landsat-7_Ascending` | Orbit Tracks (Ascending, Landsat-7) |
| `OrbitTracks_Landsat-8_Ascending` | Orbit Tracks (Ascending, Landsat-8) |
| `OrbitTracks_Landsat-9_Ascending` | Orbit Tracks (Ascending, Landsat-9) |
| `OrbitTracks_METOP-A_Ascending` | Orbit Tracks (Ascending, METOP-A) |
| `OrbitTracks_METOP-B_Ascending` | Orbit Tracks (Ascending, METOP-B) |
| `OrbitTracks_METOP-C_Ascending` | Orbit Tracks (Ascending, METOP-C) |
| `OrbitTracks_NISAR_Ascending` | Orbit Tracks (Ascending, NISAR) |
| `OrbitTracks_NOAA-20_Ascending` | Orbit Tracks (Ascending, NOAA-20) |
| `OrbitTracks_NOAA-21_Ascending` | Orbit Tracks (Ascending, NOAA-21) |
| `OrbitTracks_OCO-2_Ascending` | Orbit Tracks (Ascending, OCO-2) |
| `OrbitTracks_PACE_Ascending` | Orbit Tracks (Ascending, PACE) |
| `OrbitTracks_SAOCOM1-A_Ascending` | Orbit Tracks (Ascending, SAOCOM1-A) |
| `OrbitTracks_SMAP_Ascending` | Orbit Tracks (Ascending, SMAP) |
| `OrbitTracks_Sentinel-1A_Ascending` | Orbit Tracks (Ascending, Sentinel-1A) |
| `OrbitTracks_Sentinel-1B_Ascending` | Orbit Tracks (Ascending, Sentinel-1B) |
| `OrbitTracks_Sentinel-1C_Ascending` | Orbit Tracks (Ascending, Sentinel-1C) |
| `OrbitTracks_Sentinel-2A_Ascending` | Orbit Tracks (Ascending, Sentinel-2A) |
| `OrbitTracks_Sentinel-2B_Ascending` | Orbit Tracks (Ascending, Sentinel-2B) |
| `OrbitTracks_Sentinel-2C_Ascending` | Orbit Tracks (Ascending, Sentinel-2C) |
| `OrbitTracks_Sentinel-3A_Ascending` | Orbit Tracks (Ascending, Sentinel-3A) |
| `OrbitTracks_Sentinel-3B_Ascending` | Orbit Tracks (Ascending, Sentinel-3B) |
| `OrbitTracks_Sentinel-5P_Ascending` | Orbit Tracks (Ascending, Sentinel-5P) |
| `OrbitTracks_Suomi_NPP_Ascending` | Orbit Tracks (Ascending, Suomi NPP) |
| `OrbitTracks_TRMM_Ascending` | Orbit Tracks (Ascending, TRMM) |
| `OrbitTracks_Terra_Ascending` | Orbit Tracks (Ascending, Terra) |
| `OrbitTracks_Aqua_Descending` | Orbit Tracks (Descending, Aqua) |
| `OrbitTracks_Aura_Descending` | Orbit Tracks (Descending, Aura) |
| `OrbitTracks_CYGNSS_Descending` | Orbit Tracks (Descending, CYGNSS) |
| `OrbitTracks_Calipso_Descending` | Orbit Tracks (Descending, Calipso) |
| `OrbitTracks_CloudSat_Descending` | Orbit Tracks (Descending, CloudSat) |
| `OrbitTracks_EarthCARE_Descending` | Orbit Tracks (Descending, EarthCARE) |
| `OrbitTracks_GCOM-C_Descending` | Orbit Tracks (Descending, GCOM-C) |
| `OrbitTracks_GCOM-W1_Descending` | Orbit Tracks (Descending, GCOM-W1) |
| `OrbitTracks_GOSAT_Descending` | Orbit Tracks (Descending, GOSAT) |
| `OrbitTracks_GOSAT-2_Descending` | Orbit Tracks (Descending, GOSAT-2) |
| `OrbitTracks_GPM_Descending` | Orbit Tracks (Descending, GPM) |
| `OrbitTracks_ICESAT-2_Descending` | Orbit Tracks (Descending, ICESAT-2) |
| `OrbitTracks_ISS_Descending` | Orbit Tracks (Descending, ISS) |
| `OrbitTracks_Landsat-7_Descending` | Orbit Tracks (Descending, Landsat-7) |
| `OrbitTracks_Landsat-8_Descending` | Orbit Tracks (Descending, Landsat-8) |
| `OrbitTracks_Landsat-9_Descending` | Orbit Tracks (Descending, Landsat-9) |
| `OrbitTracks_METOP-A_Descending` | Orbit Tracks (Descending, METOP-A) |
| `OrbitTracks_METOP-B_Descending` | Orbit Tracks (Descending, METOP-B) |
| `OrbitTracks_METOP-C_Descending` | Orbit Tracks (Descending, METOP-C) |
| `OrbitTracks_NISAR_Descending` | Orbit Tracks (Descending, NISAR) |
| `OrbitTracks_NOAA-20_Descending` | Orbit Tracks (Descending, NOAA-20) |
| `OrbitTracks_NOAA-21_Descending` | Orbit Tracks (Descending, NOAA-21) |
| `OrbitTracks_OCO-2_Descending` | Orbit Tracks (Descending, OCO-2) |
| `OrbitTracks_PACE_Descending` | Orbit Tracks (Descending, PACE) |
| `OrbitTracks_SAOCOM1-A_Descending` | Orbit Tracks (Descending, SAOCOM1-A) |
| `OrbitTracks_SMAP_Descending` | Orbit Tracks (Descending, SMAP) |
| `OrbitTracks_Sentinel-1A_Descending` | Orbit Tracks (Descending, Sentinel-1A) |
| `OrbitTracks_Sentinel-1B_Descending` | Orbit Tracks (Descending, Sentinel-1B) |
| `OrbitTracks_Sentinel-1C_Descending` | Orbit Tracks (Descending, Sentinel-1C) |
| `OrbitTracks_Sentinel-2A_Descending` | Orbit Tracks (Descending, Sentinel-2A) |
| `OrbitTracks_Sentinel-2B_Descending` | Orbit Tracks (Descending, Sentinel-2B) |
| `OrbitTracks_Sentinel-2C_Descending` | Orbit Tracks (Descending, Sentinel-2C) |
| `OrbitTracks_Sentinel-3A_Descending` | Orbit Tracks (Descending, Sentinel-3A) |
| `OrbitTracks_Sentinel-3B_Descending` | Orbit Tracks (Descending, Sentinel-3B) |
| `OrbitTracks_Sentinel-5P_Descending` | Orbit Tracks (Descending, Sentinel-5P) |
| `OrbitTracks_Suomi_NPP_Descending` | Orbit Tracks (Descending, Suomi NPP) |
| `OrbitTracks_TRMM_Descending` | Orbit Tracks (Descending, TRMM) |
| `OrbitTracks_Terra_Descending` | Orbit Tracks (Descending, Terra) |
| `AIRS_L3_All_Sky_Outgoing_Longwave_Radiation_Daily_Day` | Outgoing Longwave Radiation (L3, Daytime/Ascending, Daily, AIRS, Aqua) |
| `AIRS_L3_All_Sky_Outgoing_Longwave_Radiation_Monthly_Day` | Outgoing Longwave Radiation (L3, Daytime/Ascending, Monthly, AIRS, Aqua) |
| `AIRS_L3_All_Sky_Outgoing_Longwave_Radiation_Daily_Night` | Outgoing Longwave Radiation (L3, Nighttime/Descending, Daily, AIRS, Aqua) |
| `AIRS_L3_All_Sky_Outgoing_Longwave_Radiation_Monthly_Night` | Outgoing Longwave Radiation (L3, Nighttime/Descending, Monthly, AIRS, Aqua) |
| `PREFIRE_SAT1_Outgoing_Longwave_Radiative_Flux` | Outgoing Longwave Radiative Flux (LEO TIRS, PREFIRE-Satellite 1) |
| `PREFIRE_SAT2_Outgoing_Longwave_Radiative_Flux` | Outgoing Longwave Radiative Flux (LEO TIRS, PREFIRE-Satellite 2) |
| `MLS_O3_46hPa_Day` | Ozone (46 hPa, Day, MLS, Aura) |
| `MLS_O3_46hPa_Night` | Ozone (46 hPa, Night, MLS, Aura) |
| `OMI_Ozone_DOAS_Total_Column` | Ozone (DOAS, v3, Standard, OMI, Aura) |
| `TEMPO_L2_Ozone_Cloud_Fraction_Granule` | Ozone (L2, Cloud Fraction, Subdaily, TEMPO) |
| `TEMPO_L2_Ozone_Column_Amount_Granule` | Ozone (L2, Column Amount, Subdaily, TEMPO) |
| `TEMPO_L2_Ozone_UV_Aerosol_Index_Granule` | Ozone (L2, UV Aerosol Index, Subdaily, TEMPO) |
| `TEMPO_L3_Ozone_Cloud_Fraction` | Ozone (L3, Cloud Fraction, Subdaily, TEMPO) |
| `TEMPO_L3_Ozone_Column_Amount` | Ozone (L3, Column Amount, Subdaily, TEMPO) |
| `TEMPO_L3_Ozone_UV_Aerosol_Index` | Ozone (L3, UV Aerosol Index, Subdaily, TEMPO) |
| `OMPS_Ozone_Total_Column` | Ozone (OMPS, Suomi NPP) |
| `OMI_Ozone_TOMS_Total_Column` | Ozone (TOMS-Like, v3, Standard, OMI, Aura) |
| `MERRA2_Ozone_Mixing_Ratio_50hPa_Monthly` | Ozone Mixing Ratio at 50hPa (Monthly, MERRA2) |
| `TEMPO_L2_Ozone_Profile_Total_Column_Granule` | Ozone Profile (L2, Total Column, Subdaily, TEMPO) |
| `TEMPO_L2_Ozone_Profile_Troposphere_Column_Granule` | Ozone Profile (L2, Troposphere Column, Subdaily, TEMPO) |
| `TEMPO_L3_Ozone_Profile_Total_Column` | Ozone Profile (L3, Total Column, Subdaily, TEMPO) |
| `TEMPO_L3_Ozone_Profile_Troposphere_Column` | Ozone Profile (L3, Troposphere Column, Subdaily, TEMPO) |
| `ACTIVATE_HU-25_Falcon_Ozone` | Ozone and Flight Track (Per Flight, Applanix, 2B Technologies Ozone Monitor, ACTIVATE, NASA HU-25) |
| `DCOTSS_ER-2_ROZE_Ozone` | Ozone and Flight Track (Per Flight, ER-2 navigation systems, Rapid Ozone Experiment (ROZE), NASA ER-2, DCOTSS) |
| `DCOTSS_ER-2_UCATS_Ozone` | Ozone and Flight Track (Per Flight, ER-2 navigation systems, UAS Chromatograph for Atmospheric Trace Species (UCATS) Ozone, NASA ER-2, DCOTSS) |
| `AJAX_Alpha_Jet_Ozone` | Ozone and Flight Track (Per Flight, GPS, 2B Techonologies Ozone Monitor, AJAX (Alpha Jet)) |
| `KORUS-AQ_DC-8_Ozone` | Ozone and Flight Track (Per Flight, GPS, 4-Channel Chemiluminescence Instrument, NASA Douglas DC-8 Jetliner, KORUS-AQ) |
| `Particulate_Matter_Below_2.5micrometers_2001-2010` | Particulate Matter less than 2.5 µm (2001-2010, SDEI: MODIS, MISR and SeaWiFS AOD) |
| `Particulate_Matter_Below_2.5micrometers_2010-2012` | Particulate Matter less than 2.5 µm (2010-2012, SDEI: MODIS, MISR and SeaWiFS AOD) |
| `Agricultural_Lands_Pastures_2000` | Pastures (Global Agricultural Lands, 2000) |
| `SMAP_L4_Frozen_Area` | Percent Frozen Area (L4, 9 km Grid Cell Coverage, Model Value-Added, SMAP) |
| `SMAP_L4_Emult_Average` | Percent of Potential Vegetation Light Use Efficiency (L4, 9 km Grid Cell Mean, Model Value-Added, SMAP) |
| `MODIS_Aqua_L2_Photosynthetically_Available_Radiation` | Photosynthetically Available Radiation (L2, MODIS, Aqua) |
| `MODIS_Terra_L2_Photosynthetically_Available_Radiation` | Photosynthetically Available Radiation (L2, MODIS, Terra) |
| `VIIRS_SNPP_L2_Photosynthetically_Available_Radiation` | Photosynthetically Available Radiation (L2, VIIRS, Suomi NPP) |
| `OCI_PACE_Photosynthetically_Available_Radiation` | Photosynthetically Available Radiation (OCI, PACE) |
| `VIIRS_NOAA20_Photosynthetically_Available_Radiation` | Photosynthetically Available Radiation (VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Photosynthetically_Available_Radiation` | Photosynthetically Available Radiation (VIIRS, NOAA-21) |
| `GPW_Population_Density_2000` | Population Density (GPW, 2000) |
| `GPW_Population_Density_2005` | Population Density (GPW, 2005) |
| `GPW_Population_Density_2010` | Population Density (GPW, 2010) |
| `GPW_Population_Density_2015` | Population Density (GPW, 2015) |
| `GPW_Population_Density_2020` | Population Density (GPW, 2020) |
| `Nuclear_Power_Plant_Locations` | Power Plants, Nuclear (Population Exposure Estimates in Proximity to Nuclear Power Plants, Locations |
| `RSS_Total_Precipitable_Water_Climatology_Monthly` | Precipitable Water over Ice-Free Oceans (Monthly, Average, Merged Microwave Radiometers) |
| `AIRS_Precipitation_Day` | Precipitation (Day, AIRS, Aqua) |
| `AIRS_Precipitation_Night` | Precipitation (Night, AIRS, Aqua) |
| `GMI_Precipitation_Rate_Asc` | Precipitation Rate (Ascending, GMI, GPM) |
| `TRMM_Precipitation_Rate_Asc` | Precipitation Rate (Ascending, TMI, TRMM) |
| `GMI_Precipitation_Rate_Dsc` | Precipitation Rate (Descending, GMI, GPM) |
| `TRMM_Precipitation_Rate_Dsc` | Precipitation Rate (Descending, TMI, TRMM) |
| `IMERG_Precipitation_Rate` | Precipitation Rate (IMERG) |
| `IMERG_Precipitation_Rate_30min` | Precipitation Rate, 30-minute avg. (IMERG) |
| `NLDAS_Surface_Total_Precipitation_Primary_Monthly` | Precipitation Total (Monthly, Surface, Primary Forcing Data, NLDAS) |
| `Probabilities_of_Urban_Expansion_2000-2030` | Probabilities of Urban Expansion to 2030 (2000-2030) |
| `CALIPSO_Wide_Field_Camera_Radiance_v3-01` | Radiance (L1B, V3-01) |
| `CALIPSO_Wide_Field_Camera_Radiance_v3-02` | Radiance (L1B, V3-02) |
| `MISR_Radiance_Average_Infrared_Color_Monthly` | Radiance Average (An, Infrared Color, Monthly, MISR, Terra) |
| `MISR_Radiance_Average_Natural_Color_Monthly` | Radiance Average (An, Natural Color, Monthly, MISR, Terra) |
| `SSMI_DMSP_F8_Rain_Rate_Over_Oceans_Ascending` | Rain Rate (Ascending, Local AM, DMSP-F8 / SSMI) |
| `SSMI_DMSP_F10_Rain_Rate_Over_Oceans_Ascending` | Rain Rate (Ascending, Local PM, DMSP-F10 / SSMI) |
| `SSMI_DMSP_F11_Rain_Rate_Over_Oceans_Ascending` | Rain Rate (Ascending, Local PM, DMSP-F11 / SSMI) |
| `SSMI_DMSP_F13_Rain_Rate_Over_Oceans_Ascending` | Rain Rate (Ascending, Local PM, DMSP-F13 / SSMI) |
| `SSMI_DMSP_F14_Rain_Rate_Over_Oceans_Ascending` | Rain Rate (Ascending, Local PM, DMSP-F14 / SSMI) |
| `SSMI_DMSP_F15_Rain_Rate_Over_Oceans_Ascending` | Rain Rate (Ascending, Local PM, DMSP-F15 / SSMI) |
| `SSMI_DMSP_F16_Rain_Rate_Over_Oceans_Ascending` | Rain Rate (Ascending, Local PM, DMSP-F16 / SSMIS) |
| `SSMI_DMSP_F17_Rain_Rate_Over_Oceans_Ascending` | Rain Rate (Ascending, Local PM, DMSP-F17 / SSMIS) |
| `SSMI_DMSP_F10_Rain_Rate_Over_Oceans_Descending` | Rain Rate (Descending, Local AM, DMSP-F10 / SSMI) |
| `SSMI_DMSP_F11_Rain_Rate_Over_Oceans_Descending` | Rain Rate (Descending, Local AM, DMSP-F11 / SSMI) |
| `SSMI_DMSP_F13_Rain_Rate_Over_Oceans_Descending` | Rain Rate (Descending, Local AM, DMSP-F13 / SSMI) |
| `SSMI_DMSP_F14_Rain_Rate_Over_Oceans_Descending` | Rain Rate (Descending, Local AM, DMSP-F14 / SSMI) |
| `SSMI_DMSP_F15_Rain_Rate_Over_Oceans_Descending` | Rain Rate (Descending, Local AM, DMSP-F15 / SSMI) |
| `SSMI_DMSP_F16_Rain_Rate_Over_Oceans_Descending` | Rain Rate (Descending, Local AM, DMSP-F16 / SSMIS) |
| `SSMI_DMSP_F17_Rain_Rate_Over_Oceans_Descending` | Rain Rate (Descending, Local AM, DMSP-F17 / SSMIS) |
| `SSMI_DMSP_F8_Rain_Rate_Over_Oceans_Descending` | Rain Rate (Descending, Local PM, DMSP-F8 / SSMI) |
| `GOES-East_ABI_Band2_Red_Visible_1km` | Red Visible (0.64 µm, Band 2, ABI, GOES-East) |
| `GOES-West_ABI_Band2_Red_Visible_1km` | Red Visible (0.64 µm, Band 2, ABI, GOES-West) |
| `Himawari_AHI_Band3_Red_Visible_1km` | Red Visible (0.64 µm, Band 3, AHI, Himawari) |
| `Reference_Features_15m` | Reference Features (15m, OSM) |
| `Reference_Features` | Reference Features (OSM) |
| `Reference_Labels_15m` | Reference Labels (15m, OSM) |
| `Reference_Labels` | Reference Labels (OSM) |
| `MODIS_Combined_L3_Nadir-BRDF_Daily` | Reflectance (L3, Nadir BRDF-Adjusted, Daily, MODIS, Aqua+Terra) |
| `HLS_L30_Nadir_BRDF_Adjusted_Reflectance` | Reflectance (Nadir BRDF-Adjusted, Landsat-8/9 / OLI) |
| `HLS_S30_Nadir_BRDF_Adjusted_Reflectance` | Reflectance (Nadir BRDF-Adjusted, Sentinel-2 / MSI) |
| `AIRS_L2_RelativeHumidity_500hPa_Day` | Relative Humidity (L2, 500 hPa, Day, AIRS, Aqua) |
| `AIRS_L2_RelativeHumidity_500hPa_Night` | Relative Humidity (L2, 500 hPa, Night, AIRS, Aqua) |
| `AIRS_L2_RelativeHumidity_700hPa_Day` | Relative Humidity (L2, 700 hPa, Day, AIRS, Aqua) |
| `AIRS_L2_RelativeHumidity_700hPa_Night` | Relative Humidity (L2, 700 hPa, Night, AIRS, Aqua) |
| `AIRS_L2_RelativeHumidity_850hPa_Day` | Relative Humidity (L2, 850 hPa, Day, AIRS, Aqua) |
| `AIRS_L2_RelativeHumidity_850hPa_Night` | Relative Humidity (L2, 850 hPa, Night, AIRS, Aqua) |
| `MERRA2_Relative_Humidity_After_Moist_700hPa_Monthly` | Relative Humidity After Moist at 700hPa (Monthly, MERRA2) |
| `AIRS_L3_Surface_Relative_Humidity_Daily_Day` | Relative Humidity at Surface (L3, Daytime/Ascending, Daily, AIRS, Aqua) |
| `AIRS_L3_Surface_Relative_Humidity_Monthly_Day` | Relative Humidity at Surface (L3, Daytime/Ascending, Monthly, AIRS, Aqua) |
| `AIRS_L3_Surface_Relative_Humidity_Daily_Night` | Relative Humidity at Surface (L3, Nighttime/Descending, Daily, AIRS, Aqua) |
| `AIRS_L3_Surface_Relative_Humidity_Monthly_Night` | Relative Humidity at Surface (L3, Nighttime/Descending, Monthly, AIRS, Aqua) |
| `GRanD_Reservoirs` | Reservoirs (Global Reservoir and Dam Database) |
| `SMAP_L4_Analyzed_Root_Zone_Soil_Moisture` | Root Zone Soil Moisture (L4, 12z Instantaneous, Model Value-Added, SMAP) |
| `SMAP_L4_Uncertainty_Analyzed_Root_Zone_Soil_Moisture` | Root Zone Soil Moisture Uncertainty (L4, 12z Instantaneous, Model Value-Added, SMAP) |
| `MERRA2_SO2_Column_Mass_Density_Monthly` | SO2 Column Mass Density ENSEMBLE (Monthly, MERRA2) |
| `AMSRE_Sea_Ice_Concentration_12km` | Sea Ice Concentration (12 km, AMSR-E, Aqua) |
| `AMSRUE_Sea_Ice_Concentration_12km` | Sea Ice Concentration (12 km, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Sea_Ice_Concentration_12km` | Sea Ice Concentration (12 km, AMSRU2, GCOM-W1) |
| `AMSRE_Sea_Ice_Concentration_25km` | Sea Ice Concentration (25 km, AMSR-E, Aqua) |
| `AMSRUE_Sea_Ice_Concentration_25km` | Sea Ice Concentration (25 km, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Sea_Ice_Concentration_25km` | Sea Ice Concentration (25 km, AMSRU2, GCOM-W1) |
| `GHRSST_L4_MUR_Sea_Ice_Concentration` | Sea Ice Concentration (L4, MUR, GHRSST) |
| `GHRSST_L4_MUR25_Sea_Ice_Concentration` | Sea Ice Concentration (L4, MUR25, GHRSST) |
| `MODIS_Aqua_L3_Sea_Ice_Daily` | Sea Ice Extent (L3, Daily, MODIS, Aqua) |
| `MODIS_Terra_L3_Sea_Ice_Daily` | Sea Ice Extent (L3, Daily, MODIS, Terra) |
| `VIIRS_NOAA20_L3_Sea_Ice_Daily` | Sea Ice Extent (L3, Daily, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_Sea_Ice_Daily` | Sea Ice Extent (L3, Daily, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Sea_Ice` | Sea Ice Extent (MODIS, Aqua) |
| `MODIS_Terra_Sea_Ice` | Sea Ice Extent (MODIS, Terra) |
| `VIIRS_NOAA20_Sea_Ice` | Sea Ice Extent (VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Sea_Ice` | Sea Ice Extent (VIIRS, NOAA-21) |
| `VIIRS_SNPP_Sea_Ice` | Sea Ice Extent (VIIRS, Suomi NPP) |
| `TOPEX-Poseidon_JASON_Sea_Surface_Currents_Meridional_US_West_Coast_GAFECC` | Sea Surface Currents (Meridional, US West Coast, GAFECC, TOPEX/Poseidon, JASON) |
| `OSCAR_Sea_Surface_Currents_Meridional` | Sea Surface Currents (Zonal, OSCAR) |
| `OSCAR_Sea_Surface_Currents_Zonal` | Sea Surface Currents (Zonal, OSCAR) |
| `TOPEX-Poseidon_JASON_Sea_Surface_Currents_Zonal_US_West_Coast_GAFECC` | Sea Surface Currents (Zonal, US West Coast, GAFECC, TOPEX/Poseidon, JASON) |
| `TOPEX-Poseidon_JASON_Sea_Surface_Height_Anomalies_GDR_Cycles` | Sea Surface Height Anomalies (GDR Cycles, TOPEX/Poseidon, JASON) |
| `JPL_MEaSUREs_L4_Sea_Surface_Height_Anomalies` | Sea Surface Height Anomalies (L4, MEaSUREs) |
| `TOPEX-Poseidon_JASON_Sea_Surface_Height_Anomalies_Reconstructed` | Sea Surface Height Anomalies (Reconstructed, TOPEX/Poseidon, JASON) |
| `TOPEX-Poseidon_JASON_Sea_Surface_Height_Anomalies_US_West_Coast_GAFECC` | Sea Surface Height Anomalies (US West Coast, GAFECC, TOPEX/Poseidon, JASON) |
| `Aquarius_Sea_Surface_Salinity_L3_3Month` | Sea Surface Salinity (L3, 3-Month, SAC-D, Aquarius) |
| `Aquarius_Sea_Surface_Salinity_L3_7Day_RunningMean` | Sea Surface Salinity (L3, 7-Day Running Mean, SAC-D, Aquarius) |
| `Aquarius_Sea_Surface_Salinity_L3_7Day_Snapshot` | Sea Surface Salinity (L3, 7-Day Snapshot, SAC-D, Aquarius) |
| `SMAP_L3_Sea_Surface_Salinity_CAP_8Day_RunningMean` | Sea Surface Salinity (L3, CAP, 8-Day Running Mean, Radiometer, SMAP) |
| `SMAP_L3_Sea_Surface_Salinity_CAP_Monthly` | Sea Surface Salinity (L3, CAP, Monthly, Radiometer, SMAP) |
| `Aquarius_Sea_Surface_Salinity_L3_Daily` | Sea Surface Salinity (L3, Daily, SAC-D, Aquarius) |
| `Aquarius_Sea_Surface_Salinity_L3_Monthly` | Sea Surface Salinity (L3, Monthly, SAC-D, Aquarius) |
| `SMAP_L3_Sea_Surface_Salinity_REMSS_8Day_RunningMean` | Sea Surface Salinity (L3, REMSS, 8-Day Running Mean, Radiometer, SMAP) |
| `SMAP_L3_Sea_Surface_Salinity_REMSS_Monthly` | Sea Surface Salinity (L3, REMSS, Monthly, Radiometer, SMAP) |
| `MODIS_Aqua_L2_Sea_Surface_Temp_Day` | Sea Surface Temperature (Day, L2, MODIS, Aqua) |
| `MODIS_Terra_L2_Sea_Surface_Temp_Day` | Sea Surface Temperature (Day, L2, MODIS, Terra) |
| `VIIRS_SNPP_L2_Sea_Surface_Temp_Day` | Sea Surface Temperature (Day, L2, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_SST_Thermal_4km_Day_8Day` | Sea Surface Temperature (L3, Day, 8-Day, Thermal, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_4km_Day_8Day` | Sea Surface Temperature (L3, Day, 8-Day, Thermal, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_9km_Day_8Day` | Sea Surface Temperature (L3, Day, 8-Day, Thermal, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_9km_Day_8Day` | Sea Surface Temperature (L3, Day, 8-Day, Thermal, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_4km_Day_Annual` | Sea Surface Temperature (L3, Day, Annual, Thermal, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_4km_Day_Annual` | Sea Surface Temperature (L3, Day, Annual, Thermal, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_9km_Day_Annual` | Sea Surface Temperature (L3, Day, Annual, Thermal, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_9km_Day_Annual` | Sea Surface Temperature (L3, Day, Annual, Thermal, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_4km_Day_Daily` | Sea Surface Temperature (L3, Day, Daily, Thermal, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_4km_Day_Daily` | Sea Surface Temperature (L3, Day, Daily, Thermal, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_9km_Day_Daily` | Sea Surface Temperature (L3, Day, Daily, Thermal, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_9km_Day_Daily` | Sea Surface Temperature (L3, Day, Daily, Thermal, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_4km_Day_Monthly` | Sea Surface Temperature (L3, Day, Monthly, Thermal, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_4km_Day_Monthly` | Sea Surface Temperature (L3, Day, Monthly, Thermal, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_9km_Day_Monthly` | Sea Surface Temperature (L3, Day, Monthly, Thermal, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_9km_Day_Monthly` | Sea Surface Temperature (L3, Day, Monthly, Thermal, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_MidIR_4km_Night_8Day` | Sea Surface Temperature (L3, Night, 8-Day, Mid Infrared, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_MidIR_4km_Night_8Day` | Sea Surface Temperature (L3, Night, 8-Day, Mid Infrared, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_MidIR_9km_Night_8Day` | Sea Surface Temperature (L3, Night, 8-Day, Mid Infrared, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_MidIR_9km_Night_8Day` | Sea Surface Temperature (L3, Night, 8-Day, Mid Infrared, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_4km_Night_8Day` | Sea Surface Temperature (L3, Night, 8-Day, Thermal, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_4km_Night_8Day` | Sea Surface Temperature (L3, Night, 8-Day, Thermal, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_9km_Night_8Day` | Sea Surface Temperature (L3, Night, 8-Day, Thermal, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_9km_Night_8Day` | Sea Surface Temperature (L3, Night, 8-Day, Thermal, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_MidIR_4km_Night_Annual` | Sea Surface Temperature (L3, Night, Annual, Mid Infrared, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_MidIR_4km_Night_Annual` | Sea Surface Temperature (L3, Night, Annual, Mid Infrared, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_MidIR_9km_Night_Annual` | Sea Surface Temperature (L3, Night, Annual, Mid Infrared, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_MidIR_9km_Night_Annual` | Sea Surface Temperature (L3, Night, Annual, Mid Infrared, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_4km_Night_Annual` | Sea Surface Temperature (L3, Night, Annual, Thermal, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_4km_Night_Annual` | Sea Surface Temperature (L3, Night, Annual, Thermal, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_9km_Night_Annual` | Sea Surface Temperature (L3, Night, Annual, Thermal, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_9km_Night_Annual` | Sea Surface Temperature (L3, Night, Annual, Thermal, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_MidIR_4km_Night_Daily` | Sea Surface Temperature (L3, Night, Daily, Mid Infrared, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_MidIR_4km_Night_Daily` | Sea Surface Temperature (L3, Night, Daily, Mid Infrared, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_MidIR_9km_Night_Daily` | Sea Surface Temperature (L3, Night, Daily, Mid Infrared, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_MidIR_9km_Night_Daily` | Sea Surface Temperature (L3, Night, Daily, Mid Infrared, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_4km_Night_Daily` | Sea Surface Temperature (L3, Night, Daily, Thermal, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_4km_Night_Daily` | Sea Surface Temperature (L3, Night, Daily, Thermal, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_9km_Night_Daily` | Sea Surface Temperature (L3, Night, Daily, Thermal, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_9km_Night_Daily` | Sea Surface Temperature (L3, Night, Daily, Thermal, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_MidIR_4km_Night_Monthly` | Sea Surface Temperature (L3, Night, Monthly, Mid Infrared, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_MidIR_4km_Night_Monthly` | Sea Surface Temperature (L3, Night, Monthly, Mid Infrared, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_MidIR_9km_Night_Monthly` | Sea Surface Temperature (L3, Night, Monthly, Mid Infrared, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_MidIR_9km_Night_Monthly` | Sea Surface Temperature (L3, Night, Monthly, Mid Infrared, 9 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_4km_Night_Monthly` | Sea Surface Temperature (L3, Night, Monthly, Thermal, 4 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_4km_Night_Monthly` | Sea Surface Temperature (L3, Night, Monthly, Thermal, 4 km, MODIS, Terra) |
| `MODIS_Aqua_L3_SST_Thermal_9km_Night_Monthly` | Sea Surface Temperature (L3, Night, Monthly, Thermal, 9 km, MODIS, Aqua) |
| `MODIS_Terra_L3_SST_Thermal_9km_Night_Monthly` | Sea Surface Temperature (L3, Night, Monthly, Thermal, 9 km, MODIS, Terra) |
| `AVHRR_MetOp-A_L3U_Sea_Surface_Temperature` | Sea Surface Temperature (L3U, AVHRR, Metop-A, NOAA) |
| `AVHRR_MetOp-B_L3U_Sea_Surface_Temperature` | Sea Surface Temperature (L3U, AVHRR, Metop-B, NOAA) |
| `AVHRR_MetOp-C_L3U_Sea_Surface_Temperature` | Sea Surface Temperature (L3U, AVHRR, Metop-C, NOAA) |
| `GHRSST_L4_AVHRR-OI_Sea_Surface_Temperature` | Sea Surface Temperature (L4, AVHRR-OI) |
| `GHRSST_L4_GAMSSA_GDS2_Sea_Surface_Temperature` | Sea Surface Temperature (L4, GAMSSA GDS2, GHRSST) |
| `GHRSST_L4_GAMSSA_GDS2_Sea_Ice_Concentration` | Sea Surface Temperature (L4, GAMSSA GDS2, GHRSST) |
| `GHRSST_L4_MUR25_Sea_Surface_Temperature` | Sea Surface Temperature (L4, MUR25, GHRSST) |
| `GHRSST_L4_MUR_Sea_Surface_Temperature` | Sea Surface Temperature (L4, MUR, GHRSST) |
| `MODIS_Aqua_L2_Sea_Surface_Temp_Night` | Sea Surface Temperature (Night, L2, MODIS, Aqua) |
| `MODIS_Terra_L2_Sea_Surface_Temp_Night` | Sea Surface Temperature (Night, L2, MODIS, Terra) |
| `VIIRS_SNPP_L2_Sea_Surface_Temp_Night` | Sea Surface Temperature (Night, L2, VIIRS, Suomi NPP) |
| `GHRSST_L4_MUR_Sea_Surface_Temperature_Anomalies` | Sea Surface Temperature Anomalies (L4, MUR, GHRSST) |
| `GHRSST_L4_MUR25_Sea_Surface_Temperature_Anomalies` | Sea Surface Temperature Anomalies (L4, MUR25, GHRSST) |
| `GRUMP_Settlements` | Settlements (Global Rural-Urban Mapping Project, Best Available) |
| `PACE-PAX_RV-Shearwater_Ship_Track` | Ship Track (Per Cruise, IWG1, R/V Shearwater, PACE-PAX) |
| `SMAP_L3_Active_Sigma0_HH` | Sigma0 (L3, Active, HH Polarization, Radar, SMAP) |
| `SMAP_L3_Active_Sigma0_VV` | Sigma0 (L3, Active, VV Polarization, Radar, SMAP) |
| `SMAP_L3_Active_Sigma0_XPOL` | Sigma0 (L3, Active, XPOL Polarization, Radar, SMAP) |
| `SMAP_L3_Active_Sigma0_HH_QA` | Sigma0 QA (L3, Active, HH Polarization, Radar, SMAP) |
| `SMAP_L3_Active_Sigma0_VV_QA` | Sigma0 QA (L3, Active, VV Polarization, Radar, SMAP) |
| `SMAP_L3_Active_Sigma0_XPOL_QA` | Sigma0 QA (L3, Active, XPOL Polarization, Radar, SMAP) |
| `SMAP_L3_Active_Sigma0_HH_RFI` | Sigma0 RFI (L3, Active, HH Polarization, Radar, SMAP) |
| `SMAP_L3_Active_Sigma0_VV_RFI` | Sigma0 RFI (L3, Active, VV Polarization, Radar, SMAP) |
| `SMAP_L3_Active_Sigma0_XPOL_RFI` | Sigma0 RFI (L3, Active, XPOL Polarization, Radar, SMAP) |
| `MODIS_Aqua_L3_Snow_Cover_Monthly_Average_Pct` | Snow Cover (L3, Monthly Average Percent, MODIS, Aqua) |
| `MODIS_Terra_L3_Snow_Cover_Monthly_Average_Pct` | Snow Cover (L3, Monthly Average Percent, MODIS, Terra) |
| `MODIS_Aqua_L3_NDSI_Snow_Cover_Daily` | Snow Cover (Normalized Difference Snow Index, L3, Daily, MODIS, Aqua) |
| `MODIS_Terra_L3_NDSI_Snow_Cover_Daily` | Snow Cover (Normalized Difference Snow Index, L3, Daily, MODIS, Terra) |
| `MODIS_Aqua_NDSI_Snow_Cover` | Snow Cover (Normalized Difference Snow Index, MODIS, Aqua) |
| `MODIS_Terra_NDSI_Snow_Cover` | Snow Cover (Normalized Difference Snow Index, MODIS, Terra) |
| `VIIRS_NOAA20_NDSI_Snow_Cover` | Snow Cover (Normalized Difference Snow Index, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_NDSI_Snow_Cover` | Snow Cover (Normalized Difference Snow Index, VIIRS, NOAA-21) |
| `VIIRS_SNPP_NDSI_Snow_Cover` | Snow Cover (Normalized Difference Snow Index, VIIRS, Suomi NPP) |
| `MERRA2_Snow_Depth_Over_Glaciated_Surface_Monthly` | Snow Depth Over Glaciated Surface (Monthly, MERRA2) |
| `AMSRE_Snow_Depth_Over_Ice` | Snow Depth Over Ice (12 km, AMSR-E, Aqua) |
| `MODIS_Aqua_L3_Snow_Extent_8Day` | Snow Extent (L3, 8-Day, MODIS, Aqua) |
| `MODIS_Terra_L3_Snow_Extent_8Day` | Snow Extent (L3, 8-Day, MODIS, Terra) |
| `SMAP_L4_Snow_Mass` | Snow Mass (L4, 12z-3z Average, Model Value-Added, SMAP) |
| `AMSRUE_Snow_Water_Equivalent_5Day` | Snow Water Equivalent (25 km, 5-Day, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Snow_Water_Equivalent_5Day` | Snow Water Equivalent (25 km, 5Day, AMSRU2, GCOM-W1) |
| `AMSRUE_Snow_Water_Equivalent_Daily` | Snow Water Equivalent (25 km, Daily, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Snow_Water_Equivalent_Daily` | Snow Water Equivalent (25 km, Daily, AMSRU2, GCOM-W1) |
| `AMSRUE_Snow_Water_Equivalent_Monthly` | Snow Water Equivalent (25 km, Monthly, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Snow_Water_Equivalent_Monthly` | Snow Water Equivalent (25 km, Monthly, AMSRU2, GCOM-W1) |
| `MERRA2_Snowfall_Monthly` | Snowfall (Monthly, MERRA2) |
| `Aquarius_Soil_Moisture_Daily` | Soil Moisture (Daily, Radiometer, Aquarius, SAC-D) |
| `SMAP_Sentinel-1_L2_Active_Passive_Soil_Moisture` | Soil Moisture (L2, Active-Passive, Radiometer/SMAP, Radar/Sentinel-1) |
| `SMAP_L2_Passive_Enhanced_Day_Soil_Moisture_Option3` | Soil Moisture (L2, Passive Enhanced, Day, Dual Channel Algorithm, Radiometer, SMAP) |
| `SMAP_L2_Passive_Enhanced_Day_Soil_Moisture_Option1` | Soil Moisture (L2, Passive Enhanced, Day, Single Channel Algorithm, H Polarization, Radiometer, SMAP) |
| `SMAP_L2_Passive_Enhanced_Day_Soil_Moisture_Option2` | Soil Moisture (L2, Passive Enhanced, Day, Single Channel Algorithm, V Polarization, Radiometer, SMAP) |
| `SMAP_L2_Passive_Enhanced_Night_Soil_Moisture_Option3` | Soil Moisture (L2, Passive Enhanced, Night, Dual Channel Algorithm, Radiometer, SMAP) |
| `SMAP_L2_Passive_Enhanced_Night_Soil_Moisture_Option1` | Soil Moisture (L2, Passive Enhanced, Night, Single Channel Algorithm, H Polarization, Radiometer, SMAP) |
| `SMAP_L2_Passive_Enhanced_Night_Soil_Moisture_Option2` | Soil Moisture (L2, Passive Enhanced, Night, Single Channel Algorithm, V Polarization, Radiometer, SMAP) |
| `SMAP_L2_Passive_Day_Soil_Moisture_Option3` | Soil Moisture (L2, Passive, Day, Dual Channel Algorithm, Radiometer, SMAP) |
| `SMAP_L2_Passive_Day_Soil_Moisture_Option1` | Soil Moisture (L2, Passive, Day, Single Channel Algorithm, H Polarization, Radiometer, SMAP) |
| `SMAP_L2_Passive_Day_Soil_Moisture_Option2` | Soil Moisture (L2, Passive, Day, Single Channel Algorithm, V Polarization, Radiometer, SMAP) |
| `SMAP_L2_Passive_Night_Soil_Moisture_Option3` | Soil Moisture (L2, Passive, Night, Dual Channel Algorithm, Radiometer, SMAP) |
| `SMAP_L2_Passive_Night_Soil_Moisture_Option1` | Soil Moisture (L2, Passive, Night, Single Channel Algorithm, H Polarization, Radiometer, SMAP) |
| `SMAP_L2_Passive_Night_Soil_Moisture_Option2` | Soil Moisture (L2, Passive, Night, Single Channel Algorithm, V Polarization, Radiometer, SMAP) |
| `SMAP_L3_Active_Soil_Moisture` | Soil Moisture (L3, Active, Radar, SMAP) |
| `SMAP_L3_Active_Passive_Soil_Moisture` | Soil Moisture (L3, Active/Passive, Radar/Radiometer, SMAP) |
| `CYGNSS_L3_Soil_Moisture_SDR_Daily` | Soil Moisture (L3, CYGNSS / DDMI) |
| `SMAP_L3_Passive_Enhanced_Day_Soil_Moisture` | Soil Moisture (L3, Passive Enhanced, Day, Radiometer, SMAP) |
| `SMAP_L3_Passive_Enhanced_Night_Soil_Moisture` | Soil Moisture (L3, Passive Enhanced, Night, Radiometer, SMAP) |
| `SMAP_L3_Passive_Day_Soil_Moisture` | Soil Moisture (L3, Passive, Day, Radiometer, SMAP) |
| `SMAP_L3_Passive_Night_Soil_Moisture` | Soil Moisture (L3, Passive, Night, Radiometer, SMAP) |
| `NLDAS_Underground_Soil_Moisture_Noah_Monthly` | Soil Moisture (Monthly, 0 - 100 cm, Noah LSM, NLDAS) |
| `GLDAS_Underground_Soil_Moisture_Monthly` | Soil Moisture (Monthly, 0-10 cm, Noah LSM, GLDAS) |
| `AMSRE_Soil_Moisture_NPD_Day` | Soil Moisture (Normalized Polarization Difference, Day, AMSR-E, Aqua) |
| `AMSRUE_Soil_Moisture_NPD_Day` | Soil Moisture (Normalized Polarization Difference, Day, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Soil_Moisture_NPD_Day` | Soil Moisture (Normalized Polarization Difference, Day, AMSRU2, GCOM-W1) |
| `AMSRU2_Soil_Moisture_SCA_Day` | Soil Moisture (Normalized Polarization Difference, Day, AMSRU2, GCOM-W1) |
| `AMSRE_Soil_Moisture_NPD_Night` | Soil Moisture (Normalized Polarization Difference, Night, AMSR-E, Aqua) |
| `AMSRUE_Soil_Moisture_NPD_Night` | Soil Moisture (Normalized Polarization Difference, Night, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Soil_Moisture_NPD_Night` | Soil Moisture (Normalized Polarization Difference, Night, AMSRU2, GCOM-W1) |
| `AMSRE_Soil_Moisture_SCA_Day` | Soil Moisture (Single Channel Algorithm, Day, AMSR-E, Aqua) |
| `AMSRUE_Soil_Moisture_SCA_Day` | Soil Moisture (Single Channel Algorithm, Day, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRE_Soil_Moisture_SCA_Night` | Soil Moisture (Single Channel Algorithm, Night, AMSR-E, Aqua) |
| `AMSRUE_Soil_Moisture_SCA_Night` | Soil Moisture (Single Channel Algorithm, Night, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Soil_Moisture_SCA_Night` | Soil Moisture (Single Channel Algorithm, Night, AMSRU2, GCOM-W1) |
| `Aquarius_Soil_Moisture_Weekly` | Soil Moisture (Weekly, Radiometer, Aquarius, SAC-D) |
| `MERRA2_Soil_Water_Root_Zone_Monthly` | Soil Water Root Zone (Monthly, MERRA2) |
| `OCO-2_Solar_Induced_Florescence_Blended` | Solar Induced Chlorophyll Florescence (Blended, OCO-2) |
| `OCO-3_Solar_Induced_Florescence_Blended` | Solar Induced Chlorophyll Florescence (Blended, OCO-3) |
| `OCO-2_Solar_Induced_Florescence_757nm` | Solar-induced Chlorophyll Fluorescence (757nm, OCO-2) |
| `OCO-3_Solar_Induced_Florescence_757nm` | Solar-induced Chlorophyll Fluorescence (757nm, OCO-3) |
| `OCO-2_Solar_Induced_Florescence_771nm` | Solar-induced Chlorophyll Fluorescence (771nm, OCO-2) |
| `OCO-3_Solar_Induced_Florescence_771nm` | Solar-induced Chlorophyll Fluorescence (771nm, OCO-3) |
| `OMPS_NOAA21_LimbProfiler_Aerosol_OpticalDepth` | Stratospheric Aerosol Optical Depth (OMPS Limb Profiler, NOAA-21) |
| `OMPS_SNPP_LimbProfiler_Aerosol_OpticalDepth` | Stratospheric Aerosol Optical Depth (OMPS Limb Profiler, Suomi NPP) |
| `MLS_SO2_147hPa_Day` | Sulfur Dioxide (147 hPa, Day, MLS, Aura) |
| `MLS_SO2_147hPa_Night` | Sulfur Dioxide (147 hPa, Night, MLS, Aura) |
| `TROPOMI_L2_Sulfur_Dioxide_Total_Vertical_Column` | Sulfur Dioxide (L2, Total Vertical Column, TROPOMI, Sentinel-5P) |
| `OMI_SO2_Lower_Troposphere` | Sulfur Dioxide (Lower Troposphere, OMI, Aura) |
| `OMPS_NOAA20_SO2_Lower_Troposphere` | Sulfur Dioxide (Lower Troposphere, OMPS, NOAA-20) |
| `OMPS_SO2_Lower_Troposphere` | Sulfur Dioxide (Lower Troposphere, OMPS, Suomi NPP) |
| `OMI_SO2_Middle_Troposphere` | Sulfur Dioxide (Middle Troposphere, OMI, Aura) |
| `OMPS_NOAA20_SO2_Middle_Troposphere` | Sulfur Dioxide (Middle Troposphere, OMPS, NOAA-20) |
| `OMPS_SO2_Middle_Troposphere` | Sulfur Dioxide (Middle Troposphere, OMPS, Suomi NPP) |
| `OMI_SO2_Planetary_Boundary_Layer` | Sulfur Dioxide (Planetary Boundary Layer, OMI, Aura) |
| `OMPS_NOAA20_SO2_Planetary_Boundary_Layer` | Sulfur Dioxide (Planetary Boundary Layer, OMPS, NOAA-20) |
| `OMPS_SO2_Planetary_Boundary_Layer` | Sulfur Dioxide (Planetary Boundary Layer, OMPS, Suomi NPP) |
| `AIRS_Prata_SO2_Index_Day` | Sulfur Dioxide (Prata, Day, AIRS, Aqua) |
| `AIRS_Prata_SO2_Index_Night` | Sulfur Dioxide (Prata, Night, AIRS, Aqua) |
| `OMI_SO2_Upper_Troposphere_and_Stratosphere` | Sulfur Dioxide (Upper Troposphere and Stratosphere, OMI, Aura) |
| `OMPS_NOAA20_SO2_Upper_Troposphere_and_Stratosphere` | Sulfur Dioxide (Upper Troposphere and Stratosphere, OMPS, NOAA-20) |
| `OMPS_SO2_Upper_Troposphere_and_Stratosphere` | Sulfur Dioxide (Upper Troposphere and Stratosphere, OMPS, Suomi NPP) |
| `AIRS_L2_Sulfur_Dioxide_Brightness_Temperature_Difference_Day` | Sulfur Dioxide Brightness Temperature Difference (L2, Day, AIRS, Aqua) |
| `AIRS_L2_Sulfur_Dioxide_Brightness_Temperature_Difference_Night` | Sulfur Dioxide Brightness Temperature Difference (L2, Night, AIRS, Aqua) |
| `Summer_Day_Max_Land_Surface_Temp_2013` | Summer Daytime Maximum Temperature (Global Summer LST Grids, 2013) |
| `UHI_Urban-Rural_Summer_Day_Max_Land_Surface_Temp_Difference_2013` | Summer Daytime Urban-Rural Land Surface Temperature Difference (Urban Heat Island, 2013) |
| `Summer_Night_Min_Land_Surface_Temp_2013` | Summer Nighttime Minimum Temperature (Global Summer LST Grids, 2013) |
| `UHI_Urban-Rural_Summer_Night_Min_Land_Surface_Temp_Difference_2013` | Summer Nighttime Urban-Rural Land Surface Temperature Difference (Urban Heat Island, 2013) |
| `AIRS_L2_Surface_Air_Temperature_Day` | Surface Air Temperature (L2, Day, AIRS, Aqua) |
| `AIRS_L2_Surface_Air_Temperature_Night` | Surface Air Temperature (L2, Night, AIRS, Aqua) |
| `MERRA2_Surface_Albedo_Monthly` | Surface Albedo (Monthly, MERRA2) |
| `CERES_EBAF_Surface_CRE_Net_Longwave_Flux_Monthly` | Surface CRE Net Longwave Flux (Monthly, Energy Balanced and Filled, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_CRE_Net_Shortwave_Flux_Monthly` | Surface CRE Net Shortwave Flux (Monthly, Energy Balanced and Filled, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_CRE_Net_Total_Flux_Monthly` | Surface CRE Net Total Flux (Monthly, Energy Balanced and Filled, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_Longwave_Flux_Down_All_Sky_Monthly` | Surface Longwave Flux (Monthly, Energy Balanced and Filled, Down, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_Longwave_Flux_Down_Clear_Sky_Monthly` | Surface Longwave Flux (Monthly, Energy Balanced and Filled, Down, Clear-Sky, CERES, Terra) |
| `CERES_EBAF_Surface_Longwave_Flux_Up_All_Sky_Monthly` | Surface Longwave Flux (Monthly, Energy Balanced and Filled, Up, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_Longwave_Flux_Up_Clear_Sky_Monthly` | Surface Longwave Flux (Monthly, Energy Balanced and Filled, Up, Clear-Sky, CERES, Terra) |
| `CERES_EBAF_Surface_Net_Longwave_Flux_All_Sky_Monthly` | Surface Net Longwave Flux (Monthly, Energy Balanced and Filled, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_Net_Longwave_Flux_Clear_Sky_Monthly` | Surface Net Longwave Flux (Monthly, Energy Balanced and Filled, Clear-Sky, CERES, Terra) |
| `CERES_EBAF_Surface_Net_Shortwave_Flux_All_Sky_Monthly` | Surface Net Shortwave Flux (Monthly, Energy Balanced and Filled, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_Net_Shortwave_Flux_Clear_Sky_Monthly` | Surface Net Shortwave Flux (Monthly, Energy Balanced and Filled, Clear-Sky, CERES, Terra) |
| `CERES_EBAF_Surface_Net_Total_Flux_All_Sky_Monthly` | Surface Net Total Flux (Monthly, Energy Balanced and Filled, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_Net_Total_Flux_Clear_Sky_Monthly` | Surface Net Total Flux (Monthly, Energy Balanced and Filled, Clear-Sky, CERES, Terra) |
| `Landsat_WELD_NDVI_Global_Annual` | Surface Normalized Difference Vegetation Index (NDVI) (NBAR, Global, Annual, v3.1, Landsat / WELD) |
| `Landsat_WELD_NDVI_Global_Monthly` | Surface Normalized Difference Vegetation Index (NDVI) (NBAR, Global, Monthly, v3.1, Landsat / WELD) |
| `AMSRU2_Surface_Precipitation_Day` | Surface Precipitation (Day, AMSRU2, GCOM-W1) |
| `AMSRUE_Surface_Precipitation_Day` | Surface Precipitation (Day, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU2_Surface_Precipitation_Night` | Surface Precipitation (Night, AMSRU2, GCOM-W1) |
| `AMSRUE_Surface_Precipitation_Night` | Surface Precipitation (Night, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRE_Surface_Precipitation_Rate_Day` | Surface Precipitation Rate (Day, AMSR-E, Aqua) |
| `AMSRE_Surface_Precipitation_Rate_Night` | Surface Precipitation Rate (Night, AMSR-E, Aqua) |
| `MERRA_Surface_Pressure_Monthly` | Surface Pressure (Monthly, MERRA) |
| `MERRA2_Surface_Pressure_Monthly` | Surface Pressure (Monthly, MERRA2) |
| `Landsat_WELD_CorrectedReflectance_Bands157_Global_Annual` | Surface Reflectance (NBAR, Bands 1-5-7, Global, Annual, v3.1, Landsat / WELD) |
| `Landsat_WELD_CorrectedReflectance_Bands157_Global_Monthly` | Surface Reflectance (NBAR, Bands 1-5-7, Global, Monthly, v3.1, Landsat / WELD) |
| `Landsat_WELD_CorrectedReflectance_Bands743_Global_Annual` | Surface Reflectance (NBAR, Bands 7-4-3, Global, Annual, v3.1, Landsat / WELD) |
| `Landsat_WELD_CorrectedReflectance_Bands743_Global_Monthly` | Surface Reflectance (NBAR, Bands 7-4-3, Global, Monthly, v3.1, Landsat / WELD) |
| `Landsat_WELD_CorrectedReflectance_TrueColor_Global_Annual` | Surface Reflectance (NBAR, True Color, Global, Annual, v3.1, Landsat / WELD) |
| `Landsat_WELD_CorrectedReflectance_TrueColor_Global_Monthly` | Surface Reflectance (NBAR, True Color, Global, Monthly, v3.1, Landsat / WELD) |
| `AIRS_L2_Surface_Relative_Humidity_Day` | Surface Relative Humidity (L2, Day, AIRS, Aqua) |
| `AIRS_L2_Surface_Relative_Humidity_Night` | Surface Relative Humidity (L2, Night, AIRS, Aqua) |
| `CERES_EBAF_Surface_Shortwave_Flux_Down_All_Sky_Monthly` | Surface Shortwave Flux (Monthly, Energy Balanced and Filled, Down, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_Shortwave_Flux_Down_Clear_Sky_Monthly` | Surface Shortwave Flux (Monthly, Energy Balanced and Filled, Down, Clear-Sky, CERES, Terra) |
| `CERES_EBAF_Surface_Shortwave_Flux_Up_All_Sky_Monthly` | Surface Shortwave Flux (Monthly, Energy Balanced and Filled, Up, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_Surface_Shortwave_Flux_Up_Clear_Sky_Monthly` | Surface Shortwave Flux (Monthly, Energy Balanced and Filled, Up, Clear-Sky, CERES, Terra) |
| `AIRS_L2_Surface_Skin_Temperature_Day` | Surface Skin Temperature (L2, Day, AIRS, Aqua) |
| `AIRS_L2_Surface_Skin_Temperature_Night` | Surface Skin Temperature (L2, Night, AIRS, Aqua) |
| `AIRS_L3_Surface_Skin_Temperature_Daily_Day` | Surface Skin Temperature (L3, Daytime/Ascending, Daily, AIRS, Aqua) |
| `AIRS_L3_Surface_Skin_Temperature_Monthly_Day` | Surface Skin Temperature (L3, Daytime/Ascending, Monthly, AIRS, Aqua) |
| `AIRS_L3_Surface_Skin_Temperature_Daily_Night` | Surface Skin Temperature (L3, Nighttime/Descending, Daily, AIRS, Aqua) |
| `AIRS_L3_Surface_Skin_Temperature_Monthly_Night` | Surface Skin Temperature (L3, Nighttime/Descending, Monthly, AIRS, Aqua) |
| `MERRA_Surface_Skin_Temperature_Monthly` | Surface Skin Temperature (Monthly, MERRA) |
| `MERRA2_Surface_Skin_Temperature_Monthly` | Surface Skin Temperature (Monthly, MERRA2) |
| `SMAP_L4_Analyzed_Surface_Soil_Moisture` | Surface Soil Moisture (L4, 12z Instantaneous, Model Value-Added, SMAP) |
| `LPRM_AMSRE_Surface_Soil_Moisture_C_Band_Day_Daily` | Surface Soil Moisture C-band (Day, L3, LPRM, AMSR-E, Aqua) |
| `LPRM_AMSRE_Surface_Soil_Moisture_C_Band_Night_Daily` | Surface Soil Moisture C-band (Night, L3, LPRM, AMSR-E, Aqua) |
| `LPRM_AMSR2_Surface_Soil_Moisture_C1_Band_Day_Daily` | Surface Soil Moisture C1-band (Day, L3, LPRM, AMSR2, GCOM-W1) |
| `LPRM_AMSR2_Downscaled_Surface_Soil_Moisture_C1_Band_Day_Daily` | Surface Soil Moisture C1-band (Downscaled, Day, L3, LPRM, AMSR2, GCOM-W1) |
| `LPRM_AMSR2_Downscaled_Surface_Soil_Moisture_C1_Band_Night_Daily` | Surface Soil Moisture C1-band (Downscaled, Night, L3, LPRM, AMSR2, GCOM-W1) |
| `LPRM_AMSR2_Surface_Soil_Moisture_C1_Band_Night_Daily` | Surface Soil Moisture C1-band (Night, L3, LPRM, AMSR2, GCOM-W1) |
| `SMAP_L4_Uncertainty_Analyzed_Surface_Soil_Moisture` | Surface Soil Moisture Uncertainty (L4, 12z Instantaneous, Model Value-Added, SMAP) |
| `LPRM_TMI_Surface_Soil_Moisture_X_Band_Day_Daily` | Surface Soil Moisture X-band (Day, L3, LPRM, TMI, TRMM) |
| `LPRM_TMI_Surface_Soil_Moisture_X_Band_Night_Daily` | Surface Soil Moisture X-band (Night, L3, LPRM, TMI, TRMM) |
| `SMAP_L4_Soil_Temperature_Layer_1` | Surface Soil Temperature (L4, 12z Instantaneous, Model Value-Added, SMAP) |
| `CERES_Combined_Surface_UV_Index_All_Sky_Daily` | Surface UV Index (Daily, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Terra_Surface_UV_Index_All_Sky_Monthly` | Surface UV Index (Monthly, All-Sky, CERES, Aqua+Terra) |
| `CERES_Combined_Surface_UV_Index_All_Sky_Monthly` | Surface UV Index (Monthly, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `SSMI_DMSP_F8_Wind_Speed_Over_Oceans_Ascending` | Surface Wind Speed (Ascending, Local AM, DMSP-F8 / SSMI) |
| `SSMI_DMSP_F10_Wind_Speed_Over_Oceans_Ascending` | Surface Wind Speed (Ascending, Local PM, DMSP-F10 / SSMI) |
| `SSMI_DMSP_F11_Wind_Speed_Over_Oceans_Ascending` | Surface Wind Speed (Ascending, Local PM, DMSP-F11 / SSMI) |
| `SSMI_DMSP_F13_Wind_Speed_Over_Oceans_Ascending` | Surface Wind Speed (Ascending, Local PM, DMSP-F13 / SSMI) |
| `SSMI_DMSP_F14_Wind_Speed_Over_Oceans_Ascending` | Surface Wind Speed (Ascending, Local PM, DMSP-F14 / SSMI) |
| `SSMI_DMSP_F15_Wind_Speed_Over_Oceans_Ascending` | Surface Wind Speed (Ascending, Local PM, DMSP-F15 / SSMI) |
| `SSMI_DMSP_F16_Wind_Speed_Over_Oceans_Ascending` | Surface Wind Speed (Ascending, Local PM, DMSP-F16 / SSMIS) |
| `SSMI_DMSP_F17_Wind_Speed_Over_Oceans_Ascending` | Surface Wind Speed (Ascending, Local PM, DMSP-F17 / SSMIS) |
| `SSMI_DMSP_F10_Wind_Speed_Over_Oceans_Descending` | Surface Wind Speed (Descending, Local AM, DMSP-F10 / SSMI) |
| `SSMI_DMSP_F11_Wind_Speed_Over_Oceans_Descending` | Surface Wind Speed (Descending, Local AM, DMSP-F11 / SSMI) |
| `SSMI_DMSP_F13_Wind_Speed_Over_Oceans_Descending` | Surface Wind Speed (Descending, Local AM, DMSP-F13 / SSMI) |
| `SSMI_DMSP_F14_Wind_Speed_Over_Oceans_Descending` | Surface Wind Speed (Descending, Local AM, DMSP-F14 / SSMI) |
| `SSMI_DMSP_F15_Wind_Speed_Over_Oceans_Descending` | Surface Wind Speed (Descending, Local AM, DMSP-F15 / SSMI) |
| `SSMI_DMSP_F16_Wind_Speed_Over_Oceans_Descending` | Surface Wind Speed (Descending, Local AM, DMSP-F16 / SSMIS) |
| `SSMI_DMSP_F17_Wind_Speed_Over_Oceans_Descending` | Surface Wind Speed (Descending, Local AM, DMSP-F17 / SSMIS) |
| `SSMI_DMSP_F8_Wind_Speed_Over_Oceans_Descending` | Surface Wind Speed (Descending, Local PM, DMSP-F8 / SSMI) |
| `MERRA2_Surface_Wind_Speed_Monthly` | Surface Wind Speed (Monthly, MERRA2) |
| `MISR_TOA_Albedo_Average_Red_Monthly` | TOA Albedo Average (Red, Monthly, MISR, Terra) |
| `CERES_EBAF_TOA_CRE_Longwave_Flux_Monthly` | TOA CRE Longwave Flux (Monthly, Energy Balanced and Filled, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_TOA_CRE_Net_Flux_Monthly` | TOA CRE Net Flux (Monthly, Energy Balanced and Filled, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_TOA_CRE_Shortwave_Flux_Monthly` | TOA CRE Shortwave Flux (Monthly, Energy Balanced and Filled, CERES, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Longwave_Flux_All_Sky_Daily` | TOA Longwave Flux (Daily, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Longwave_Flux_Clear_Sky_Daily` | TOA Longwave Flux (Daily, Clear-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Longwave_Flux_All_Sky_Monthly` | TOA Longwave Flux (Monthly, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Longwave_Flux_Clear_Sky_Monthly` | TOA Longwave Flux (Monthly, Clear-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_TOA_Longwave_Flux_All_Sky_Monthly` | TOA Longwave Flux (Monthly, Energy Balanced and Filled, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_TOA_Longwave_Flux_Clear_Sky_Monthly` | TOA Longwave Flux (Monthly, Energy Balanced and Filled, Clear-Sky, CERES, Terra) |
| `CERES_Terra_TOA_Longwave_Flux_All_Sky_Monthly` | TOA Longwave Flux All-Sky (Monthly, CERES, Terra) |
| `CERES_Terra_TOA_Longwave_Flux_Clear_Sky_Monthly` | TOA Longwave Flux Clear-Sky (Monthly, CERES, Terra) |
| `CERES_EBAF_TOA_Net_Flux_All_Sky_Monthly` | TOA Net Flux (Monthly, Energy Balanced and Filled, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_TOA_Net_Flux_Clear_Sky_Monthly` | TOA Net Flux (Monthly, Energy Balanced and Filled, Clear-Sky, CERES, Terra) |
| `CERES_Combined_TOA_Shortwave_Flux_All_Sky_Daily` | TOA Shortwave Flux (Daily, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Shortwave_Flux_Clear_Sky_Daily` | TOA Shortwave Flux (Daily, Clear-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Window_Region_Flux_All_Sky_Monthly` | TOA Shortwave Flux (Monthly, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Shortwave_Flux_All_Sky_Monthly` | TOA Shortwave Flux (Monthly, All-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Shortwave_Flux_Clear_Sky_Monthly` | TOA Shortwave Flux (Monthly, Clear-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_TOA_Shortwave_Flux_All_Sky_Monthly` | TOA Shortwave Flux (Monthly, Energy Balanced and Filled, All-Sky, CERES, Terra, Aqua, NOAA-20) |
| `CERES_EBAF_TOA_Shortwave_Flux_Clear_Sky_Monthly` | TOA Shortwave Flux (Monthly, Energy Balanced and Filled, Clear-Sky, CERES, Terra) |
| `CERES_Terra_TOA_Shortwave_Flux_All_Sky_Monthly` | TOA Shortwave Flux All-Sky (Monthly, CERES, Terra) |
| `CERES_Terra_TOA_Shortwave_Flux_Clear_Sky_Monthly` | TOA Shortwave Flux Clear-Sky (Monthly, CERES, Terra) |
| `CERES_Combined_TOA_Window_Region_Flux_All_Sky_Daily` | TOA Window-Region Flux (Daily, All-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Window_Region_Flux_Clear_Sky_Daily` | TOA Window-Region Flux (Daily, Clear-Sky, v4B, Standard, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Combined_TOA_Window_Region_Flux_Clear_Sky_Monthly` | TOA Window-Region Flux (Monthly, Clear-Sky, CERES, Geostationary Satellites, Terra, Aqua, NOAA-20) |
| `CERES_Terra_TOA_Window_Region_Flux_All_Sky_Monthly` | TOA Window-Region Flux All-Sky (Monthly, CERES, Terra) |
| `CERES_Terra_TOA_Window_Region_Flux_Clear_Sky_Monthly` | TOA Window-Region Flux Clear-Sky (Monthly, CERES, Terra) |
| `AIRS_L2_Temperature_500hPa_Day` | Temperature (L2, 500 hPa, Day, AIRS, Aqua) |
| `AIRS_L2_Temperature_500hPa_Night` | Temperature (L2, 500 hPa, Night, AIRS, Aqua) |
| `AIRS_L2_Temperature_700hPa_Day` | Temperature (L2, 700 hPa, Day, AIRS, Aqua) |
| `AIRS_L2_Temperature_700hPa_Night` | Temperature (L2, 700 hPa, Night, AIRS, Aqua) |
| `AIRS_L2_Temperature_850hPa_Day` | Temperature (L2, 850 hPa, Day, AIRS, Aqua) |
| `AIRS_L2_Temperature_850hPa_Night` | Temperature (L2, 850 hPa, Night, AIRS, Aqua) |
| `DISCOVER-AQ_TX_P3B_Ozone` | Texas Ozone and Flight Track (Per Flight, P-3B Data System (PDS), NCAR-4, DISCOVER-AQ) |
| `VIIRS_NOAA20_Thermal_Anomalies_375m_All` | Thermal Anomalies and Fires (375m, All, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Thermal_Anomalies_375m_All` | Thermal Anomalies and Fires (375m, All, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Thermal_Anomalies_375m_All` | Thermal Anomalies and Fires (375m, All, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_Thermal_Anomalies_375m_Day` | Thermal Anomalies and Fires (375m, Day, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Thermal_Anomalies_375m_Day` | Thermal Anomalies and Fires (375m, Day, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Thermal_Anomalies_375m_Day` | Thermal Anomalies and Fires (375m, Day, VIIRS, Suomi NPP) |
| `VIIRS_NOAA20_Thermal_Anomalies_375m_Night` | Thermal Anomalies and Fires (375m, Night, VIIRS, NOAA-20) |
| `VIIRS_NOAA21_Thermal_Anomalies_375m_Night` | Thermal Anomalies and Fires (375m, Night, VIIRS, NOAA-21) |
| `VIIRS_SNPP_Thermal_Anomalies_375m_Night` | Thermal Anomalies and Fires (375m, Night, VIIRS, Suomi NPP) |
| `MODIS_Aqua_Thermal_Anomalies_All` | Thermal Anomalies and Fires (All, MODIS, Aqua) |
| `MODIS_Combined_Thermal_Anomalies_All` | Thermal Anomalies and Fires (All, MODIS, Aqua+Terra) |
| `MODIS_Terra_Thermal_Anomalies_All` | Thermal Anomalies and Fires (All, MODIS, Terra) |
| `MODIS_Aqua_Thermal_Anomalies_Day` | Thermal Anomalies and Fires (Day, MODIS, Aqua) |
| `MODIS_Combined_Thermal_Anomalies_Day` | Thermal Anomalies and Fires (Day, MODIS, Aqua+Terra) |
| `MODIS_Terra_Thermal_Anomalies_Day` | Thermal Anomalies and Fires (Day, MODIS, Terra) |
| `MODIS_Aqua_Thermal_Anomalies_Night` | Thermal Anomalies and Fires (Night, MODIS, Aqua) |
| `MODIS_Combined_Thermal_Anomalies_Night` | Thermal Anomalies and Fires (Night, MODIS, Aqua+Terra) |
| `MODIS_Terra_Thermal_Anomalies_Night` | Thermal Anomalies and Fires (Night, MODIS, Terra) |
| `MERRA2_Total_Aerosol_Optical_Thickness_550nm_Extinction_Monthly` | Total Aerosol Optical Thickness Extinction 550nm (Monthly, MERRA2) |
| `MERRA2_Total_Aerosol_Optical_Thickness_550nm_Scattering_Monthly` | Total Aerosol Optical Thickness Scattering 550nm (Monthly, MERRA2) |
| `AIRS_L2_Total_Cloud_Fraction_Day` | Total Cloud Fraction (L2, Day, AIRS, Aqua) |
| `AIRS_L2_Total_Cloud_Fraction_Night` | Total Cloud Fraction (L2, Night, AIRS, Aqua) |
| `MERRA2_Total_Dust_Deposition_Dry_Wet_Monthly` | Total Dust Deposition, Dry+Wet All Bins (Monthly, MERRA2) |
| `AMSRUE_Total_Precipitable_Water_Day` | Total Precipitable Water (Day, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_L3_Total_Precipitable_Water_Daily` | Total Precipitable Water (L3, Daily, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_L3_Total_Precipitable_Water_Monthly` | Total Precipitable Water (L3, Monthly, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRU_L3_Total_Precipitable_Water_Weekly` | Total Precipitable Water (L3, Weekly, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `AMSRUE_Total_Precipitable_Water_Night` | Total Precipitable Water (Night, AMSR2 (GCOM-W1), AMSRE (Aqua)) |
| `MERRA2_Total_Precipitable_Water_Vapor_Monthly` | Total Precipitable Water Vapor (Monthly, MERRA2) |
| `MERRA2_Precipitation_Bias_Corrected_Monthly` | Total Precipitation Bias Corrected (Monthly, MERRA2) |
| `GLDAS_Surface_Total_Precipitation_Rate_Monthly` | Total Precipitation Rate (Monthly, Surface, Noah LSM, GLDAS) |
| `AMSRU2_Total_Precipitable_Water_Day` | Total Precpitable Water ( Day, AMSRU2, GCOM-W1) |
| `AMSRU2_Total_Precipitable_Water_Night` | Total Precpitable Water ( Night, AMSRU2, GCOM-W1) |
| `MERIS_ENVISAT_True_Color` | True Color ( MERIS, ENVISAT) |
| `SEAWIFS_ORBVIEW-2_GAC_True_Color` | True Color (SeaWiFS) |
| `DoS_International_Boundaries` | US Department of State Large Scale International Boundaries |
| `OMI_UV_Aerosol_Index` | UV Aerosol Index (Local Noon, OMI, Aura) |
| `OMI_UV_Index` | UV Index (Local Noon, OMI, Aura) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Aft_H` | Uncorrected Brightness Temperature (L1, Passive Enhanced, Aft, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Aft_V` | Uncorrected Brightness Temperature (L1, Passive Enhanced, Aft, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Fore_H` | Uncorrected Brightness Temperature (L1, Passive Enhanced, Fore, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Fore_V` | Uncorrected Brightness Temperature (L1, Passive Enhanced, Fore, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Aft_H` | Uncorrected Brightness Temperature (L1, Passive, Aft, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Aft_V` | Uncorrected Brightness Temperature (L1, Passive, Aft, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Fore_H` | Uncorrected Brightness Temperature (L1, Passive, Fore, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Fore_V` | Uncorrected Brightness Temperature (L1, Passive, Fore, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Aft_H_QA` | Uncorrected Brightness Temperature QA (L1, Passive Enhanced, Aft, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Aft_V_QA` | Uncorrected Brightness Temperature QA (L1, Passive Enhanced, Aft, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Fore_H_QA` | Uncorrected Brightness Temperature QA (L1, Passive Enhanced, Fore, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Fore_V_QA` | Uncorrected Brightness Temperature QA (L1, Passive Enhanced, Fore, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Aft_H_QA` | Uncorrected Brightness Temperature QA (L1, Passive, Aft, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Aft_V_QA` | Uncorrected Brightness Temperature QA (L1, Passive, Aft, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Fore_H_QA` | Uncorrected Brightness Temperature QA (L1, Passive, Fore, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Fore_V_QA` | Uncorrected Brightness Temperature QA (L1, Passive, Fore, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Aft_H_RFI` | Uncorrected Brightness Temperature RFI (L1, Passive Enhanced, Aft, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Aft_V_RFI` | Uncorrected Brightness Temperature RFI (L1, Passive Enhanced, Aft, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Fore_H_RFI` | Uncorrected Brightness Temperature RFI (L1, Passive Enhanced, Fore, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Enhanced_Brightness_Temp_Fore_V_RFI` | Uncorrected Brightness Temperature RFI (L1, Passive Enhanced, Fore, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Aft_H_RFI` | Uncorrected Brightness Temperature RFI (L1, Passive, Aft, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Aft_V_RFI` | Uncorrected Brightness Temperature RFI (L1, Passive, Aft, V Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Fore_H_RFI` | Uncorrected Brightness Temperature RFI (L1, Passive, Fore, H Polarization, Radiometer, SMAP) |
| `SMAP_L1_Passive_Brightness_Temp_Fore_V_RFI` | Uncorrected Brightness Temperature RFI (L1, Passive, Fore, V Polarization, Radiometer, SMAP) |
| `CERES_Terra_Surface_Longwave_Flux_Down_All_Sky_Monthly` | Untuned Longwave Surface Flux (Monthly, Down, All-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Longwave_Flux_Down_Clear_Sky_Monthly` | Untuned Longwave Surface Flux (Monthly, Down, Clear-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Longwave_Flux_Up_All_Sky_Monthly` | Untuned Longwave Surface Flux (Monthly, Up, All-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Longwave_Flux_Up_Clear_Sky_Monthly` | Untuned Longwave Surface Flux (Monthly, Up, Clear-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Shortwave_Flux_Down_All_Sky_Monthly` | Untuned Shortwave Surface Flux (Monthly, Down, All-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Shortwave_Flux_Down_Clear_Sky_Monthly` | Untuned Shortwave Surface Flux (Monthly, Down, Clear-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Shortwave_Flux_Up_All_Sky_Monthly` | Untuned Shortwave Surface Flux (Monthly, Up, All-Sky, CERES, Aqua+Terra) |
| `CERES_Terra_Surface_Shortwave_Flux_Up_Clear_Sky_Monthly` | Untuned Shortwave Surface Flux (Monthly, Up, Clear-Sky, CERES, Aqua+Terra) |
| `GRUMP_Urban_Extents_Grid_1995` | Urban Extents (GRUMP: Urban Extents Grid, 1995) |
| `LECZ_Urban_Rural_Extents_Below_10m` | Urban-Rural Extents Below 10m Elevation |
| `GEDI_ISS_L3_Laser_Footprint_Count_201904-202010` | Valid Laser Footprint Count (L3, 201904-202010, GEDI, ISS) |
| `GEDI_ISS_L3_Laser_Footprint_Count_201904-202104` | Valid Laser Footprint Count (L3, 201904-202104, GEDI, ISS) |
| `GEDI_ISS_L3_Laser_Footprint_Count_201904-202108` | Valid Laser Footprint Count (L3, 201904-202108, GEDI, ISS) |
| `GEDI_ISS_L3_Laser_Footprint_Count_201904-202201` | Valid Laser Footprint Count (L3, 201904-202201, GEDI, ISS) |
| `GEDI_ISS_L3_Laser_Footprint_Count_201904-202303` | Valid Laser Footprint Count (L3, 201904-202303, GEDI, ISS) |
| `OPERA_L3_DIST-ALERT-HLS_Color_Index` | Vegetation Disturbance Status (Color Index, OPERA_L3_DIST-ALERT-HLS) |
| `OPERA_L3_DIST-ANN-HLS_Color_Index` | Vegetation Disturbance Status (Color Index, OPERA_L3_DIST-ANN-HLS) |
| `MODIS_Aqua_L3_NDVI_16Day` | Vegetation Index (16-Day, MODIS, Aqua) |
| `MODIS_Terra_L3_NDVI_16Day` | Vegetation Index (16-Day, MODIS, Terra) |
| `VIIRS_NOAA20_L3_NDVI_16Day` | Vegetation Index (L3, 16-Day, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_NDVI_16Day` | Vegetation Index (L3, 16-Day, VIIRS, Suomi NPP) |
| `MODIS_Terra_L3_NDVI_Monthly` | Vegetation Index (L3, Monthly, MODIS, Terra) |
| `VIIRS_NOAA20_L3_NDVI_Monthly` | Vegetation Index (L3, Monthly, VIIRS, NOAA-20) |
| `VIIRS_SNPP_L3_NDVI_Monthly` | Vegetation Index (L3, Monthly, VIIRS, Suomi NPP) |
| `MODIS_Aqua_L3_NDVI_Monthly` | Vegetation Index (Monthly, MODIS, Aqua) |
| `MODIS_Terra_NDVI_8Day` | Vegetation Index (rolling 8-Day, MODIS, Terra) |
| `NDH_Volcano_Proportional_Economic_Loss_Risk_Deciles_2000` | Volcano Hazard: Economic Risk (Global Volcano Proportional Economic Loss Risk Deciles, 2000, Best) |
| `NDH_Volcano_Hazard_Frequency_Distribution_1979-2000` | Volcano Hazard: Frequency and Distribution (Global Volcano Hazard Frequency and Distribution, 1979-2000, Best) |
| `NDH_Volcano_Mortality_Risks_Distribution_2000` | Volcano Hazard: Mortality Risk (Global Volcano Mortality Risks and Distribution, 2000, Best) |
| `MODIS_Water_Mask` | Water Mask (MODIS/SRTM) |
| `MLS_H2O_46hPa_Day` | Water Vapor (46 hPa, Day, MLS, Aura) |
| `MLS_H2O_46hPa_Night` | Water Vapor (46 hPa, Night, MLS, Aura) |
| `SSMI_DMSP_F8_Water_Vapor_Over_Oceans_Ascending` | Water Vapor (Ascending, Local AM, DMSP-F8 / SSMI) |
| `SSMI_DMSP_F10_Water_Vapor_Over_Oceans_Ascending` | Water Vapor (Ascending, Local PM, DMSP-F10 / SSMI) |
| `SSMI_DMSP_F11_Water_Vapor_Over_Oceans_Ascending` | Water Vapor (Ascending, Local PM, DMSP-F11 / SSMI) |
| `SSMI_DMSP_F13_Water_Vapor_Over_Oceans_Ascending` | Water Vapor (Ascending, Local PM, DMSP-F13 / SSMI) |
| `SSMI_DMSP_F14_Water_Vapor_Over_Oceans_Ascending` | Water Vapor (Ascending, Local PM, DMSP-F14 / SSMI) |
| `SSMI_DMSP_F15_Water_Vapor_Over_Oceans_Ascending` | Water Vapor (Ascending, Local PM, DMSP-F15 / SSMI) |
| `SSMI_DMSP_F16_Water_Vapor_Over_Oceans_Ascending` | Water Vapor (Ascending, Local PM, DMSP-F16 / SSMIS) |
| `SSMI_DMSP_F17_Water_Vapor_Over_Oceans_Ascending` | Water Vapor (Ascending, Local PM, DMSP-F17 / SSMIS) |
| `SSMI_DMSP_F10_Water_Vapor_Over_Oceans_Descending` | Water Vapor (Descending, Local AM, DMSP-F10 / SSMI) |
| `SSMI_DMSP_F11_Water_Vapor_Over_Oceans_Descending` | Water Vapor (Descending, Local AM, DMSP-F11 / SSMI) |
| `SSMI_DMSP_F13_Water_Vapor_Over_Oceans_Descending` | Water Vapor (Descending, Local AM, DMSP-F13 / SSMI) |
| `SSMI_DMSP_F14_Water_Vapor_Over_Oceans_Descending` | Water Vapor (Descending, Local AM, DMSP-F14 / SSMI) |
| `SSMI_DMSP_F15_Water_Vapor_Over_Oceans_Descending` | Water Vapor (Descending, Local AM, DMSP-F15 / SSMI) |
| `SSMI_DMSP_F16_Water_Vapor_Over_Oceans_Descending` | Water Vapor (Descending, Local AM, DMSP-F16 / SSMIS) |
| `SSMI_DMSP_F17_Water_Vapor_Over_Oceans_Descending` | Water Vapor (Descending, Local AM, DMSP-F17 / SSMIS) |
| `SSMI_DMSP_F8_Water_Vapor_Over_Oceans_Descending` | Water Vapor (Descending, Local PM, DMSP-F8 / SSMI) |
| `OCO-2_Water_Vapor_Total_Column_Average` | Water Vapor (Total Column Average, OCO-2) |
| `OCO-3_Water_Vapor_Total_Column_Average` | Water Vapor (Total Column Average, OCO-3) |
| `MODIS_Aqua_Water_Vapor_5km_Day` | Water Vapor Infrared (Day, MODIS, Aqua) |
| `MODIS_Terra_Water_Vapor_5km_Day` | Water Vapor Infrared (Day, MODIS, Terra) |
| `MODIS_Aqua_Water_Vapor_5km_Night` | Water Vapor Infrared (Night, MODIS, Aqua) |
| `MODIS_Terra_Water_Vapor_5km_Night` | Water Vapor Infrared (Night, MODIS, Terra) |
| `MODIS_Combined_L3_White_Sky_Albedo_Daily` | White Sky Albedo (L3, Daily, MODIS, Aqua+Terra) |
| `AMSRU2_Wind_Speed_Day` | Wind Speed ( Day, AMSRU2, GCOM-W1) |
| `AMSRU2_Wind_Speed_Night` | Wind Speed ( Night, AMSRU2, GCOM-W1) |
| `Aquarius_Wind_Speed_L3_7Day_Snapshot` | Wind Speed (L3, 7-Day Snapshot, SAC-D, Aquarius) |
| `CYGNSS_L3_Wind_Speed_Daily` | Wind Speed (L3, CYGNSS / DDMI) |
| `CYGNSS_L3_Wind_Speed_SDR_Daily` | Wind Speed (L3, CYGNSS / DDMI) |
| `Aquarius_Wind_Speed_L3_Daily` | Wind Speed (L3, Daily, SAC-D, Aquarius) |
| `CCMP_REMSS_Meridional_Wind_Speed_Monthly` | Wind Speed (Meridional, Monthly, CCMP) |
| `CCMP_REMSS_Scalar_Wind_Speed_Monthly` | Wind Speed (Scalar, Monthly, CCMP) |
| `CCMP_REMSS_Zonal_Wind_Speed_Monthly` | Wind Speed (Zonal, Monthly, CCMP) |
| `RSS_Merged_Wind_Climatology_Monthly` | Wind Speed over Ice-Free Oceans (Monthly, Average, Merged Microwave Radiometers) |

## 2. AERONET stations (1676)

Script: `aeronet_sites.py`. Sun photometers measuring aerosol optical depth from the ground – ground truth for satellite and MERRA-2 AOD. Data: `https://aeronet.gsfc.nasa.gov/cgi-bin/print_web_data_v3?site=SITE&year=…&AOD15=1&AVG=20&if_no_html=1`.

| Site | Longitude | Latitude | Elevation (m) |
|---|---|---|---|
| `AAOT` | 12.5083 | 45.3139 | 10 |
| `AAQ10_MY_Banting` | 101.6229 | 2.8166 | 5 |
| `AAQ12_Kx_Xiaoliuqiu` | 120.3685 | 22.3364 | 47 |
| `AAQ13_Kx_Wanluan` | 120.5746 | 22.5792 | 22 |
| `AAQ1_SK_Osan` | 127.0257 | 37.0872 | 34 |
| `AAQ2_SK_Suwon` | 126.9928 | 37.2611 | 68 |
| `AAQ3_SK_CBNU` | 127.4566 | 36.6263 | 71 |
| `AAQ4_SK_Jincheon` | 127.4413 | 36.8548 | 70 |
| `AAQ5_SK_Ansung` | 127.2757 | 36.9885 | 64 |
| `AAQ6_PH_Meycauayan` | 120.9887 | 14.7644 | 22 |
| `AAQ7_PH_Bilibid` | 121.0337 | 14.3835 | 45 |
| `AAQ8_MY_Klang` | 101.4131 | 3.0149 | 5 |
| `AAQ9_MY_Cheras` | 101.7179 | 3.1062 | 45 |
| `AAU_ET` | 38.7478 | 9.0192 | 2370 |
| `AAU_Jackros_ET` | 38.8208 | 9.0117 | 2370 |
| `ALERIA_MF` | 9.4960 | 42.1290 | 50 |
| `AOE_Baotou` | 109.6288 | 40.8517 | 1314 |
| `ARIAKE_TOWER` | 130.2720 | 33.1036 | 15 |
| `ARIAKE_TOWER_2` | 130.2900 | 33.1140 | 5 |
| `ARM_Andenes` | 15.6842 | 69.1413 | 2 |
| `ARM_Ascension_Is` | -14.3498 | -7.9670 | 341 |
| `ARM_BNF` | -87.3380 | 34.3422 | 293 |
| `ARM_Barnstable_MA` | -70.2901 | 41.6696 | 15 |
| `ARM_CRG` | -76.5860 | 39.3170 | 45 |
| `ARM_Cordoba` | -64.7284 | -32.1264 | 1141 |
| `ARM_DST` | -112.1670 | 33.6067 | 354 |
| `ARM_Darwin` | 130.8910 | -12.4250 | 30 |
| `ARM_Gan_Island` | 73.1499 | -0.6906 | 1 |
| `ARM_Gothic` | -106.9880 | 38.9560 | 2894 |
| `ARM_Graciosa` | -28.0292 | 39.0911 | 15 |
| `ARM_Highlands_MA` | -70.0493 | 42.0305 | 48 |
| `ARM_HyytialaFinland` | 24.2878 | 61.8435 | 179 |
| `ARM_KCG` | 144.6896 | -40.6804 | 102 |
| `ARM_LaPorte` | -95.0590 | 29.6690 | 7 |
| `ARM_La_Jolla` | -117.2567 | 32.8669 | 8 |
| `ARM_Macquarie_Is` | 158.9346 | -54.4996 | 4 |
| `ARM_Manacapuru` | -60.5981 | -3.2130 | 50 |
| `ARM_McMurdo` | 166.7297 | -77.8489 | 73 |
| `ARM_Nainital` | 79.4583 | 29.3588 | 1943 |
| `ARM_Oliktok_AK` | -149.8800 | 70.4995 | 2 |
| `ARM_SGP` | -97.4856 | 36.6052 | 319 |
| `ARM_WAIS` | -112.0833 | -79.4706 | 1799 |
| `AS-Tainan` | 120.2918 | 22.9247 | 20 |
| `ASI_Malindi` | 40.1945 | -2.9960 | 12 |
| `ASPET` | 0.7950 | 43.0250 | 500 |
| `ATHENS-NOA` | 23.7180 | 37.9721 | 130 |
| `ATHENS_NTUA` | 23.7831 | 37.9770 | 215 |
| `ATTO-Campina` | -59.0219 | -2.1816 | 30 |
| `AU_NSW_Lidcombe` | 151.0467 | -33.9314 | 40 |
| `AU_NSW_Merriwa` | 150.4583 | -32.1267 | 412 |
| `Abisko` | 18.8170 | 68.3500 | 390 |
| `Abracos_Hill` | -62.3583 | -10.7600 | 259 |
| `Abu_Al_Bukhoosh` | 53.1458 | 25.4950 | 24 |
| `Abu_Dhabi` | 54.3289 | 24.4761 | 7 |
| `Adelaide_Site_7` | 138.6565 | -34.7251 | 30 |
| `Agen_Palissy` | 0.6239 | 44.2009 | 47 |
| `AgiaGalini_AUTH` | 24.6867 | 35.0996 | 40 |
| `AgiaMarina_Xyliatou` | 33.0577 | 35.0380 | 521 |
| `Agoufou` | -1.4791 | 15.3454 | 305 |
| `Agri_School` | -56.1803 | -10.0808 | 302 |
| `Aguamarga` | -2.0332 | 36.9400 | 205 |
| `Aguas_Emendadas` | -47.6563 | -15.5817 | 988 |
| `Aguascalientes` | -102.3200 | 21.7000 | 1861 |
| `Ahi_De_Cara` | -3.4300 | 37.1200 | 2145 |
| `Ahmedabad` | 72.5167 | 23.0167 | 55 |
| `Aire_Adour` | 0.2500 | 43.7000 | 80 |
| `Aire_sur_Adour_MF` | -0.2667 | 43.7000 | 79 |
| `Al_Ain` | 55.7052 | 24.2422 | 283 |
| `Al_Dhafra` | 54.5497 | 24.2543 | 40 |
| `Al_Khaznah` | 55.1006 | 24.1586 | 192 |
| `Al_Qlaa` | 53.0333 | 24.1333 | 5 |
| `Albany_Oregon` | -123.0667 | 44.5833 | 67 |
| `Albergue_UGR` | -3.3870 | 37.0956 | 2501 |
| `Alboran` | -3.3530 | 35.9396 | 15 |
| `Albuquerque` | -106.5358 | 35.0517 | 1645 |
| `Alert_ARCSIX` | -62.5074 | 82.4501 | 210 |
| `Alianca` | -47.5333 | -14.7333 | 1011 |
| `Alishan` | 120.8134 | 23.5084 | 2416 |
| `Alkali_Lake` | -117.3820 | 37.8588 | 1468 |
| `Alta_Floresta` | -56.1045 | -9.8713 | 277 |
| `Alta_Floresta_IF` | -56.0644 | -9.9084 | 288 |
| `Amazon_ATTO_Tower` | -58.9999 | -2.1441 | 210 |
| `American_Samoa` | -170.5644 | -14.2472 | 76 |
| `Ames` | -93.7748 | 42.0214 | 338 |
| `Amiaz` | 35.3420 | 31.0671 | -244 |
| `Amity_Univ_Gurgaon` | 76.9160 | 28.3173 | 285 |
| `Amity_Univ_Raipur` | 81.8913 | 21.3956 | 298 |
| `Amsterdam_Island` | 77.5719 | -37.7995 | 49 |
| `Amsterdam_Ruisdael` | 4.8670 | 52.3343 | 57 |
| `Andenes` | 16.0086 | 69.2783 | 379 |
| `Andenes_Harbour` | 16.1306 | 69.3167 | 10 |
| `Andros_Island` | -77.8000 | 24.7000 | 7 |
| `Angiola` | -119.5380 | 35.9470 | 43 |
| `Anmyon` | 126.3302 | 36.5385 | 47 |
| `Antananarivo_ESPA` | 47.4231 | -18.9712 | 1290 |
| `AntarcticaDomeC` | 123.3313 | -75.1000 | 3269 |
| `Antikythera_NOA` | 23.3098 | 35.8610 | 193 |
| `Aosta` | 7.3570 | 45.7422 | 560 |
| `Appalachian_State` | -81.6938 | 36.2146 | 1080 |
| `Appledore_Island` | -70.6154 | 42.9871 | 35 |
| `Apra_Harbor` | 144.6631 | 13.4204 | 10 |
| `Apulian_Tavoliere` | 15.5016 | 41.4608 | 90 |
| `Aras_de_los_Olmos` | -1.1016 | 39.9450 | 1280 |
| `Arcachon` | -1.1632 | 44.6635 | 11 |
| `Arcata_CA` | -124.0800 | 40.8765 | 50 |
| `Arica` | -70.3133 | -18.4717 | 25 |
| `Ariquiums` | -63.0333 | -9.9167 | 142 |
| `Arizona` | -110.7880 | 32.4420 | 2791 |
| `Armilla` | -3.6315 | 37.1343 | 687 |
| `Ascension_Island` | -14.4147 | -7.9764 | 30 |
| `Asia1` | 87.6500 | 43.7833 | 936 |
| `Asmara` | 38.9224 | 15.3429 | 2313 |
| `Aspendale_Mel_AU` | 145.1015 | -38.0246 | 18 |
| `Asuncion_Airport` | -57.5147 | -25.2358 | 83 |
| `Athens_NOA_Penteli` | 23.8646 | 38.0490 | 430 |
| `Aubiere_LAMP` | 3.1111 | 45.7610 | 423 |
| `Auchencorth_Moss` | -3.2429 | 55.7922 | 260 |
| `Autilla` | -4.6031 | 41.9972 | 873 |
| `Avignon` | 4.8781 | 43.9327 | 32 |
| `Azores` | -28.6300 | 38.5300 | 50 |
| `BEIJING_2002` | 116.2833 | 39.9333 | 0 |
| `BMKG_GAW_PALU` | 120.1829 | -1.6503 | 1370 |
| `BMKG_Jakarta` | 106.8412 | -6.1552 | 35 |
| `BONDVILLE` | -88.3719 | 40.0533 | 212 |
| `BORDEAUX` | -0.5792 | 44.7880 | 40 |
| `BSRN_BAO_Boulder` | -105.0060 | 40.0452 | 1604 |
| `Bac_Giang` | 106.2255 | 21.2914 | 15 |
| `Bac_Lieu` | 105.7300 | 9.2800 | 10 |
| `Bach_Long_Vy` | 107.7333 | 20.1333 | 5 |
| `BackGarden_GZ` | 113.0210 | 23.2960 | 16 |
| `Badajoz` | -7.0108 | 38.8828 | 186 |
| `Baengnyeong` | 124.6303 | 37.9661 | 136 |
| `Baghdad` | 44.4036 | 33.3672 | 41 |
| `Bahia_Blanca` | -61.7217 | -39.1483 | 15 |
| `Bahrain` | 50.6093 | 26.2081 | 25 |
| `Bakersfield` | -119.0000 | 35.3315 | 108 |
| `Balbina` | -59.4868 | -1.9170 | 80 |
| `Baltanas` | -4.2476 | 41.9373 | 792 |
| `Bambey-ISRA` | -16.4767 | 14.7086 | 30 |
| `Bamboo` | 121.5353 | 25.1867 | 1050 |
| `Banana_River` | -80.6333 | 28.3670 | 15 |
| `Bandung` | 107.6100 | -6.8884 | 826 |
| `Baneasa` | 26.0778 | 44.5113 | 127 |
| `Bangkok` | 100.6069 | 13.6663 | 57 |
| `Banizoumbou` | 2.6652 | 13.5469 | 274 |
| `Banqiao` | 121.4425 | 24.9978 | 16 |
| `Barajas` | -3.5806 | 40.4653 | 630 |
| `Barbados` | -59.6241 | 13.1486 | 112 |
| `Barbados_SALTRACE` | -59.6248 | 13.1485 | 110 |
| `Barcelona` | 2.1121 | 41.3892 | 125 |
| `Bareilly` | 79.4370 | 28.3900 | 169 |
| `Bari_University` | 16.8840 | 41.1083 | 12 |
| `Bari_Waterfront` | 16.8934 | 41.1168 | 50 |
| `Barnaul` | 83.7722 | 53.3417 | 202 |
| `Barrow` | -156.6650 | 71.3122 | 8 |
| `Baskin` | -91.7387 | 32.2822 | 23 |
| `Bayfordbury` | -0.0962 | 51.7763 | 75 |
| `Beijing` | 116.3814 | 39.9769 | 92 |
| `Beijing-CAMS` | 116.3167 | 39.9333 | 106 |
| `Beijing_PKU` | 116.3102 | 39.9920 | 53 |
| `Beijing_RADI` | 116.3786 | 40.0048 | 59 |
| `Belsk` | 20.7917 | 51.8367 | 190 |
| `Belterra` | -54.9517 | -2.6485 | 132 |
| `Ben_McDhui` | 27.6175 | -30.7108 | 2352 |
| `Ben_Salem` | 9.9140 | 35.5506 | 130 |
| `Bend` | -121.4795 | 44.2150 | 982 |
| `Benguerir_IASB` | -7.9282 | 32.2218 | 534 |
| `Berlin_FRIE` | 13.3980 | 52.5075 | 128 |
| `Berlin_FUB` | 13.3103 | 52.4575 | 80 |
| `Bermuda` | -64.6961 | 32.3700 | 10 |
| `Bethlehem` | 28.3333 | -28.2483 | 1709 |
| `Bhola` | 90.7564 | 22.2267 | 7 |
| `Biarritz` | -1.5500 | 43.4833 | 42 |
| `Bidi_Bahn` | -2.4500 | 14.0600 | 291 |
| `Bidur` | 85.1401 | 27.8955 | 576 |
| `Big_Meadows` | -78.4361 | 38.5219 | 1082 |
| `Biggs` | -121.7333 | 39.4500 | 29 |
| `Billerica` | -71.2686 | 42.5283 | 82 |
| `Birdsville` | 139.3460 | -25.8989 | 46 |
| `Birkenes` | 8.2523 | 58.3884 | 230 |
| `Black_Forest_AMF` | 8.3969 | 48.5401 | 511 |
| `Black_Spruce_Sta` | -148.3231 | 64.6967 | 125 |
| `Blida` | 2.8806 | 36.5083 | 230 |
| `Blyth_NOAH` | -1.4209 | 55.1464 | 19 |
| `Bodele` | 18.5500 | 16.8830 | 179 |
| `Bolzano` | 11.3300 | 46.4569 | 262 |
| `Bonanza` | 19.5903 | -21.8256 | 1382 |
| `Bonanza_Creek` | -148.3163 | 64.7428 | 353 |
| `Bondoukoui` | -3.7500 | 11.8500 | 349 |
| `Bordj_Badji_Mokhtar` | 0.9200 | 21.3800 | 420 |
| `Bordman` | -119.6667 | 45.8167 | 126 |
| `Bose_Institute` | 88.2614 | 27.0315 | 2180 |
| `Boulder` | -105.2608 | 39.9915 | 1659 |
| `Boyd_County_MS` | -82.7000 | 38.4275 | 207 |
| `Bozeman` | -111.0450 | 45.6622 | 1507 |
| `Braccagni` | 11.0795 | 42.8277 | 7 |
| `Bragansa` | -46.6410 | -0.8340 | 55 |
| `Brasilia` | -47.9000 | -15.9170 | 1100 |
| `Brasilia_SONDA` | -47.7135 | -15.6013 | 992 |
| `Bratts_Lake` | -104.7130 | 50.2042 | 587 |
| `Brest_MF` | -4.4119 | 48.4446 | 101 |
| `Brisbane-Uni_of_QLD` | 153.0136 | -27.4971 | 42 |
| `Brno_Airport` | 16.6833 | 49.1565 | 238 |
| `Brookhaven` | -72.8847 | 40.8660 | 37 |
| `Brussels` | 4.3500 | 50.7833 | 120 |
| `Bruz_BZH` | -1.7311 | 47.9896 | 70 |
| `Bucarest` | 26.5250 | 44.4500 | 44 |
| `Bucharest_Inoe` | 26.0281 | 44.3483 | 89 |
| `Buena_Vista` | -119.2600 | 35.2200 | 90 |
| `Buesum` | 8.8788 | 54.1322 | 7 |
| `Bujumbura` | 29.3838 | -3.3800 | 863 |
| `Bukit_Kototabang` | 100.3180 | -0.2019 | 864 |
| `Bure_OPE` | 5.5050 | 48.5625 | 393 |
| `Burjassot` | -0.4202 | 39.5070 | 104 |
| `Burtonsville` | -76.9499 | 39.0937 | 140 |
| `Bushland` | -102.0938 | 35.1868 | 1168 |
| `CAMPO_VERDE` | -55.1750 | -15.5617 | 745 |
| `CANDLE_LAKE` | -105.2670 | 53.7330 | 503 |
| `CARTEL` | -71.9313 | 45.3798 | 251 |
| `CASLEO` | -69.2957 | -31.7988 | 2485 |
| `CASP_Watkins_CO_USA` | -104.5319 | 39.7860 | 1680 |
| `CATUC_Bamenda` | 10.1563 | 5.9491 | 1293 |
| `CBBT` | -76.0766 | 37.0367 | 20 |
| `CCNY` | -73.9490 | 40.8213 | 100 |
| `CEILAP-BA` | -58.5064 | -34.5554 | 26 |
| `CEILAP-Bariloche` | -71.1633 | -41.1469 | 840 |
| `CEILAP-Comodoro` | -67.4629 | -45.7922 | 49 |
| `CEILAP-Neuquen` | -68.1367 | -38.9522 | 271 |
| `CEILAP-RG` | -69.3192 | -51.6005 | 19 |
| `CEILAP-UTN` | -58.4686 | -34.6597 | 27 |
| `CENER` | -1.6022 | 42.8164 | 471 |
| `CIBA` | -4.9324 | 41.8140 | 839 |
| `CLUJ_UBB` | 23.5514 | 46.7683 | 405 |
| `COVE` | -75.7100 | 36.9000 | 37 |
| `COVE_SEAPRISM` | -75.7100 | 36.9000 | 24 |
| `CRETE` | 25.6678 | 35.3377 | 140 |
| `CRPSM_Malindi` | 40.1945 | -2.9960 | 12 |
| `CRYSTAL_FACE` | -80.4222 | 25.6502 | 5 |
| `CUIABA-MIRANDA` | -56.0709 | -15.7309 | 210 |
| `CUT-TEPAK` | 33.0427 | 34.6748 | 22 |
| `Cabauw` | 4.9270 | 51.9710 | -1 |
| `Cabauw_profiling_NL` | 4.9290 | 51.9680 | 1 |
| `Cabo_Raso` | -9.4859 | 38.7094 | 20 |
| `Cabo_da_Roca` | -9.4977 | 38.7817 | 136 |
| `Caceres` | -6.3435 | 39.4786 | 397 |
| `Cachoeira_Paulista` | -45.0060 | -22.6890 | 574 |
| `Cagliari` | 9.0523 | 39.2810 | 10 |
| `Caillouel_COBIACC` | 3.1268 | 49.6199 | 53 |
| `Cairo_EMA` | 31.2901 | 30.0808 | 70 |
| `Cairo_EMA_2` | 31.2901 | 30.0808 | 70 |
| `Cairo_University` | 31.2073 | 30.0262 | 50 |
| `CalTech` | -118.1262 | 34.1367 | 260 |
| `Caldwell_Parish_HS` | -92.0963 | 32.0603 | 50 |
| `Calern_OCA` | 6.9232 | 43.7522 | 1270 |
| `Calhau` | -24.8672 | 16.8639 | 40 |
| `Calipso_Ashburn` | -77.4762 | 39.0659 | 114 |
| `Calipso_Bowers_Rd` | -75.9554 | 39.1933 | 14 |
| `Calipso_Braddock_Rd` | -77.4083 | 38.8270 | 110 |
| `Calipso_Brookview` | -75.7943 | 38.5760 | 8 |
| `Calipso_Carthage` | -94.0663 | 32.0643 | 80 |
| `Calipso_Church_H_Rd` | -75.9992 | 39.1327 | 15 |
| `Calipso_Church_Hill` | -75.9817 | 39.1475 | 14 |
| `Calipso_Cooper_Rd` | -75.7316 | 38.3255 | 3 |
| `Calipso_Crouse_Mill` | -75.9516 | 38.9585 | 15 |
| `Calipso_Dean_Rd` | -75.9575 | 39.0027 | 11 |
| `Calipso_Fincastle` | -77.4754 | 39.0502 | 81 |
| `Calipso_Flat_Iron` | -75.9987 | 39.1108 | 19 |
| `Calipso_Harrison_Rd` | -75.7710 | 38.6320 | 21 |
| `Calipso_Hillsboro` | -75.9392 | 38.9158 | 5 |
| `Calipso_Hillsboro_E` | -75.9325 | 38.9169 | 12 |
| `Calipso_Hurlock` | -75.8462 | 38.6192 | 8 |
| `Calipso_Kennedyvill` | -75.9920 | 39.3055 | 17 |
| `Calipso_Kinchaloe` | -77.3901 | 38.7554 | 46 |
| `Calipso_Loudon_Rd` | -77.7885 | 39.9389 | 201 |
| `Calipso_Mardela_Spr` | -75.7480 | 38.4691 | 8 |
| `Calipso_Morgnec_Rd` | -76.0307 | 39.2357 | 16 |
| `Calipso_NUFerry_Rd` | -75.6908 | 38.3456 | 3 |
| `Calipso_Ninetown_Rd` | -75.9100 | 38.9650 | 12 |
| `Calipso_Ormand_MS` | -77.4546 | 38.8556 | 76 |
| `Calipso_Peckman_Frm` | -77.7500 | 39.9386 | 189 |
| `Calipso_Perryville` | -76.0727 | 39.5607 | 16 |
| `Calipso_Pine_Cove` | -75.9693 | 39.2387 | 7 |
| `Calipso_Poplar_Tree` | -77.4142 | 38.8634 | 93 |
| `Calipso_Price` | -75.9590 | 39.0974 | 5 |
| `Calipso_Princess_An` | -75.6849 | 38.2132 | 4 |
| `Calipso_Prt_Deposit` | -76.1164 | 39.6040 | 4 |
| `Calipso_Ridgely` | -75.8815 | 38.9486 | 15 |
| `Calipso_Sabine_Frst` | -93.8674 | 31.6073 | 68 |
| `Calipso_Sanders_ES` | -77.5100 | 39.0385 | 99 |
| `Calipso_Sterling_PO` | -77.4576 | 39.0012 | 70 |
| `Calipso_Strasburg` | -76.2193 | 39.9345 | 131 |
| `Calipso_Tuckahoe` | -75.9329 | 38.9792 | 6 |
| `Calipso_Vienna` | -75.8165 | 38.4935 | 10 |
| `Calipso_W_Mardela` | -75.7746 | 38.4608 | 6 |
| `Calipso_W_Strasburg` | -76.2311 | 39.9466 | 113 |
| `Calipso_Washtn_High` | -75.6867 | 38.1801 | 1 |
| `Calipso_West_Denton` | -75.8943 | 38.9150 | 15 |
| `Calipso_Westfield_H` | -77.4648 | 38.8875 | 88 |
| `Calipso_White_Marsh` | -75.9886 | 39.0759 | 13 |
| `Calipso_WillistonLk` | -75.8463 | 38.8289 | 5 |
| `Calipso_WofDenton` | -75.8624 | 38.8989 | 14 |
| `Calipso_Zion` | -76.1990 | 39.9324 | 120 |
| `Camaguey` | -77.8499 | 21.4223 | 122 |
| `Camborne_MO` | -5.3266 | 50.2178 | 87 |
| `Cambridge_Bay` | -105.0394 | 69.1213 | 5 |
| `Campo_Grande` | -54.6167 | -20.4500 | 551 |
| `Campo_Grande_SONDA` | -54.5387 | -20.4386 | 677 |
| `Campus_Fryslan` | 5.8084 | 53.2048 | 0 |
| `Campus_USACH` | -70.6816 | -33.4499 | 550 |
| `Canberra` | 149.1111 | -35.2713 | 600 |
| `Canchones` | -69.5326 | -20.4441 | 985 |
| `Cap_d_En_Font` | 4.2082 | 39.8257 | 10 |
| `Cape_Fuguei_Station` | 121.5379 | 25.2975 | 40 |
| `Cape_Romain` | -79.6572 | 32.9410 | 4 |
| `Cape_San_Juan` | -65.6199 | 18.3845 | 15 |
| `Capel_Dewi` | -4.0046 | 52.4248 | 48 |
| `Capo_Granitola` | 12.6596 | 37.5710 | 10 |
| `Capo_Verde` | -22.9355 | 16.7325 | 60 |
| `Cardington_MO` | -0.4216 | 52.1047 | 29 |
| `Carloforte` | 8.3099 | 39.1399 | 15 |
| `Carlsbad` | -104.2332 | 32.3688 | 967 |
| `Carmel_Valley` | -121.6464 | 36.4021 | 340 |
| `Carpentras` | 5.0583 | 44.0833 | 107 |
| `Cart_Site` | -97.4864 | 36.6067 | 318 |
| `Cart_Site2` | -97.4864 | 36.6067 | 318 |
| `Casa_Grande_AZ` | -111.7860 | 32.8217 | 430 |
| `Casablanca_Platform` | 1.3580 | 40.7170 | 35 |
| `Cascade_Airport` | -116.0168 | 44.4953 | 1447 |
| `Cat_Spring` | -96.3256 | 29.8290 | 90 |
| `Catalina` | -110.8795 | 32.4565 | 935 |
| `Cerro_Poyos` | -3.4873 | 37.1089 | 1809 |
| `Cerro_Tres_Puntas` | -70.2330 | -33.3180 | 3685 |
| `Chachoengsao` | 101.4500 | 13.5000 | 60 |
| `Chajnantor` | -67.7861 | -22.9593 | 5149 |
| `Changchun` | 125.3957 | 44.0001 | 207 |
| `Changchun_ICFS` | 125.2862 | 43.8185 | 260 |
| `Changchun_JLU` | 125.3340 | 43.8548 | 217 |
| `Chao_Jou` | 120.5292 | 22.5131 | 12 |
| `Chapada` | -55.8301 | -15.3606 | 387 |
| `Chapais` | -74.9754 | 49.8224 | 373 |
| `Chebogue_Point` | -66.1230 | 43.7470 | 18 |
| `Chen-Kung_Univ` | 120.2047 | 22.9934 | 50 |
| `Chequamegon` | -90.2500 | 45.9333 | 485 |
| `Cheritan` | -75.9718 | 37.2895 | 5 |
| `Chesapeake_Bay` | -76.3489 | 39.1235 | 30 |
| `Chi_Kraeng_Station` | 104.3654 | 13.2250 | 431 |
| `Chiang_Dao` | 98.9614 | 19.3600 | 450 |
| `Chiang_Mai` | 98.9869 | 18.8133 | 324 |
| `Chiang_Mai_Met_Sta` | 98.9725 | 18.7711 | 312 |
| `Chiayi` | 120.4960 | 23.4960 | 62 |
| `Chiba_University` | 140.1038 | 35.6247 | 60 |
| `Chilbolton` | -1.4370 | 51.1445 | 88 |
| `China_Lake` | -117.7445 | 35.6741 | 704 |
| `Chinhae` | 128.6524 | 35.1558 | 69 |
| `Chitrakoot` | 80.8552 | 25.1479 | 167 |
| `Chiwaukee_Prairie` | -87.8093 | 42.5047 | 179 |
| `Chulalongkorn` | 100.5303 | 13.7361 | 115 |
| `Churchill` | -93.8182 | 58.7360 | 10 |
| `City_GZ` | 113.1580 | 23.0810 | 58 |
| `Ciutadella_Menorca` | 3.8369 | 39.9853 | 24 |
| `Clermont_Ferrand` | 2.9643 | 45.7724 | 1461 |
| `Cliff_Creek_1` | -114.8433 | 45.1087 | 1351 |
| `Cliff_Creek_2` | -114.8432 | 45.1151 | 1552 |
| `Cliff_Creek_3` | -114.8368 | 45.1154 | 1727 |
| `Cliff_Creek_4` | -114.8394 | 45.1234 | 2024 |
| `Cliff_Creek_5` | -114.8468 | 45.1299 | 2068 |
| `Cliff_Creek_6` | -114.8453 | 45.1442 | 2232 |
| `Coconut_Island` | -157.7897 | 21.4329 | 2 |
| `Coleambally` | 146.0644 | -34.8101 | 127 |
| `Columbia_SC` | -81.0363 | 34.0228 | 104 |
| `Concepcion` | -62.0280 | -16.1382 | 500 |
| `Corcoran` | -119.5661 | 36.1034 | 110 |
| `Cordoba-CETT` | -64.4637 | -31.5241 | 730 |
| `Cork_UCC` | -8.4938 | 51.8924 | 40 |
| `Corpus_Christi_TX` | -97.3287 | 27.7152 | 5 |
| `Coruna` | -8.4208 | 43.3630 | 67 |
| `Creteil` | 2.4428 | 48.7885 | 57 |
| `Croisic_UTLN` | -2.5134 | 47.2936 | 6 |
| `Crozet_Island` | 51.8504 | -46.4348 | 221 |
| `Crucero` | -69.5662 | -22.2745 | 1176 |
| `Cuatro_Vientos` | -3.7797 | 40.3701 | 685 |
| `Cuiaba` | -56.0702 | -15.5552 | 234 |
| `DEWA_ResearchCentre` | 55.3691 | 24.7668 | 87 |
| `DMN_Maine_Soroa` | 12.0231 | 13.2167 | 350 |
| `DRAGON_ABERD` | -76.1652 | 39.5151 | 37 |
| `DRAGON_ANNEA` | -76.6247 | 39.1647 | 30 |
| `DRAGON_ARNCC` | -76.7208 | 39.1589 | 50 |
| `DRAGON_ARNLS` | -76.5129 | 39.0585 | 12 |
| `DRAGON_Aldine` | -95.3261 | 29.9010 | 20 |
| `DRAGON_Aldino` | -76.2039 | 39.5634 | 127 |
| `DRAGON_Anmyeon` | 126.3300 | 36.5386 | 59 |
| `DRAGON_Arvin` | -118.7878 | 35.2380 | 158 |
| `DRAGON_Aurora_East` | -104.5691 | 39.6385 | 1802 |
| `DRAGON_BATMR` | -76.4755 | 39.3989 | 65 |
| `DRAGON_BLDND` | -76.5195 | 39.2583 | 11 |
| `DRAGON_BLLRT` | -76.5782 | 39.3894 | 127 |
| `DRAGON_BLTCC` | -76.6884 | 39.3622 | 120 |
| `DRAGON_BLTIM` | -76.6511 | 39.2631 | 17 |
| `DRAGON_BLTNR` | -76.6186 | 39.2156 | 50 |
| `DRAGON_BOWEM` | -76.7506 | 38.9747 | 40 |
| `DRAGON_BTMDL` | -76.4416 | 39.2388 | 5 |
| `DRAGON_Bainbridge` | -76.0741 | 39.6060 | 129 |
| `DRAGON_Bakersfield` | -119.0000 | 35.3315 | 50 |
| `DRAGON_BelAir` | -76.2631 | 39.5000 | 52 |
| `DRAGON_Beltsville` | -76.8775 | 39.0541 | 53 |
| `DRAGON_Bokjeong` | 127.1312 | 37.4570 | 61 |
| `DRAGON_Boulder` | -105.2613 | 39.9919 | 1660 |
| `DRAGON_CHASE` | -77.0800 | 38.9786 | 120 |
| `DRAGON_CLLGP` | -76.9086 | 38.9911 | 65 |
| `DRAGON_CLRST` | -76.9445 | 39.2054 | 140 |
| `DRAGON_CPSDN` | -76.4629 | 39.1107 | 24 |
| `DRAGON_CTNVL` | -76.7719 | 39.2758 | 133 |
| `DRAGON_Channel_View` | -95.1256 | 29.8025 | 10 |
| `DRAGON_Chatfield_Pk` | -105.0704 | 39.5345 | 1676 |
| `DRAGON_Clinton` | -95.2575 | 29.7336 | 10 |
| `DRAGON_Clovis` | -119.7164 | 36.8193 | 90 |
| `DRAGON_Conroe` | -95.4250 | 30.3503 | 72 |
| `DRAGON_Corcoran` | -119.5658 | 36.1022 | 55 |
| `DRAGON_Deer_Park` | -95.1285 | 29.6700 | 10 |
| `DRAGON_DenverLaCasa` | -105.0052 | 39.7795 | 1601 |
| `DRAGON_Drummond` | -119.7414 | 36.7056 | 90 |
| `DRAGON_EDCMS` | -76.5600 | 38.9222 | 13 |
| `DRAGON_ELLCT` | -76.8616 | 39.2661 | 128 |
| `DRAGON_EaglePoint` | -76.2700 | 39.3978 | 4 |
| `DRAGON_Edgewood` | -76.2964 | 39.4098 | 8 |
| `DRAGON_Essex` | -76.4745 | 39.3109 | 12 |
| `DRAGON_FLLST` | -76.4133 | 39.5224 | 151 |
| `DRAGON_FairHill` | -75.8601 | 39.7014 | 117 |
| `DRAGON_Fort_Collins` | -105.1414 | 40.5928 | 1572 |
| `DRAGON_Fukue` | 128.6820 | 32.7520 | 80 |
| `DRAGON_Fukue_2` | 128.8170 | 32.6720 | 50 |
| `DRAGON_Fukue_3` | 128.7450 | 32.6000 | 12 |
| `DRAGON_Fukuoka` | 130.4750 | 33.5240 | 30 |
| `DRAGON_Galveston` | -94.8613 | 29.2545 | 1 |
| `DRAGON_Galveston_DP` | -94.8613 | 29.2545 | 1 |
| `DRAGON_GangneungWNU` | 128.8670 | 37.7710 | 60 |
| `DRAGON_Garland` | -119.7730 | 36.7854 | 100 |
| `DRAGON_Guwol` | 126.7240 | 37.4497 | 38 |
| `DRAGON_Gwangju_GIST` | 126.8431 | 35.2283 | 52 |
| `DRAGON_Hakuba` | 137.8641 | 36.7006 | 703 |
| `DRAGON_Hanford` | -119.6432 | 36.3157 | 50 |
| `DRAGON_Hankuk_UFS` | 127.2658 | 37.3388 | 167 |
| `DRAGON_Henties_1` | 14.2951 | -22.0522 | 60 |
| `DRAGON_Henties_2` | 14.3398 | -22.1158 | 50 |
| `DRAGON_Henties_3` | 14.3779 | -22.1839 | 30 |
| `DRAGON_Henties_4` | 14.3455 | -22.0203 | 100 |
| `DRAGON_Henties_5` | 14.3996 | -22.0917 | 90 |
| `DRAGON_Henties_6` | 14.4307 | -22.1667 | 80 |
| `DRAGON_Huron` | -120.1055 | 36.2062 | 113 |
| `DRAGON_Iida` | 137.8422 | 35.5167 | 490 |
| `DRAGON_Ina` | 137.9613 | 35.8475 | 683 |
| `DRAGON_Jalan_ChainF` | 100.3813 | 5.4005 | 8 |
| `DRAGON_KampungBharu` | 100.4632 | 5.3416 | 10 |
| `DRAGON_KentIsland` | -76.3079 | 38.9793 | 4 |
| `DRAGON_Kobe` | 135.2910 | 34.7200 | 20 |
| `DRAGON_Kofu` | 138.5715 | 35.6789 | 314 |
| `DRAGON_Kohriyama` | 140.3829 | 37.3610 | 230 |
| `DRAGON_Kongju_NU` | 127.1400 | 36.4706 | 73 |
| `DRAGON_Konkuk_Univ` | 127.0798 | 37.5421 | 40 |
| `DRAGON_Korea_Univ` | 127.0251 | 37.5851 | 65 |
| `DRAGON_Kunsan_NU` | 126.6830 | 35.9411 | 32 |
| `DRAGON_Kyoto` | 135.7810 | 35.0260 | 60 |
| `DRAGON_Kyungil_Univ` | 128.7884 | 36.0386 | 122 |
| `DRAGON_LAREL` | -76.8550 | 39.0808 | 65 |
| `DRAGON_LAUMD` | -76.8592 | 39.1428 | 112 |
| `DRAGON_MEWR_Central` | 103.8365 | 1.3109 | 50 |
| `DRAGON_MNKTN` | -76.6523 | 39.5729 | 182 |
| `DRAGON_Madera_City` | -120.0344 | 36.9532 | 78 |
| `DRAGON_ManvelCroix` | -95.3925 | 29.5204 | 19 |
| `DRAGON_Matsue` | 133.0100 | 35.4800 | 10 |
| `DRAGON_Matsumoto` | 137.9778 | 36.2514 | 626 |
| `DRAGON_Minowa` | 137.9807 | 35.9150 | 713 |
| `DRAGON_Mokpo_NU` | 126.4374 | 34.9134 | 26 |
| `DRAGON_Mt_Happo` | 137.7981 | 36.6969 | 1846 |
| `DRAGON_Mt_Haruna` | 138.8778 | 36.4756 | 1359 |
| `DRAGON_Mt_Ikoma` | 135.6787 | 34.6798 | 600 |
| `DRAGON_Mt_Krigamine` | 138.1683 | 36.0981 | 1674 |
| `DRAGON_Mt_Rokko` | 135.2300 | 34.7570 | 797 |
| `DRAGON_NIER` | 126.6397 | 37.5689 | 27 |
| `DRAGON_NREL-Golden` | -105.1780 | 39.7437 | 1833 |
| `DRAGON_NW_Harris_CO` | -95.6739 | 30.0394 | 51 |
| `DRAGON_Nara` | 135.8280 | 34.6880 | 80 |
| `DRAGON_Nishiharima` | 134.3360 | 35.0260 | 420 |
| `DRAGON_Niwot_Ridge` | -105.5333 | 40.0318 | 2886 |
| `DRAGON_OLNES` | -77.0683 | 39.1491 | 180 |
| `DRAGON_ONNGS` | -76.8191 | 39.3878 | 177 |
| `DRAGON_Omachi` | 137.8514 | 36.5031 | 751 |
| `DRAGON_Osaka-North` | 135.5100 | 34.7740 | 50 |
| `DRAGON_Osaka-South` | 135.5039 | 34.5435 | 30 |
| `DRAGON_Osaka_Center` | 135.5309 | 34.6685 | 30 |
| `DRAGON_PATUX` | -76.7094 | 38.8272 | 26 |
| `DRAGON_Padonia` | -76.6317 | 39.4620 | 120 |
| `DRAGON_Pandan_Resrv` | 103.7424 | 1.3188 | 2 |
| `DRAGON_Parlier` | -119.5037 | 36.5974 | 104 |
| `DRAGON_Pasadena` | -76.4554 | 39.1116 | 17 |
| `DRAGON_PayaTerubong` | 100.2758 | 5.3760 | 30 |
| `DRAGON_Permatang_DL` | 100.2713 | 5.2779 | 13 |
| `DRAGON_PineyOrchard` | -76.7192 | 39.0608 | 59 |
| `DRAGON_Platteville` | -104.7261 | 40.1828 | 1523 |
| `DRAGON_Pondok_Upeh` | 100.2266 | 5.3332 | 16 |
| `DRAGON_Porterville` | -119.0550 | 36.0318 | 136 |
| `DRAGON_Pusan_NU` | 129.0825 | 35.2354 | 78 |
| `DRAGON_Pylesville` | -76.4053 | 39.6752 | 158 |
| `DRAGON_RCKMD` | -77.0962 | 39.0656 | 100 |
| `DRAGON_Rocky_Flats` | -105.1886 | 39.9128 | 1803 |
| `DRAGON_SHADY` | -76.5061 | 38.8407 | 3 |
| `DRAGON_SPBRK` | -77.0058 | 39.0581 | 110 |
| `DRAGON_Sanggye` | 127.0684 | 37.6589 | 35 |
| `DRAGON_SeabrookPark` | -95.0155 | 29.5830 | 4 |
| `DRAGON_Shafter` | -119.2725 | 35.5036 | 86 |
| `DRAGON_Sinjeong` | 126.8586 | 37.5234 | 27 |
| `DRAGON_Smith_Point` | -94.7870 | 29.5461 | 1 |
| `DRAGON_Soha` | 126.8847 | 37.4521 | 48 |
| `DRAGON_St_Johns_Is` | 103.8496 | 1.2180 | 15 |
| `DRAGON_Suwa` | 138.1088 | 36.0456 | 766 |
| `DRAGON_TKMPR` | -76.9972 | 38.9953 | 90 |
| `DRAGON_Takayama` | 137.3045 | 36.2528 | 1296 |
| `DRAGON_Temasek_Poly` | 103.9306 | 1.3448 | 10 |
| `DRAGON_Tranquility` | -120.3823 | 36.6343 | 43 |
| `DRAGON_Tsukuba` | 140.1203 | 36.0506 | 30 |
| `DRAGON_UH_Sugarland` | -95.6520 | 29.5741 | 22 |
| `DRAGON_UH_W_Liberty` | -94.9781 | 30.0583 | 24 |
| `DRAGON_UMRLB` | -76.8141 | 38.8913 | 44 |
| `DRAGON_UiTM` | 100.4163 | 5.3831 | 7 |
| `DRAGON_Visalia` | -119.3930 | 36.3141 | 89 |
| `DRAGON_WSTFD` | -76.9462 | 39.3016 | 173 |
| `DRAGON_Welch` | -105.1395 | 39.6388 | 1743 |
| `DRAGON_Weld_Co_Twr` | -104.7374 | 40.3864 | 1484 |
| `DRAGON_West_Houston` | -95.6569 | 29.8331 | 34 |
| `DRAGON_WileyFord` | -78.7736 | 39.6104 | 217 |
| `DRAGON_Worton` | -76.0916 | 39.2854 | 24 |
| `DRAGON_Yishun_ITE` | 103.8449 | 1.4346 | 2 |
| `Dahkla` | -15.9500 | 23.7167 | 12 |
| `Dakar` | -16.9586 | 14.3942 | 21 |
| `Dakar_Belair` | -17.4256 | 14.7017 | 15 |
| `Dalanzadgad` | 104.4192 | 43.5772 | 1470 |
| `Dalma` | 52.3317 | 24.5022 | 16 |
| `Darwin` | 130.8915 | -12.4240 | 29 |
| `Davos` | 9.8437 | 46.8128 | 1589 |
| `Dayton` | -84.1096 | 39.7760 | 243 |
| `Dead_Horse` | -148.6983 | 69.4283 | 332 |
| `Dead_Sea` | 35.4500 | 31.1000 | -410 |
| `Debrzyna_PULS` | 16.5922 | 53.7825 | 158 |
| `Delhi-Workshop` | 77.1044 | 28.9518 | 15 |
| `Denver_LaCasa` | -105.0052 | 39.7795 | 1601 |
| `Dhabi` | 54.3828 | 24.4806 | 15 |
| `Dhadnah` | 56.3247 | 25.5128 | 81 |
| `Dhaka_University` | 90.3982 | 23.7284 | 34 |
| `Dharwar` | 74.9886 | 15.4286 | 746 |
| `Dibrugarh_Univ` | 94.8969 | 27.4508 | 119 |
| `DigitalGlobe_Cal` | -105.1372 | 40.1389 | 1539 |
| `Dilar` | -3.3859 | 37.0630 | 2884 |
| `Djougou` | 1.5990 | 9.7601 | 467 |
| `Doi_Ang_Khang` | 99.0454 | 19.9324 | 1536 |
| `Doi_Inthanon` | 98.4856 | 18.5900 | 2565 |
| `Dolly_Sods` | -79.4300 | 39.1100 | 1182 |
| `Donetsk` | 37.8094 | 48.0208 | 214 |
| `Dongsha_Island` | 116.7288 | 20.6986 | 5 |
| `Douliu` | 120.5448 | 23.7117 | 60 |
| `Dry_Tortugas` | -82.8719 | 24.6281 | 3 |
| `Dugway_Utah` | -113.2141 | 40.1019 | 1314 |
| `Duke_Forest_NC_US` | -79.0932 | 35.9708 | 172 |
| `Dunedin` | 170.5136 | -45.8639 | 43 |
| `Dunhuang` | 94.7940 | 40.0384 | 1381 |
| `Dunhuang_LZU` | 94.9550 | 40.4924 | 1061 |
| `Dunkerque` | 2.3681 | 51.0354 | 5 |
| `Durban_UKZN` | 30.9440 | -29.8172 | 205 |
| `Dushanbe` | 68.8579 | 38.5533 | 821 |
| `ECCOE-CoconinoNF-AZ` | -111.5662 | 35.4478 | 1944 |
| `ECCOE-EROS-InstFarm` | -96.6218 | 43.7337 | 485 |
| `ECCOE-Edwards-AFB` | -117.8797 | 34.9474 | 694 |
| `ECCOE-Guymon-OK` | -101.4787 | 36.7148 | 920 |
| `ECCOE-Mann-Farm-SD` | -98.2150 | 43.9971 | 393 |
| `ECCOE-Moneta-WY` | -107.6954 | 43.1504 | 1674 |
| `ECCOE-SDSU-R-Park` | -96.7622 | 44.3211 | 507 |
| `EIM-Sindos` | 22.7997 | 40.6897 | 12 |
| `EIN_TAMAR` | 35.3892 | 30.9457 | -368 |
| `EOPACE1` | -75.7507 | 36.1822 | 9 |
| `EOPACE2` | -75.7447 | 36.1836 | 9 |
| `EPA-NCU` | 121.1855 | 24.9675 | 144 |
| `EPA-Res_Triangle_Pk` | -78.8700 | 35.8800 | 109 |
| `ESP-VLC-ELPALMAR` | -0.3264 | 39.2979 | 0 |
| `ETNA` | 15.0194 | 37.6135 | 736 |
| `ETNA_VENA` | 15.1386 | 37.7905 | 735 |
| `EVK2-CNR` | 86.8149 | 27.9578 | 5079 |
| `EastMalling_MO` | 0.4400 | 51.2900 | 33 |
| `East_Brunswick` | -74.4294 | 40.4623 | 29 |
| `Easton-MDE` | -76.0842 | 38.7950 | 4 |
| `Easton_Airport` | -76.0726 | 38.8075 | 15 |
| `Edinburgh` | -3.1791 | 55.9240 | 98 |
| `Edmonton` | -113.6360 | 53.5490 | 683 |
| `Eforie` | 28.6322 | 44.0750 | 40 |
| `Egbert` | -79.7814 | 44.2315 | 264 |
| `Egbert_X` | -79.7814 | 44.2315 | 264 |
| `Eilat` | 34.9175 | 29.5025 | 15 |
| `El_Alto-Altiplano` | -68.1986 | -16.5100 | 4050 |
| `El_Arenosillo` | -6.7335 | 37.1050 | 59 |
| `El_Farafra` | 27.9902 | 27.0580 | 92 |
| `El_Nido_Airport` | 119.4135 | 11.2051 | 4 |
| `El_Refugio` | -62.0347 | -14.7664 | 225 |
| `El_Segundo` | -118.3823 | 33.9125 | 25 |
| `Elandsfontein` | 29.4176 | -26.2453 | 1740 |
| `Ellington_Field` | -95.1800 | 29.6000 | 25 |
| `Epanomi` | 22.9780 | 40.3750 | 20 |
| `Eriswil_TROPOS` | 7.8729 | 47.0705 | 921 |
| `Erlin` | 120.4096 | 23.9253 | 16 |
| `Ersa` | 9.3593 | 43.0037 | 80 |
| `Escudero_Station` | -58.9657 | -62.2015 | 33 |
| `Etosha_Pan` | 15.9144 | -19.1750 | 1131 |
| `Evora` | -7.9115 | 38.5678 | 293 |
| `Exeter_MO` | -3.4752 | 50.7285 | 40 |
| `FLIN_FLON` | -101.6900 | 54.6700 | 305 |
| `FORTH_CRETE` | 25.2824 | 35.3327 | 20 |
| `FORTH_RSLab` | 25.1329 | 35.3361 | 50 |
| `FZJ-JOYCE` | 6.4131 | 50.9083 | 111 |
| `Fang` | 99.2064 | 19.9134 | 480 |
| `Farmington_RSVP` | -108.4800 | 36.7974 | 1641 |
| `Fengshan` | 120.3459 | 22.6296 | 39 |
| `Finokalia-FKL` | 25.6698 | 35.3377 | 258 |
| `Flor_De_Oro` | -61.0139 | -13.5531 | 225 |
| `Flushing` | -73.8157 | 40.7342 | 60 |
| `Fontainebleau` | 2.6803 | 48.4067 | 85 |
| `Fort_McKay` | -111.6400 | 57.1835 | 267 |
| `Fort_McMurray` | -111.4761 | 56.7523 | 360 |
| `Fowlers_Gap` | 141.7008 | -31.0863 | 181 |
| `Frederick_Douglas` | -76.6546 | 39.3155 | 80 |
| `Freiburg_ALU` | 7.8486 | 48.0011 | 324 |
| `Frenchman_Flat` | -115.9348 | 36.8093 | 940 |
| `Fresno` | -119.7732 | 36.7817 | 97 |
| `Fresno_2` | -119.7730 | 36.7854 | 100 |
| `Fresno_X` | -119.7732 | 36.7817 | 97 |
| `Frioul` | 5.2933 | 43.2661 | 40 |
| `Frying_Pan_Tower` | -77.5901 | 33.4853 | 41 |
| `Fuguei_Cape` | 121.5379 | 25.2975 | 50 |
| `Fukue` | 128.6820 | 32.7520 | 80 |
| `Fukuoka` | 130.4750 | 33.5240 | 30 |
| `GISS` | -73.9599 | 40.7977 | 50 |
| `GOA_INDIA` | 73.8061 | 15.4525 | 20 |
| `GORDO_rest` | -55.9930 | -15.4010 | 196 |
| `GOT_Seaprism` | 101.4123 | 9.2862 | 10 |
| `GSFC` | -76.8398 | 38.9925 | 87 |
| `GSFC_Cloud` | -76.8398 | 38.9925 | 87 |
| `GSFC_POLAR` | -76.8398 | 38.9925 | 87 |
| `GSFC_Profiling` | -76.8398 | 38.9925 | 87 |
| `Gageocho_Station` | 124.5929 | 33.9420 | 26 |
| `Gainesville_Airport` | -82.2610 | 29.6958 | 37 |
| `Gaithersburg` | -77.2083 | 39.1333 | 139 |
| `Galata_Platform` | 28.1932 | 43.0446 | 31 |
| `Galati_Rexdan` | 28.0372 | 45.4352 | 55 |
| `Gandhi_College` | 84.1279 | 25.8710 | 60 |
| `Gangneung_WNU` | 128.8670 | 37.7710 | 60 |
| `Garmisch_KIT` | 11.0631 | 47.4764 | 742 |
| `GasLab_SJ_CostaRica` | -84.0425 | 9.9394 | 1230 |
| `Georgia_Tech` | -84.3995 | 33.7802 | 294 |
| `Girardota_Colombia` | -75.4490 | 6.3763 | 1452 |
| `Glasgow_MO` | -4.5312 | 55.9068 | 59 |
| `Glendale_Park` | -76.5788 | 39.3837 | 109 |
| `Gloria` | 29.3597 | 44.6000 | 30 |
| `Gobabeb` | 15.0411 | -23.5616 | 405 |
| `Goldstone` | -116.7917 | 35.2333 | 1100 |
| `Gorongosa` | 34.3507 | -18.9784 | 30 |
| `Gosan_NIMS_SNU` | 126.2058 | 33.3001 | 52 |
| `Gosan_SNU` | 126.1617 | 33.2922 | 72 |
| `Gotland` | 18.9500 | 57.9167 | 10 |
| `Gozo` | 14.2647 | 36.0341 | 111 |
| `Graciosa` | -28.0297 | 39.0911 | 15 |
| `Granada` | -3.6050 | 37.1640 | 680 |
| `Grand_Forks` | -97.3255 | 47.9117 | 268 |
| `Grand_Forks_UND` | -97.0870 | 47.9215 | 275 |
| `Granite_Island` | -87.4120 | 46.7208 | 183 |
| `Great_Falls_INSPYRE` | -111.3102 | 47.6777 | 1104 |
| `Greifswald_Univ` | 13.4039 | 54.0913 | 24 |
| `Greyhills_Tuba_AZ` | -111.2212 | 36.1270 | 1470 |
| `Grizzly_Bay` | -122.0562 | 38.1082 | 4 |
| `Guadeloup` | -61.5284 | 16.2249 | 39 |
| `Guadiana-UGR` | -3.2285 | 37.9108 | 370 |
| `Guadiana_UGR_4` | -3.2276 | 37.9150 | 368 |
| `Gual_Pahari` | 77.1505 | 28.4261 | 250 |
| `Guam` | 144.8008 | 13.4306 | 62 |
| `Gustav_Dalen_Tower` | 17.4668 | 58.5942 | 25 |
| `Gwangju_GIST` | 126.8431 | 35.2283 | 52 |
| `HBOI` | -80.3569 | 27.5343 | 5 |
| `HESS` | 16.5029 | -23.2730 | 1818 |
| `HJAndrews` | -122.2239 | 44.2386 | 830 |
| `HOPE-Hambach` | 6.4639 | 50.8972 | 110 |
| `HOPE-Inselhombroich` | 6.6436 | 51.1514 | 70 |
| `HOPE-Krauthausen` | 6.4145 | 50.8796 | 100 |
| `HOPE-Melpitz` | 12.9276 | 51.5255 | 84 |
| `HOPE-RWTH-Aachen` | 6.0606 | 50.7777 | 230 |
| `Hada_El-Sham` | 39.7289 | 21.8020 | 254 |
| `Hagerstown` | -77.7250 | 39.7083 | 200 |
| `Hainich_UGOE` | 10.4522 | 51.0792 | 439 |
| `Halifax` | -63.5940 | 44.6380 | 65 |
| `Hamburg` | 9.9733 | 53.5683 | 120 |
| `Hamilton_El_MS` | -76.5582 | 39.3590 | 100 |
| `Hamim` | 54.3000 | 22.9667 | 105 |
| `Hampton_Roads` | -76.4500 | 36.7833 | 10 |
| `Hampton_University` | -76.3365 | 37.0204 | 12 |
| `Hangzhou-ZFU` | 119.7274 | 30.2572 | 42 |
| `Hangzhou_City` | 120.1569 | 30.2896 | 30 |
| `Hankuk_UFS` | 127.2658 | 37.3388 | 167 |
| `Hanle_Observatory` | 78.9650 | 32.7789 | 4500 |
| `Hart_Miller_Island` | -76.3628 | 39.2419 | 5 |
| `Harvard_Forest` | -72.1880 | 42.5320 | 339 |
| `Hawaii` | -156.2532 | 20.7100 | 3050 |
| `Hefei` | 117.1622 | 31.9047 | 36 |
| `Hel_IGF` | 18.8130 | 54.6030 | 20 |
| `Helgoland` | 7.8874 | 54.1779 | 33 |
| `Helmos_NTUA` | 22.1983 | 38.0056 | 1700 |
| `Helsinki` | 24.9607 | 60.2037 | 53 |
| `Helsinki_Lighthouse` | 24.9264 | 59.9490 | 20 |
| `Heng-Chun` | 120.6995 | 22.0547 | 25 |
| `HengChun-MetSta` | 120.7461 | 22.0036 | 26 |
| `Henties_Bay` | 14.2597 | -22.0951 | 20 |
| `Hermosillo` | -110.9600 | 29.0747 | 237 |
| `Herstmonceux` | 0.3344 | 50.8675 | 83 |
| `Hetauda` | 85.0309 | 27.4283 | 465 |
| `Highfield` | 0.1745 | 51.6080 | 42 |
| `Hog_Island` | -75.6750 | 37.4530 | 15 |
| `HohenpeissenbergDWD` | 11.0119 | 47.8019 | 990 |
| `Hokkaido_University` | 141.3407 | 43.0755 | 59 |
| `Homburi` | -1.5467 | 15.3292 | 280 |
| `Hong_Kong_Hok_Tsui` | 114.2580 | 22.2097 | 80 |
| `Hong_Kong_PolyU` | 114.1797 | 22.3033 | 30 |
| `Hong_Kong_Sheung` | 114.1166 | 22.4833 | 40 |
| `Honolulu` | -157.8861 | 21.3172 | 5 |
| `Hornsund` | 15.5403 | 77.0015 | 12 |
| `Howard_Univ-IRB` | -77.0215 | 38.9194 | 78 |
| `Howland` | -68.7402 | 45.2041 | 120 |
| `Hua_Hin` | 99.9511 | 12.6344 | 1 |
| `Huambo` | 15.7046 | -12.8679 | 1670 |
| `Huancayo-IGP` | -75.3209 | -12.0402 | 3313 |
| `Huang_Shan` | 118.1500 | 30.1300 | 1840 |
| `Huelva` | -6.5687 | 37.0163 | 25 |
| `Hyytiala` | 24.2959 | 61.8464 | 191 |
| `IAOCA-KRSU` | 78.5289 | 42.4638 | 1930 |
| `IASBS` | 48.5071 | 36.7052 | 1805 |
| `ICIMOD` | 85.3233 | 27.6466 | 1326 |
| `ICIPE-Mbita` | 34.2061 | -0.4315 | 1152 |
| `IER_Cinzana` | -5.9339 | 13.2784 | 285 |
| `IHOP-Homestead` | -100.6062 | 36.5583 | 850 |
| `IITM_ARTCI_Bhopal` | 77.2443 | 23.5723 | 464 |
| `IIT_Delhi` | 77.1926 | 28.5450 | 15 |
| `IIT_KGP_EXT_Kolkata` | 88.4180 | 22.5740 | 10 |
| `IMAA_Potenza` | 15.7237 | 40.6013 | 770 |
| `IMC_Oristano` | 8.5000 | 39.9100 | 10 |
| `IMPACTS_UConn` | -72.2581 | 41.8182 | 214 |
| `IMPROVE-MammothCave` | -86.1479 | 37.1318 | 235 |
| `IMS-METU-ERDEMLI` | 34.2550 | 36.5650 | 3 |
| `ISDGM_CNR` | 12.3320 | 45.4370 | 20 |
| `IUP_Heidelberg_DE` | 8.6746 | 49.4173 | 144 |
| `Iasi_LOASL` | 27.5556 | 47.1931 | 175 |
| `Ibirapuera` | -46.6509 | -23.5892 | 806 |
| `Ieodo_Station` | 125.1824 | 32.1230 | 29 |
| `Ilo_UNAM` | -71.3389 | -17.6020 | 85 |
| `Ilorin` | 4.6745 | 8.4841 | 400 |
| `Incheon` | 126.6372 | 37.5688 | 22 |
| `Inhaca` | 32.9050 | -26.0406 | 74 |
| `Inner_Mongolia` | 115.9537 | 42.6832 | 1343 |
| `Innsbruck_MUI` | 11.3857 | 47.2642 | 620 |
| `Invercargill_TROPOS` | 168.3308 | -46.4175 | 5 |
| `Ioannina_UoI` | 20.8370 | 39.6160 | 540 |
| `Iowa_City` | -91.5371 | 41.6652 | 242 |
| `Iqaluit` | -68.5430 | 63.7476 | 15 |
| `Irbe_Lighthouse` | 21.7230 | 57.7509 | 38 |
| `Irkutsk` | 103.0866 | 51.7998 | 670 |
| `Ispra` | 8.6267 | 45.8030 | 235 |
| `Issyk-Kul` | 76.9831 | 42.6228 | 1650 |
| `Itajuba` | -45.4524 | -22.4133 | 856 |
| `Ittoqqortoormiit` | -21.9512 | 70.4848 | 68 |
| `Izana` | -16.4991 | 28.3093 | 2401 |
| `JARU_TOWN` | -62.4678 | -10.4431 | 170 |
| `JUNGFRAU` | 7.9850 | 46.5475 | 3564 |
| `Jabal_Hafeet` | 55.7764 | 24.0582 | 1059 |
| `Jabiru` | 132.8931 | -12.6607 | 30 |
| `Jaipur` | 75.8062 | 26.9058 | 450 |
| `Jakarta` | 106.8417 | -6.1557 | 10 |
| `JamTown` | -63.1798 | -9.1909 | 101 |
| `Jamari` | -63.0686 | -9.1991 | 129 |
| `Jambi` | 103.6416 | -1.6324 | 30 |
| `James_Res_Center` | -76.6592 | 35.8726 | 5 |
| `Jaru` | -62.5477 | -10.3862 | 192 |
| `Jaru_Reserve` | -61.9333 | -10.0833 | 162 |
| `Jeonju_RDA` | 127.0550 | 35.8284 | 42 |
| `Ji_Parana` | -61.8000 | -10.8600 | 168 |
| `Ji_Parana_SE` | -61.8515 | -10.9343 | 218 |
| `Ji_Parana_UNIR` | -61.9686 | -10.8822 | 175 |
| `Ji_Parana_UNIR_2` | -61.9812 | -10.9702 | 171 |
| `Jingtai` | 104.1000 | 37.3333 | 1583 |
| `Joberg` | 28.0292 | -26.1861 | 1736 |
| `Jomsom` | 83.7142 | 28.7782 | 2825 |
| `JonesERC` | -84.4711 | 31.2308 | 50 |
| `Juan_Carlos_I_base` | -60.3894 | -62.6631 | 5 |
| `Jug_Bay` | -76.7781 | 38.7667 | 35 |
| `KAUST_Campus` | 39.1028 | 22.3048 | 11 |
| `KEMPTEN_UAS` | 10.3141 | 47.7158 | 718 |
| `KIOST_Ansan` | 126.8317 | 37.2860 | 8 |
| `KITcube_Bolzano` | 11.3216 | 46.4552 | 238 |
| `KITcube_Karlsruhe` | 8.4279 | 49.0933 | 140 |
| `KITcube_Masada` | 35.3723 | 31.3225 | -350 |
| `KITcube_Rottenburg` | 8.9554 | 48.4891 | 339 |
| `KITcube_Save` | 2.4279 | 8.0009 | 166 |
| `KITcube_VS` | 8.4865 | 48.0561 | 765 |
| `KITcube_WadiRum` | 35.3858 | 29.7389 | 782 |
| `KLOCX_Kappelrodeck` | 8.1079 | 48.5973 | 199 |
| `KLOCX_Kolsass` | 11.6223 | 47.3053 | 542 |
| `KONZA_EDC` | -96.6096 | 39.1023 | 341 |
| `KORUS_Baeksa` | 127.5691 | 37.4116 | 64 |
| `KORUS_Daegwallyeong` | 128.7587 | 37.6871 | 837 |
| `KORUS_Iksan` | 127.0052 | 35.9622 | 84 |
| `KORUS_Kyungpook_NU` | 128.6064 | 35.8900 | 65 |
| `KORUS_Mokpo_NU` | 126.4374 | 34.9134 | 26 |
| `KORUS_NIER` | 126.6397 | 37.5689 | 27 |
| `KORUS_Olympic_Park` | 127.1242 | 37.5217 | 45 |
| `KORUS_Songchon` | 127.4895 | 37.3385 | 90 |
| `KORUS_Taehwa` | 127.3103 | 37.3125 | 152 |
| `KORUS_UNIST_Ulsan` | 129.1897 | 35.5819 | 106 |
| `KULOB` | 69.8078 | 37.9386 | 600 |
| `KUOPIO_VEHMASMAKI` | 27.5443 | 62.7391 | 192 |
| `Kaashidhoo` | 73.4660 | 4.9650 | 10 |
| `Kaiping` | 112.5386 | 22.3152 | 51 |
| `Kaloma` | 24.8275 | -14.8600 | 1230 |
| `Kandahar` | 65.8478 | 31.5086 | 1007 |
| `Kangerlussuaq` | -50.6214 | 66.9958 | 320 |
| `Kanpur` | 80.2316 | 26.5128 | 123 |
| `Kanpur_Central_RR` | 80.3506 | 26.4555 | 128 |
| `Kanzelhohe_Obs` | 13.9013 | 46.6772 | 1526 |
| `Kaohsiung` | 120.2922 | 22.6756 | 15 |
| `Kaoma` | 24.7948 | -14.7927 | 1179 |
| `Kapoho` | -154.8108 | 19.5162 | 7 |
| `Karachi` | 67.1359 | 24.9457 | 49 |
| `Karlsruhe` | 8.4279 | 49.0933 | 140 |
| `Karunya_University` | 76.7441 | 10.9353 | 478 |
| `Kasama` | 31.1362 | -10.2170 | 1392 |
| `Kashi` | 75.9304 | 39.5043 | 1320 |
| `Kathmandu-Bode` | 85.3900 | 27.6800 | 1297 |
| `Kathmandu_Univ` | 85.5383 | 27.6011 | 1510 |
| `Katibougou` | -7.5320 | 12.9167 | 304 |
| `Kejimkujik` | -65.2833 | 44.3833 | 90 |
| `Kellogg_LTER` | -85.3717 | 42.4080 | 293 |
| `Kelowna` | -119.3730 | 49.9553 | 344 |
| `Kelowna_UAS` | -119.4001 | 49.9413 | 456 |
| `Kemigawa_Offshore` | 140.0233 | 35.6108 | 8 |
| `Key_Biscayne` | -80.1633 | 25.7320 | 10 |
| `Key_Biscayne2` | -80.1633 | 25.7320 | 0 |
| `Khalifa_University` | 54.5011 | 24.4180 | 4 |
| `Kibale` | 30.3575 | 0.5605 | 1536 |
| `Kigali_Rwanda` | 30.0642 | -1.9617 | 1540 |
| `Kirtland_AFB` | -106.5074 | 34.9508 | 1711 |
| `Kluane_Lake` | -138.4100 | 61.0270 | 773 |
| `Kobe` | 135.2910 | 34.7200 | 20 |
| `Koforidua_ANUC` | -0.3021 | 6.1094 | 205 |
| `Kolfield` | -74.4764 | 39.8022 | 50 |
| `Kolimbari` | 23.7833 | 35.5333 | 22 |
| `Konza` | -96.5597 | 39.0825 | 457 |
| `Korea_University` | 127.0251 | 37.5851 | 65 |
| `Kosetice_Inoe` | 15.1150 | 49.5580 | 520 |
| `Kosetice_NAOK` | 15.0813 | 49.5718 | 530 |
| `Krasnoyarsk` | 92.7667 | 55.9833 | 202 |
| `Kuching` | 110.3486 | 1.4906 | 28 |
| `Kuching_Swinburne` | 110.3567 | 1.5317 | 96 |
| `Kuopio` | 27.6336 | 62.8924 | 105 |
| `Kupang` | 123.6671 | -10.1392 | 30 |
| `Kuujjuarapik` | -77.7600 | 55.2800 | 20 |
| `Kuwait_Airport` | 47.9720 | 29.2420 | 56 |
| `Kuwait_Inst_Sci_Res` | 47.9065 | 29.3379 | 10 |
| `Kuwait_University` | 47.9710 | 29.3250 | 42 |
| `Kuwait_University_2` | 47.8970 | 29.2576 | 39 |
| `Kwajalein_Atoll` | 167.7428 | 8.8475 | 2 |
| `Kyanjin_Gompa` | 85.5663 | 28.2113 | 3862 |
| `Kyiv` | 30.4967 | 50.3636 | 200 |
| `Kyiv-AO` | 30.4980 | 50.4523 | 200 |
| `Kyungil_University` | 128.8236 | 36.0717 | 447 |
| `LA-TM` | 119.4400 | 30.3240 | 439 |
| `LAMTO-STATION` | -5.0266 | 6.2235 | 105 |
| `LAQUILA_Coppito` | 13.3506 | 42.3684 | 656 |
| `LISCO` | -73.3418 | 40.9545 | 12 |
| `LMOS_Zion_Site` | -87.8100 | 42.4676 | 180 |
| `LOS_FIEROS_98` | -60.9290 | -14.5560 | 208 |
| `LSU` | -91.1839 | 30.4068 | 15 |
| `LW-SCAN` | -97.9788 | 34.9605 | 358 |
| `La_Crau` | 4.8190 | 43.5765 | 32 |
| `La_Jolla` | -117.2511 | 32.8685 | 80 |
| `La_Laguna` | -16.3211 | 28.4819 | 568 |
| `La_Palma` | -17.8486 | 28.4867 | 630 |
| `La_Parguera` | -67.0454 | 17.9704 | 12 |
| `La_Parva` | -70.2972 | -33.3304 | 2712 |
| `La_Paz` | -68.0665 | -16.5390 | 3439 |
| `Laegeren` | 8.3644 | 47.4783 | 763 |
| `Lahore` | 74.2641 | 31.4799 | 209 |
| `Lake_Argyle` | 128.7485 | -16.1081 | 150 |
| `Lake_Erie` | -83.1936 | 41.8256 | 174 |
| `Lake_Lefroy` | 121.7050 | -31.2550 | 300 |
| `Lake_Okeechobee` | -80.7892 | 26.9017 | 9 |
| `Lake_Okeechobee_N` | -80.7888 | 27.1391 | 10 |
| `Lake_Varese` | 8.7579 | 45.8083 | 238 |
| `Lakeland_El_MS` | -76.6453 | 39.2541 | 38 |
| `Lamezia_Terme` | 16.2321 | 38.8764 | 8 |
| `Lampedusa` | 12.6317 | 35.5167 | 45 |
| `Lan_Yu_Island` | 121.5581 | 22.0373 | 348 |
| `Lanai` | -156.9217 | 20.7350 | 20 |
| `Lanai2` | -156.9850 | 20.8261 | 133 |
| `Langtang` | 85.4925 | 28.0122 | 3670 |
| `Langtang_BC` | 85.6098 | 28.2144 | 4901 |
| `Lannion` | -3.4619 | 48.7308 | 15 |
| `Lansdowne_HS` | -76.6485 | 39.2451 | 35 |
| `Lanzhou_City` | 103.8534 | 36.0481 | 1516 |
| `Las_Cardes` | -71.2578 | -30.2508 | 280 |
| `Las_Galletas` | -16.6545 | 28.0152 | 20 |
| `Latoya` | 23.2999 | -15.6781 | 1064 |
| `Le_Fauga` | 1.2846 | 43.3842 | 193 |
| `Learmonth` | 114.0967 | -22.2407 | 9 |
| `Lecce_University` | 18.1114 | 40.3351 | 30 |
| `Leicester` | -1.1223 | 52.6193 | 89 |
| `Leipzig` | 12.4353 | 51.3525 | 125 |
| `Leland_HS` | -90.8928 | 33.4021 | 37 |
| `Lerwick_MO` | -1.1851 | 60.1394 | 82 |
| `Lewis-Clark_ID_USA` | -117.0272 | 46.4132 | 268 |
| `Lhasa` | 91.0329 | 29.6455 | 3690 |
| `Liangning` | 122.7013 | 41.5118 | 15 |
| `Lille` | 3.1417 | 50.6117 | 60 |
| `Lingshan_Mountain` | 115.4962 | 40.0537 | 1653 |
| `Litang` | 100.2618 | 29.9763 | 3930 |
| `Loch_Leven` | -3.3516 | 56.1880 | 111 |
| `Lochiel` | -122.6020 | 49.0280 | 86 |
| `Loftus_MO` | -0.8617 | 54.5627 | 159 |
| `London-CDN` | -81.2700 | 43.0080 | 258 |
| `London-UCL-UAO` | -0.1311 | 51.5243 | 47 |
| `Longyearbyen` | 15.6490 | 78.2228 | 30 |
| `Lopburi` | 101.1874 | 15.2667 | 49 |
| `Los_Alamos` | -106.3261 | 35.8736 | 2290 |
| `Los_Fieros` | -60.6167 | -14.5500 | 734 |
| `Los_Leones_Auger` | -69.4498 | -35.4958 | 1385 |
| `Loskop_Dam` | 29.3516 | -25.4076 | 1025 |
| `Luang_Namtha` | 101.4162 | 20.9311 | 557 |
| `Lubango` | 13.4450 | -14.9580 | 2047 |
| `Lubbock_TTU_TX_USA` | -102.0505 | 33.6105 | 1021 |
| `Lucinda` | 146.3861 | -18.5198 | 8 |
| `Lugansk` | 39.3647 | 48.5704 | 90 |
| `Lulin` | 120.8736 | 23.4686 | 2868 |
| `Lumbini` | 83.2800 | 27.4900 | 110 |
| `Lumbini_North` | 83.2821 | 27.5037 | 89 |
| `Lunar_Lake` | -115.9884 | 38.3901 | 1749 |
| `MAARCO` | 54.6588 | 24.7003 | 10 |
| `MAGIC_ORM_La_Palma` | -17.8907 | 28.7618 | 2200 |
| `MALE` | 73.5292 | 4.1917 | 2 |
| `MAXAR_FUTON` | -104.8850 | 40.0356 | 1522 |
| `MCO-Hanimaadhoo` | 73.1832 | 6.7763 | 13 |
| `MD_Science_Center` | -76.6121 | 39.2812 | 15 |
| `MISR-JPL` | -118.1744 | 34.1990 | 367 |
| `MPI_Mainz` | 8.2375 | 49.9920 | 147 |
| `MVCO` | -70.5667 | 41.3250 | 10 |
| `Mace_Head` | -9.8994 | 53.3258 | 20 |
| `Madison` | -89.4100 | 43.0700 | 326 |
| `Madrid` | -3.7239 | 40.4519 | 680 |
| `Maeson` | 99.1707 | 19.8305 | 502 |
| `Maggie_Valley` | -83.0947 | 35.5198 | 917 |
| `Magurele_Inoe` | 26.0307 | 44.3483 | 90 |
| `Maido_OPAR` | 55.3831 | -21.0799 | 2160 |
| `Mainz` | 8.3000 | 49.9990 | 150 |
| `Majadas` | -5.7759 | 39.9550 | 258 |
| `Makassar` | 119.5723 | -4.9977 | 16 |
| `Malaga` | -4.4782 | 36.7152 | 56 |
| `Maldives_Gan` | 73.1500 | -0.6905 | 4 |
| `MammothCUES_CA_USA` | -119.0290 | 37.6430 | 2940 |
| `Mammoth_Lake` | -119.0333 | 37.6167 | 2930 |
| `Manaus` | -60.0386 | -2.5991 | 93 |
| `Manaus_EMBRAPA` | -59.9698 | -2.8905 | 115 |
| `Manchester_UoM` | -2.2320 | 53.4674 | 94 |
| `Mandalay_MTU` | 96.1861 | 21.9729 | 104 |
| `Manila_Observatory` | 121.0778 | 14.6352 | 63 |
| `Manus` | 147.4250 | -2.0600 | 4 |
| `Marambio` | -56.6252 | -64.2400 | 200 |
| `Marbella_San_Pedro` | -4.9934 | 36.4863 | 100 |
| `Maricopa` | -111.9723 | 33.0690 | 360 |
| `Marina` | -121.7880 | 36.8063 | 15 |
| `Marina_Airport_CA` | -121.7632 | 36.6739 | 44 |
| `Marseille` | 5.3838 | 43.2824 | 34 |
| `Marseille_ATMO` | 5.3950 | 43.3059 | 65 |
| `Martova` | 36.9530 | 49.9360 | 120 |
| `Masdar_Institute` | 54.6166 | 24.4416 | 4 |
| `Masdar_Institute_2` | 54.6166 | 24.4416 | 4 |
| `Matorova_FMI` | 24.2400 | 68.0000 | 340 |
| `Maun_Tower` | 23.5282 | -19.9021 | 951 |
| `Mauna_Loa` | -155.5768 | 19.5360 | 3402 |
| `McCall_AB_Polar` | -116.1156 | 44.8702 | 1524 |
| `McCall_AB_Standard` | -116.1156 | 44.8702 | 1524 |
| `McCall_Dragon_1` | -116.1962 | 44.7640 | 2247 |
| `McCall_Dragon_3` | -116.2894 | 45.0385 | 1179 |
| `McCall_Dragon_4` | -115.9146 | 45.2767 | 1865 |
| `McCall_Dragon_5` | -115.6834 | 45.2674 | 1774 |
| `McCall_Dragon_6` | -116.0255 | 45.4056 | 1139 |
| `McCall_Dragon_7` | -116.3295 | 45.4105 | 582 |
| `McCall_Dragon_8` | -115.8451 | 45.2689 | 1785 |
| `McCall_Dragon_9` | -115.8490 | 45.2724 | 1875 |
| `McClellan_AFB` | -121.3994 | 38.6678 | 20 |
| `McMurdo` | 162.8833 | -77.6250 | 75 |
| `Medellin` | -75.5779 | 6.2607 | 1471 |
| `Medenine-IRA` | 10.6425 | 33.4996 | 34 |
| `Melpitz` | 12.9276 | 51.5255 | 84 |
| `Merida_MEDA` | -89.6452 | 20.9839 | 25 |
| `Meridian_DEQ` | -116.3480 | 43.6007 | 808 |
| `Merredin` | 118.2264 | -31.4931 | 315 |
| `Mesa_Lakes` | -108.0981 | 39.0520 | 2966 |
| `Messina` | 15.5668 | 38.1975 | 15 |
| `MetObs_Lindenberg` | 14.1209 | 52.2093 | 120 |
| `Metsi` | 27.1324 | -26.4908 | 1404 |
| `Mexico_City` | -99.1817 | 19.3336 | 2268 |
| `Mezaira` | 53.7547 | 23.1045 | 201 |
| `Mfuwe` | 31.9308 | -13.2567 | 550 |
| `Miami` | -80.2797 | 25.7229 | 32 |
| `Midway_Island` | -177.3783 | 28.2098 | 20 |
| `Migal` | 35.5783 | 33.2364 | 200 |
| `Milyering` | 113.9231 | -22.0292 | 10 |
| `Mindelo_OSCM` | -24.9954 | 16.8778 | 10 |
| `Mingo` | -90.1432 | 36.9717 | 111 |
| `Minqin` | 102.9590 | 38.6070 | 1373 |
| `Minsk` | 27.6010 | 53.9200 | 235 |
| `Misamfu` | 31.2241 | -10.1712 | 1381 |
| `Missoula` | -114.0833 | 46.9167 | 976 |
| `Missoula_Health_Dpt` | -113.9956 | 46.8758 | 985 |
| `Missoula_Midslope` | -114.0259 | 46.9999 | 1613 |
| `Missoula_Pt_Six` | -113.9863 | 47.0413 | 2420 |
| `Missoula_Waterworks` | -113.9872 | 46.8809 | 1107 |
| `Mobile_C_050608` | 80.4886 | 26.3029 | 125 |
| `Mobile_C_052208` | 80.5150 | 26.3107 | 101 |
| `Mobile_C_060708` | 80.5268 | 26.4494 | 155 |
| `Mobile_C_062308` | 80.5296 | 26.3071 | 117 |
| `Mobile_DDun_051308W` | 77.9488 | 30.2347 | 706 |
| `Mobile_Kanpur_East` | 80.4394 | 26.4585 | 115 |
| `Mobile_Kanpur_SE` | 80.4181 | 26.3785 | 128 |
| `Mobile_Kanpur_South` | 80.3007 | 26.3529 | 128 |
| `Mobile_Kanpur_W2` | 80.1217 | 26.4185 | 130 |
| `Mobile_Kanpur_West` | 80.1232 | 26.4192 | 130 |
| `Mobile_N_011509_ND` | 76.9193 | 28.4212 | 221 |
| `Mobile_N_050608` | 80.4391 | 26.5062 | 103 |
| `Mobile_N_051308W` | 78.7776 | 26.9943 | 139 |
| `Mobile_N_051508E` | 81.9289 | 26.7735 | 100 |
| `Mobile_N_052208` | 80.4643 | 26.5099 | 127 |
| `Mobile_N_052908W` | 78.8266 | 26.9524 | 156 |
| `Mobile_N_053108E` | 81.9702 | 26.7687 | 106 |
| `Mobile_N_060708` | 80.5057 | 26.5307 | 122 |
| `Mobile_N_061408W` | 78.8578 | 26.9280 | 154 |
| `Mobile_N_061608E` | 81.9812 | 26.7699 | 85 |
| `Mobile_N_062308` | 80.4783 | 26.5130 | 126 |
| `Mobile_S_011509_ND` | 76.9395 | 28.3482 | 250 |
| `Mobile_S_050608` | 80.5328 | 26.1251 | 103 |
| `Mobile_S_051308W` | 78.8699 | 26.6360 | 142 |
| `Mobile_S_051508E` | 82.0614 | 26.2428 | 90 |
| `Mobile_S_052908W` | 78.8989 | 26.6637 | 147 |
| `Mobile_S_053108E` | 82.1067 | 26.2164 | 90 |
| `Mobile_S_060708` | 80.6109 | 26.1058 | 142 |
| `Mobile_S_061408W` | 78.9188 | 26.6832 | 149 |
| `Mobile_S_062308` | 80.5705 | 26.1478 | 122 |
| `Modena` | 10.9483 | 44.6291 | 56 |
| `Modesto` | -120.9942 | 37.6422 | 33 |
| `Mohawk_Mountain` | -73.2973 | 41.8214 | 510 |
| `Moldova` | 28.8156 | 47.0008 | 205 |
| `Momuy_MF` | -0.6092 | 43.6243 | 124 |
| `Monclova` | -101.4700 | 25.9500 | 1714 |
| `Mongu` | 23.1508 | -15.2536 | 1047 |
| `Mongu_Inn` | 23.1343 | -15.2667 | 1040 |
| `Mont_Joli` | -68.1560 | 48.6400 | 30 |
| `Monterey` | -121.8549 | 36.5926 | 50 |
| `Montesoro_Bastia` | 9.4351 | 42.6720 | 50 |
| `Montevideo_FING` | -56.1668 | -34.9182 | 71 |
| `Montezuma_Atacama` | -68.8543 | -22.5765 | 2824 |
| `Montreal` | -73.6208 | 45.5226 | 62 |
| `Montsec` | 0.7297 | 42.0514 | 1574 |
| `Moscow_MSU_MO` | 37.5220 | 55.7069 | 192 |
| `Moss_Landing` | -121.7882 | 36.7931 | 20 |
| `Mount_Chacaltaya` | -68.1315 | -16.3501 | 5233 |
| `Mount_Gibbes` | -82.2857 | 35.7352 | 1999 |
| `Mount_Wilson` | -118.0559 | 34.2247 | 1710 |
| `Mt_Cimone` | 10.4209 | 44.1158 | 2135 |
| `Mt_Royal_ES_MS` | -76.6251 | 39.3091 | 80 |
| `Mt_WLG` | 100.8958 | 36.2833 | 3816 |
| `Mt_Washington_ES` | -76.6546 | 39.3663 | 100 |
| `Mukdahan` | 104.6761 | 16.6067 | 166 |
| `Munich_Maisach` | 11.2580 | 48.2090 | 520 |
| `Munich_University` | 11.5730 | 48.1480 | 533 |
| `Murcia` | -1.1707 | 38.0010 | 69 |
| `Muscat` | 58.4357 | 23.6064 | 22 |
| `Mussafa` | 54.4667 | 24.3717 | 10 |
| `Muztagh_Ata` | 75.0388 | 38.4082 | 3674 |
| `Mwinilunga` | 24.4307 | -11.7400 | 1375 |
| `NAM_CO` | 90.9625 | 30.7725 | 4746 |
| `NASA_Ames` | -122.0570 | 37.4200 | 10 |
| `NASA_KSC` | -80.6635 | 28.4638 | 1 |
| `NASA_LaRC` | -76.3869 | 37.1037 | 5 |
| `NCAR` | -105.2428 | 40.0375 | 1622 |
| `NCU_Taiwan` | 121.1875 | 24.9677 | 171 |
| `ND_Marbel_Univ` | 124.8425 | 6.4960 | 70 |
| `NEON-Boulder` | -105.2682 | 40.0079 | 1641 |
| `NEON-CASTNET` | -105.5425 | 40.2786 | 2730 |
| `NEON-CPER` | -104.7442 | 40.8124 | 1655 |
| `NEON-Disney` | -81.4362 | 28.1250 | 19 |
| `NEON-HQ` | -105.2456 | 40.0167 | 1603 |
| `NEON-RailroadValley` | -115.6910 | 38.4970 | 1437 |
| `NEON-SoaprootSaddle` | -119.2811 | 37.0374 | 1360 |
| `NEON17-SJER` | -119.7221 | 37.0904 | 320 |
| `NEON_BARR` | -156.6194 | 71.2824 | 6 |
| `NEON_BONA` | -147.5026 | 65.1540 | 263 |
| `NEON_Bartlett` | -71.2872 | 44.0639 | 273 |
| `NEON_CLBJ` | -97.5700 | 33.4012 | 259 |
| `NEON_CVALLA` | -105.1672 | 40.1606 | 1539 |
| `NEON_DEJU` | -145.7514 | 63.8811 | 529 |
| `NEON_GRSM` | -83.5019 | 35.6890 | 579 |
| `NEON_GUAN` | -66.8687 | 17.9696 | 128 |
| `NEON_GrandJunction` | -108.5355 | 39.1271 | 1470 |
| `NEON_HEAL` | -149.2133 | 63.8757 | 678 |
| `NEON_Harvard` | -72.1727 | 42.5369 | 348 |
| `NEON_HarvardForest` | -72.1899 | 42.5331 | 338 |
| `NEON_HighParkFire` | -105.3356 | 40.6242 | 2483 |
| `NEON_Ivanpah` | -115.3818 | 35.5507 | 796 |
| `NEON_KONZ` | -96.5631 | 39.1008 | 415 |
| `NEON_LENO` | -88.1612 | 31.8539 | 43 |
| `NEON_MLBS` | -80.5248 | 37.3783 | 1170 |
| `NEON_MOAB` | -109.3883 | 38.2483 | 1799 |
| `NEON_NIWO` | -105.5824 | 40.0543 | 3513 |
| `NEON_NOGP` | -100.9154 | 46.7697 | 578 |
| `NEON_OAES` | -99.0588 | 35.4106 | 523 |
| `NEON_ONAQ` | -112.4524 | 40.1776 | 1656 |
| `NEON_ORNL` | -84.2826 | 35.9641 | 344 |
| `NEON_OSBS` | -81.9934 | 29.6893 | 47 |
| `NEON_PUUM` | -155.3172 | 19.5531 | 1685 |
| `NEON_RMNP` | -105.5460 | 40.2759 | 2750 |
| `NEON_SCBI` | -78.1395 | 38.8929 | 354 |
| `NEON_SERC` | -76.5600 | 38.8901 | 10 |
| `NEON_SJER` | -119.7323 | 37.1088 | 368 |
| `NEON_SRER` | -110.8355 | 31.9107 | 983 |
| `NEON_Sterling` | -103.0293 | 40.4619 | 1372 |
| `NEON_TALL` | -87.3933 | 32.9505 | 165 |
| `NEON_TEAK` | -119.0060 | 37.0058 | 2147 |
| `NEON_TOOL` | -149.3705 | 68.6611 | 843 |
| `NEON_UKFS` | -95.1921 | 39.0404 | 321 |
| `NEON_UNDE` | -89.5373 | 46.2339 | 520 |
| `NEON_WOOD` | -99.2414 | 47.1282 | 590 |
| `NEON_WREF` | -121.9519 | 45.8205 | 407 |
| `NEON_YELL` | -110.5391 | 44.9535 | 2116 |
| `NEW_YORK` | -74.0000 | 40.7700 | 10 |
| `NGHIA_DO` | 105.7996 | 21.0478 | 40 |
| `NPL_Teddington` | -0.3445 | 51.4258 | 160 |
| `NPU_Chicago_IL` | -87.7120 | 41.9748 | 200 |
| `NREL-Golden` | -105.1780 | 39.7437 | 1833 |
| `NRL-DC` | -77.0248 | 38.8212 | 25 |
| `NRL_CEOBS_MBAYCAUSA` | -121.8404 | 36.9057 | 21 |
| `NSA_YJP_BOREAS` | -98.2900 | 55.9030 | 290 |
| `NUIST` | 118.7172 | 32.2065 | 62 |
| `NUST_Islamabad` | 72.9893 | 33.6479 | 555 |
| `NW_Chapel_Hill` | -79.0934 | 35.9712 | 175 |
| `NZ-HZB` | 4.0845 | 52.2571 | 37 |
| `Naalehu_Elementary` | -155.5790 | 19.0609 | 196 |
| `Nainital` | 79.4583 | 29.3588 | 1939 |
| `Nairobi` | 36.8653 | -1.3389 | 1650 |
| `Najran_Airport_SDSC` | 44.4115 | 17.6114 | 1221 |
| `Namibe` | 12.1780 | -15.1590 | 11 |
| `Napoli_CeSMA` | 14.3066 | 40.8368 | 50 |
| `Nara` | 135.8280 | 34.6880 | 80 |
| `Narsarsuaq` | -45.4194 | 61.1560 | 75 |
| `Natal` | -35.1995 | -5.8415 | 40 |
| `Nauru` | 166.9159 | -0.5206 | 7 |
| `Ndola` | 28.6583 | -12.9950 | 1270 |
| `Nes_Ziona` | 34.7892 | 31.9225 | 40 |
| `Neumayer3_TROPOS` | -8.2837 | -70.6653 | 65 |
| `New_Delhi` | 77.1751 | 28.6305 | 240 |
| `New_Delhi_IMD` | 77.2216 | 28.5885 | 241 |
| `New_Hampshire_Univ` | -70.9200 | 43.1325 | 30 |
| `New_Haven` | -72.9029 | 41.3011 | 10 |
| `Nez_Perce_Lapwai` | -116.8064 | 46.3806 | 544 |
| `NhaTrang` | 109.2056 | 12.2047 | 20 |
| `Niabrara` | -100.0200 | 42.7648 | 730 |
| `Niamey` | 2.1722 | 13.4814 | 205 |
| `Niassa` | 37.5666 | -12.1551 | 510 |
| `Nicelli_Airport` | 12.3824 | 45.4264 | 13 |
| `Nicosia` | 33.3814 | 35.1406 | 181 |
| `Niigata` | 138.9420 | 37.8460 | 10 |
| `Nimes_Symetrie` | 4.4112 | 43.8083 | 35 |
| `Ningbo` | 121.5469 | 29.8599 | 37 |
| `Nong_Khai` | 102.7167 | 17.8772 | 175 |
| `Norfolk_State_Univ` | -76.2590 | 36.8480 | 20 |
| `North_Pole` | 24.2543 | 88.8033 | 1 |
| `North_Slope` | -148.6665 | 69.6273 | 100 |
| `Noto` | 137.1369 | 37.3344 | 200 |
| `Noumea` | 166.4442 | -22.3019 | 12 |
| `Nouragues` | -52.6801 | 4.0876 | 300 |
| `Ny_Alesund` | 11.8608 | 78.9294 | 46 |
| `Ny_Alesund_AWI` | 11.9230 | 78.9232 | 7 |
| `OBERNAI` | 7.5425 | 48.4428 | 161 |
| `OBS-SSA` | -105.1200 | 53.9850 | 602 |
| `OHP_OBSERVATOIRE` | 5.7100 | 43.9350 | 680 |
| `OK_St_Univ` | -97.9173 | 35.0456 | 331 |
| `OPAL` | -85.9392 | 79.9903 | 5 |
| `ORS_Hermosillo` | -111.1456 | 29.0275 | 154 |
| `ORS_UNAM_ISNP` | -99.2037 | 19.3995 | 2361 |
| `OU_NWC` | -97.4403 | 35.1819 | 380 |
| `OceolaNF` | -82.4428 | 30.2053 | 51 |
| `OkefenokeeNWR` | -82.1286 | 30.7411 | 47 |
| `Okinawa` | 127.7683 | 26.3567 | 46 |
| `Okinawa_Hedo` | 128.2490 | 26.8670 | 60 |
| `Omkoi` | 98.4317 | 17.7983 | 1120 |
| `Onsala_Chalmers` | 11.9189 | 57.3919 | 3 |
| `Oostende` | 2.9250 | 51.2250 | 23 |
| `Ordway-Swisher` | -81.9881 | 29.6980 | 44 |
| `Orizaba` | -97.3242 | 19.1061 | 3246 |
| `Orlean_Bricy` | 1.7611 | 47.9867 | 120 |
| `Ortona` | 14.3850 | 42.3712 | 58 |
| `Osaka` | 135.5906 | 34.6509 | 50 |
| `Osaka-North` | 135.5100 | 34.7740 | 50 |
| `Oslo_MET_Norway` | 10.7210 | 59.9420 | 50 |
| `Ouagadougou` | -1.4872 | 12.4241 | 302 |
| `Ouarzazate` | -6.9129 | 30.9284 | 1136 |
| `Oujda` | -1.8985 | 34.6533 | 620 |
| `Oukaimeden` | -7.8645 | 31.2088 | 2762 |
| `Owens_Lake` | -117.8707 | 36.4878 | 1103 |
| `Oxford` | -1.2560 | 51.7590 | 87 |
| `Oyster` | -75.9332 | 37.2950 | 9 |
| `PCDS_HAZELGREEN_AL` | -86.5569 | 34.8989 | 251 |
| `PEARL` | -86.4169 | 80.0536 | 615 |
| `PKU_PEK` | 116.1840 | 39.5930 | 66 |
| `PLOCAN_Tower` | -15.3851 | 28.0411 | 12 |
| `PNNL` | -119.2788 | 46.3409 | 127 |
| `POLWET_Rzecin` | 16.3096 | 52.7620 | 54 |
| `PRINCE_ALBERT` | -105.7000 | 53.2000 | 425 |
| `PSDA_Chile` | -69.9290 | -24.0903 | 965 |
| `Paardefontein` | 28.3747 | -25.4960 | 1217 |
| `Paddockwood` | -105.5618 | 53.5079 | 481 |
| `Pafos` | 32.4833 | 34.7111 | 10 |
| `Pagosa_Springs` | -107.0503 | 37.2703 | 2316 |
| `Pahia_TROPOS` | 167.7100 | -46.3100 | 10 |
| `Palaiseau` | 2.2150 | 48.7116 | 156 |
| `Palangkaraya` | 113.9462 | -2.2280 | 27 |
| `Palencia` | -4.5157 | 41.9886 | 750 |
| `Palgrunden` | 13.1515 | 58.7553 | 49 |
| `Palma_de_Mallorca` | 2.6251 | 39.5533 | 10 |
| `Panama_BCI` | -79.8500 | 9.1667 | 119 |
| `Panki_Powerplant` | 80.2564 | 26.4788 | 128 |
| `Pantanal` | -56.6218 | -16.3955 | 140 |
| `Pantnagar` | 79.5209 | 29.0463 | 241 |
| `Paposo` | -70.4501 | -25.0072 | 707 |
| `Paracou` | -52.9258 | 5.2669 | 50 |
| `Paranal_CTA` | -70.3248 | -24.7011 | 2154 |
| `Paranal_basecamp` | -70.3870 | -24.6409 | 2380 |
| `Paris` | 2.3555 | 48.8468 | 50 |
| `Park_Brasilia` | -47.9167 | -15.7433 | 1046 |
| `Patapsco_MS` | -76.8472 | 39.3030 | 125 |
| `Payerne` | 6.9420 | 46.8124 | 491 |
| `Penn_State_Univ` | -78.0809 | 40.7421 | 401 |
| `Perth` | 115.8936 | -32.0081 | 14 |
| `Perth-CSIRO_AU` | 115.8853 | -31.9936 | 42 |
| `Peterhof` | 29.8260 | 59.8810 | 58 |
| `Petrolina_SONDA` | -40.3201 | -9.0691 | 381 |
| `Philadelphia` | -75.0047 | 40.0357 | 20 |
| `Pic_du_midi` | 0.1413 | 42.9372 | 2898 |
| `Pickle_Lake` | -90.2175 | 51.4494 | 393 |
| `Pietersburg` | 29.4500 | -23.8833 | 1249 |
| `Pilar_Cordoba` | -63.8826 | -31.6674 | 333 |
| `Pimai` | 102.5642 | 15.1819 | 220 |
| `Pinehurst_Idaho` | -116.2369 | 47.5367 | 680 |
| `Pinnacles_PIAU` | 115.1550 | -30.5836 | 38 |
| `Pioneer_JC` | 103.7545 | 1.3843 | 25 |
| `Pitres` | -3.3261 | 36.9358 | 1246 |
| `Pokhara` | 83.9752 | 28.1866 | 800 |
| `Pontianak` | 109.1909 | 0.0754 | 2 |
| `Poprad-Ganovce` | 20.3220 | 49.0350 | 712 |
| `Porquerolles` | 6.1614 | 43.0014 | 22 |
| `Portglenone_MO` | -6.4570 | 54.8650 | 64 |
| `Porto_Nacional` | -48.4100 | -10.7000 | 210 |
| `Porto_Velho` | -63.9500 | -8.7700 | 110 |
| `Porto_Velho_UNIR` | -63.9400 | -8.8371 | 129 |
| `Possession_Island` | 15.1943 | -27.0104 | 3 |
| `Potchefstroom` | 27.0910 | -26.6900 | 1355 |
| `Potosi_Mine` | -62.8633 | -9.2309 | 124 |
| `Praia` | -23.4840 | 14.9470 | 102 |
| `Pretoria_CSIR-DPSS` | 28.2797 | -25.7566 | 1449 |
| `Pretoria_CSIR-EC` | 28.2784 | -25.7501 | 1403 |
| `Princeton_Univ` | -74.6522 | 40.3503 | 71 |
| `Progress` | 76.3886 | -69.3778 | 32 |
| `Prospect_Hill` | -64.7651 | 32.2993 | 64 |
| `Puerto_Madryn` | -65.0100 | -42.7900 | 15 |
| `Puli` | 120.9669 | 23.9686 | 446 |
| `Pullman` | -117.1917 | 46.7500 | 779 |
| `Pune` | 73.8055 | 18.5373 | 595 |
| `Punta_Arenas_UMAG` | -70.8845 | -53.1354 | 25 |
| `Pusan_NU` | 129.0825 | 35.2354 | 78 |
| `Puspiptek` | 106.6644 | -6.3556 | 58 |
| `QOMS_CAS` | 86.9481 | 28.3650 | 4276 |
| `Qena_SVU` | 32.7470 | 26.1999 | 76 |
| `Qiandaohu` | 119.0526 | 29.5557 | 133 |
| `Quarzazate` | -6.9090 | 30.9390 | 1150 |
| `Quito_USFQ` | -78.4356 | -0.1962 | 2414 |
| `REIMS_GSMA` | 4.0670 | 49.2432 | 133 |
| `REUNION_ST_DENIS` | 55.4847 | -20.9014 | 93 |
| `ROCX2025` | -77.5044 | 43.1431 | 45 |
| `Raciborz` | 18.1917 | 50.0831 | 230 |
| `Rafha_Airport_SDSC` | 43.4934 | 29.6219 | 459 |
| `Ragged_Point` | -59.4320 | 13.1650 | 40 |
| `Ragged_Point_2` | -59.4320 | 13.1650 | 40 |
| `Railroad_NSPO` | -115.6920 | 38.5047 | 1438 |
| `Railroad_Valley` | -115.6910 | 38.4970 | 1437 |
| `Railroad_Valley2` | -115.6910 | 38.4970 | 1437 |
| `Rambouillet_ACROSS` | 1.7044 | 48.6866 | 169 |
| `Rame_Head` | -4.2198 | 50.3171 | 105 |
| `Ras_El_Ain` | -7.5994 | 31.6703 | 570 |
| `RdP-EsNM` | -57.8959 | -34.8180 | 9 |
| `Realtor` | 5.3838 | 43.4856 | 125 |
| `Red_Bluff` | -122.2500 | 40.1500 | 102 |
| `Red_Mountain_Pass` | -107.7109 | 37.9074 | 3376 |
| `Red_River_Delta` | 106.1277 | 20.7285 | 4 |
| `Repressa_Samuel` | -63.4593 | -8.7552 | 100 |
| `Resolute_Bay` | -94.9694 | 74.7051 | 35 |
| `Rexburg_Idaho` | -111.7830 | 43.8201 | 1501 |
| `Reykjavik` | -21.9037 | 64.1278 | 51 |
| `Rhyl_MO` | -3.5086 | 53.2593 | 77 |
| `Richland` | -119.2800 | 46.3400 | 123 |
| `Rimrock` | -116.9917 | 46.4875 | 824 |
| `Rio_Branco` | -67.8693 | -9.9575 | 212 |
| `Rio_Piedras` | -66.0515 | 18.4018 | 30 |
| `Rio_de_Janeiro_UFRJ` | -43.2338 | -22.8573 | 21 |
| `Riverside_Park` | -77.0667 | 38.7167 | 16 |
| `Riyadh_Airport_SDSC` | 46.7217 | 24.9258 | 641 |
| `Robert_Poole_MS` | -76.6375 | 39.3304 | 66 |
| `Rochester` | -77.5864 | 43.2337 | 107 |
| `Rockville` | -77.1296 | 39.0561 | 111 |
| `Rogers_Dry_Lake` | -117.8850 | 34.9256 | 715 |
| `Rome_ESA_ESRIN` | 12.6718 | 41.8267 | 240 |
| `Rome_La_Sapienza` | 12.5158 | 41.9017 | 75 |
| `Rome_Tor_Vergata` | 12.6473 | 41.8396 | 130 |
| `Roosevelt_HS` | -76.8683 | 38.9944 | 60 |
| `Roosevelt_Roads` | -65.5995 | 18.2123 | 10 |
| `Roque_Muchachos` | -17.8939 | 28.7639 | 2396 |
| `Rossfeld` | 7.6247 | 48.3351 | 167 |
| `RotterdamSlufter_NL` | 3.9998 | 51.9335 | 1 |
| `Rottnest_Island` | 115.5017 | -32.0001 | 11 |
| `Rottnest_WA_Aus` | 115.4544 | -32.0239 | 39 |
| `SACOL` | 104.1371 | 35.9460 | 1966 |
| `SAGRES` | -8.8735 | 37.0477 | 26 |
| `SANTA_CRUZ` | -63.1777 | -17.8021 | 442 |
| `SANTA_CRUZ_UTEPSA` | -63.2010 | -17.7673 | 432 |
| `SBRS` | 130.9824 | -12.3619 | 12 |
| `SDSU_IPLab` | -96.7861 | 44.3148 | 518 |
| `SDU1` | -67.6014 | -20.0729 | 3664 |
| `SDU2` | -67.5862 | -19.9829 | 3663 |
| `SDU2018` | -67.8695 | -20.0318 | 3671 |
| `SDU3` | -67.5106 | -20.1021 | 3664 |
| `SDU4` | -67.6791 | -20.1227 | 3665 |
| `SDU5` | -66.9827 | -20.2795 | 3678 |
| `SDU6` | -67.5729 | -20.1535 | 3664 |
| `SEARCH-Centreville` | -87.2497 | 32.9029 | 126 |
| `SEARCH-Centreville2` | -87.2497 | 32.9029 | 126 |
| `SEARCH-OLF` | -87.3753 | 30.5500 | 44 |
| `SEARCH-Yorkville` | -85.0456 | 33.9283 | 394 |
| `SEDE_BOKER` | 34.7822 | 30.8550 | 480 |
| `SEGC_Lope_Gabon` | 11.6008 | -0.2016 | 280 |
| `SERC` | -76.5558 | 38.8889 | 36 |
| `SEU_Austin_TX` | -97.7544 | 30.2284 | 205 |
| `SKUKUZA_AEROPORT` | 31.5930 | -24.9690 | 293 |
| `SMART` | 55.6121 | 24.2493 | 250 |
| `SMART_POL` | 55.6121 | 24.2493 | 250 |
| `SMEX` | -93.6640 | 41.9360 | 316 |
| `SMHI` | 16.1500 | 58.5800 | 33 |
| `SONET_Harbin` | 126.6140 | 45.7050 | 188 |
| `SONET_Hefei` | 117.1622 | 31.9047 | 36 |
| `SONET_Nanjing` | 118.9570 | 32.1150 | 52 |
| `SONET_Shanghai` | 121.4810 | 31.2840 | 24 |
| `SONET_Xingtai` | 114.3600 | 37.1820 | 185 |
| `SONET_Zhoushan` | 122.1880 | 29.9940 | 29 |
| `SP-EACH` | -46.4997 | -23.4816 | 754 |
| `SP_Bayboro` | -82.6330 | 27.7615 | 5 |
| `SRMIST_CHENNAI` | 80.0464 | 12.8211 | 57 |
| `SSA_YJP_BOREAS` | -104.6500 | 53.6750 | 490 |
| `SS_OJP_BOREAS` | -104.6900 | 53.9160 | 500 |
| `SUNY_Rockland` | -74.0855 | 41.1347 | 196 |
| `Saada` | -8.1558 | 31.6258 | 420 |
| `Sable_Island` | -60.0100 | 43.9330 | 3 |
| `Saclay` | 2.1667 | 48.7333 | 160 |
| `Sacramento_CARB` | -121.4931 | 38.5684 | 15 |
| `Sacramento_River` | -121.8876 | 38.0495 | 3 |
| `Saih_Salam` | 55.3128 | 24.8295 | 84 |
| `Saint_Mandrier` | 5.9442 | 43.0669 | 44 |
| `Sakeji_School` | 24.3120 | -11.2330 | 1406 |
| `Salon_de_Provence` | 5.1203 | 43.6056 | 60 |
| `Salton_Sea` | -115.8559 | 33.1692 | -32 |
| `San_Cristobal_USFQ` | -89.6088 | -0.8954 | 22 |
| `San_Giuliano` | 9.5192 | 42.2856 | 55 |
| `San_Luis_Obispo` | -120.6411 | 35.2352 | 52 |
| `San_Marco_Platform` | 40.2147 | -2.9417 | 20 |
| `San_Nicolas` | -119.4870 | 33.2569 | 133 |
| `San_Nicolas_Island` | -119.5223 | 33.2799 | 8 |
| `San_Nicolas_Vandal` | -119.5367 | 33.2622 | 194 |
| `San_Pietro_Capo` | 11.6200 | 44.6500 | 11 |
| `Sandia_NM_PSEL` | -106.5401 | 35.0546 | 1662 |
| `Sandy_Hook` | -73.9933 | 40.4481 | 4 |
| `Santa_Cruz_Tenerife` | -16.2474 | 28.4725 | 52 |
| `Santa_Monica_Colg` | -118.4711 | 34.0168 | 55 |
| `Santa_Rosa` | -85.6159 | 10.8415 | 320 |
| `Santarem` | -54.7060 | -2.4286 | 25 |
| `Santarem_SONDA` | -54.5350 | -2.6836 | 76 |
| `Santiago` | -70.7170 | -33.4896 | 510 |
| `Santiago_Beauchef` | -70.6617 | -33.4572 | 560 |
| `Santiago_Beauchef_2` | -70.6617 | -33.4572 | 560 |
| `Santo_Pekoa` | 167.2190 | -15.5080 | 50 |
| `Sao_Martinho_SONDA` | -53.8234 | -29.4433 | 489 |
| `Sao_Paulo` | -46.7350 | -23.5615 | 786 |
| `Sao_Tome` | 6.7110 | 0.3747 | 27 |
| `Saturn_Island` | -123.1282 | 48.7753 | 193 |
| `Section-7_Platform` | 29.4466 | 44.5458 | 30 |
| `Seguin_Texas_USA` | -97.9347 | 29.6068 | 160 |
| `Selegua_BSRN` | -91.9902 | 15.7839 | 610 |
| `Senanga` | 23.2933 | -16.1089 | 1025 |
| `Seoul_SNU` | 126.9511 | 37.4581 | 116 |
| `Sesheke` | 24.3039 | -17.4808 | 951 |
| `Sevastopol` | 33.5173 | 44.6158 | 80 |
| `Sevilleta` | -106.8850 | 34.3547 | 1477 |
| `Seysses` | 1.2597 | 43.5033 | 179 |
| `Shagaya_Park` | 47.0605 | 29.2091 | 242 |
| `Shanghi_Met` | 121.5485 | 31.2214 | 5 |
| `Shanghi_Minhang` | 121.3973 | 31.1304 | 49 |
| `Shelton` | -98.7603 | 40.7501 | 616 |
| `Shijiazhuang-CHEY` | 114.5500 | 38.0000 | 74 |
| `Shijiazhuang-SZF` | 114.4583 | 38.0167 | 71 |
| `Shirahama` | 135.3569 | 33.6934 | 10 |
| `Shizafon` | 35.0090 | 30.1125 | 339 |
| `Shouxian` | 116.7819 | 32.5584 | 23 |
| `Sigma_Space_Corp` | -76.8365 | 38.9530 | 45 |
| `Silpakorn_Univ` | 100.0412 | 13.8193 | 72 |
| `Simonstown_IMT` | 18.4457 | -34.1927 | 27 |
| `Singapore` | 103.7804 | 1.2977 | 30 |
| `Sinhgad` | 73.7500 | 18.3667 | 1189 |
| `Sioux_Falls` | -96.6260 | 43.7365 | 505 |
| `Sioux_Falls_X` | -96.6260 | 43.7363 | 500 |
| `Sir_Bu_Nuair` | 54.2313 | 25.2178 | 10 |
| `Sirmione_Museo_GC` | 10.6058 | 45.5003 | 86 |
| `Skopje_Macedonia` | 21.4280 | 42.0100 | 279 |
| `Skukuza` | 31.5875 | -24.9917 | 265 |
| `Smith_Island_CBF` | -76.0238 | 37.9692 | 12 |
| `Socheongcho` | 124.7380 | 37.4231 | 28 |
| `Sodankyla` | 26.6296 | 67.3666 | 184 |
| `Sofia_IEBAS` | 23.3868 | 42.6539 | 631 |
| `Solar_Village` | 46.3973 | 24.9069 | 764 |
| `Solwezi` | 26.3633 | -12.1707 | 1390 |
| `Son_La` | 103.9052 | 21.3322 | 681 |
| `Songkhla_Met_Sta` | 100.6046 | 7.1844 | 15 |
| `Sopot` | 18.5647 | 54.4508 | 11 |
| `Sorong` | 131.2677 | -0.8746 | 127 |
| `South_DeKalb_GA` | -84.2744 | 33.6892 | 206 |
| `South_Greenbay` | -87.9512 | 44.5963 | 176 |
| `South_Pole_Obs_NOAA` | 70.3000 | -90.0000 | 2835 |
| `Southeast_MS` | -76.5306 | 39.2847 | 19 |
| `Soverato_IMAA` | 16.5453 | 38.6894 | 40 |
| `SpacePark_Leicester` | -1.1299 | 52.6556 | 68 |
| `Spokane` | -117.5339 | 47.6197 | 720 |
| `Spoon_Butte` | -104.4425 | 42.5962 | 1513 |
| `Sra_Kaeo` | 102.5043 | 13.6889 | 68 |
| `St_Helena` | -5.6673 | -15.9424 | 434 |
| `St_John_Island` | -64.7300 | 18.3200 | 38 |
| `St_Louis_University` | -90.2316 | 38.6363 | 159 |
| `St_Louis_WashU` | -90.3011 | 38.6483 | 164 |
| `St_Timothys_Lane` | -76.7286 | 39.2727 | 142 |
| `SteamboatSpring` | -106.8071 | 40.4049 | 2120 |
| `Steamboat_Springs` | -106.8170 | 40.4638 | 2070 |
| `Stennis` | -89.6167 | 30.3680 | 20 |
| `Sterling` | -77.4667 | 38.9833 | 85 |
| `Sterzing_Airfield` | 11.4393 | 46.8851 | 948 |
| `Stony_Plain` | -114.1086 | 53.5478 | 765 |
| `Stornoway_MO` | -6.1821 | 58.2116 | 82 |
| `Strzyzow` | 21.8613 | 49.8786 | 450 |
| `Sua_Pan` | 26.0667 | -20.5333 | 900 |
| `Suertes` | -3.6058 | 40.3716 | 639 |
| `Suffield` | -111.1308 | 50.2816 | 762 |
| `Sugarcone` | -76.6858 | 39.3847 | 97 |
| `Surinam` | -55.2000 | 5.8000 | 12 |
| `Swakopmund` | 14.5640 | -22.6578 | 49 |
| `T0_MAX_MEX` | -99.1485 | 19.4899 | 2257 |
| `T1_MAX_MEX` | -98.9819 | 19.7031 | 2272 |
| `T2_MAX_MEX` | -98.9088 | 20.0102 | 2542 |
| `TABLE_MOUNTAIN_CA` | -117.6800 | 34.3800 | 2200 |
| `TASA_Taiwan` | 121.0011 | 24.7839 | 99 |
| `TGF_Tsukuba` | 140.0960 | 36.1139 | 25 |
| `THALA` | 8.6833 | 35.5500 | 1091 |
| `TUBITAK_UZAY_Ankara` | 32.7780 | 39.8910 | 924 |
| `Tabernas_PSA-DLR` | -2.3582 | 37.0908 | 500 |
| `Table_Mountain` | -105.2370 | 40.1250 | 1689 |
| `Tahir` | 100.1967 | 5.4110 | 37 |
| `Tahiti` | -149.6063 | -17.5769 | 98 |
| `Tahiti_MF` | -149.6145 | -17.5554 | 4 |
| `Tahoe_City` | -120.1350 | 39.1733 | 1899 |
| `Tai_Ping` | 114.3620 | 10.3755 | 4 |
| `Taichung` | 120.4913 | 24.1062 | 10 |
| `Taihu` | 120.2153 | 31.4210 | 20 |
| `Taipei_CWB` | 121.5384 | 25.0147 | 26 |
| `TallTimbers` | -84.2389 | 30.6642 | 63 |
| `Tallahassee` | -84.2984 | 30.4455 | 56 |
| `Talmudical_Academy` | -76.7462 | 39.3694 | 145 |
| `Tamanrasset_INM` | 5.5300 | 22.7900 | 1377 |
| `Tamanrasset_TMP` | 5.5300 | 22.7900 | 1377 |
| `Tamihua` | -97.4424 | 21.2607 | 10 |
| `Tampico_MAX_MEX` | -97.8642 | 22.2783 | 38 |
| `Tarbes` | 0.0833 | 43.2500 | 292 |
| `Tarbes_Etal` | 0.0493 | 43.2240 | 332 |
| `Taylor_Ranch_TWRS` | -114.8500 | 45.1035 | 1159 |
| `Technion_Haifa_IL` | 35.0249 | 32.7759 | 230 |
| `Teide` | -16.6390 | 28.2700 | 3555 |
| `Tel-Aviv_University` | 34.8062 | 32.1129 | 76 |
| `Teles_Peres` | -56.0200 | -9.6679 | 250 |
| `Temuco-UFRO_CEFOP` | -72.6155 | -38.7458 | 119 |
| `Tenerife` | -16.6333 | 28.0333 | 52 |
| `Tenosique` | -91.4256 | 17.4875 | 20 |
| `The_Hague` | 4.3268 | 52.1105 | 18 |
| `The_Mall` | -77.0309 | 38.8895 | 6 |
| `Thessaloniki` | 22.9600 | 40.6300 | 60 |
| `Thimphu` | 89.6391 | 27.4726 | 2314 |
| `Thompson` | -97.8500 | 55.8000 | 218 |
| `Thompson_Farm` | -70.9483 | 43.1088 | 26 |
| `Thornton_C-power` | 2.9553 | 51.5325 | 30 |
| `Thule` | -68.7690 | 76.5161 | 225 |
| `Tiksi` | 128.9214 | 71.5869 | 17 |
| `Timisoara` | 21.2274 | 45.7463 | 122 |
| `Tinga_Tingana` | 139.9909 | -28.9758 | 38 |
| `Tinian` | 145.6276 | 15.0740 | 18 |
| `Tizi_Ouzou` | 4.0558 | 36.6986 | 133 |
| `Tombstone` | -110.0500 | 31.7420 | 1408 |
| `Tomsk` | 85.0481 | 56.4754 | 174 |
| `Tomsk_22` | 84.0740 | 56.4170 | 80 |
| `Tonopah_Airport` | -117.0905 | 38.0504 | 1638 |
| `Toravere` | 26.4668 | 58.2649 | 85 |
| `Toronto` | -79.4700 | 43.7900 | 186 |
| `Toulon` | 6.0094 | 43.1356 | 50 |
| `Toulouse` | 1.3739 | 43.5747 | 150 |
| `Toulouse2` | 1.4764 | 43.5619 | 150 |
| `Toulouse_MF` | 1.3743 | 43.5726 | 160 |
| `Toyama` | 137.1870 | 36.6990 | 30 |
| `Trelew` | -65.3086 | -43.2498 | 15 |
| `Tremiti` | 15.4901 | 42.1180 | 40 |
| `Tres_Olivos` | -3.6885 | 40.4991 | 721 |
| `Trinidad_Head` | -124.1510 | 41.0539 | 105 |
| `Trivandrum` | 76.8667 | 8.5333 | 4 |
| `Tromelin` | 54.5173 | -15.8892 | 7 |
| `Troodos_CAO` | 32.8655 | 34.9431 | 1820 |
| `Tsumkwe` | 20.4425 | -19.6167 | 1154 |
| `Tucson` | -110.9530 | 32.2330 | 779 |
| `Tucuman` | -65.2067 | -26.7872 | 481 |
| `Tucuman_UNT` | -65.2269 | -26.8432 | 429 |
| `Tudor_Hill` | -64.8790 | 32.2640 | 51 |
| `Tukurui` | -49.6833 | -3.7167 | 100 |
| `Tumbarumba` | 147.9499 | -35.7083 | 776 |
| `Tunis_Carthage` | 10.1998 | 36.8387 | 10 |
| `Turlock_CA_USA` | -120.8554 | 37.5231 | 59 |
| `Tuxtla_Gutierrez` | -93.1522 | 16.7547 | 590 |
| `Tuz_Golu` | 33.3361 | 38.7494 | 907 |
| `Tuz_Golu_2` | 33.4490 | 38.8370 | 917 |
| `Tuz_Golu_3` | 33.4647 | 38.7925 | 906 |
| `UACJ_UNAM_ORS` | -106.4317 | 31.7433 | 1127 |
| `UAHuntsville` | -86.6447 | 34.7253 | 223 |
| `UCLA` | -118.4428 | 34.0696 | 131 |
| `UCR_Santa_Cruz` | -85.5952 | 10.2836 | 43 |
| `UCSB` | -119.8454 | 34.4154 | 33 |
| `UEM_Maputo` | 32.5988 | -25.9497 | 59 |
| `UH_Aldine` | -95.3261 | 29.9011 | 20 |
| `UH_Coastal_Center` | -95.0425 | 29.3883 | 5 |
| `UH_Liberty` | -94.7630 | 30.0969 | 20 |
| `UH_Sugarland` | -95.6520 | 29.5742 | 22 |
| `UMBC` | -76.7094 | 39.2546 | 79 |
| `UNC-Bogota` | -74.0808 | 4.6369 | 2594 |
| `UNC-Gaitan` | -72.3518 | 4.3107 | 192 |
| `UNC-Palmira` | -76.3076 | 3.5123 | 1065 |
| `UNC-Wilmington` | -77.8752 | 34.2284 | 18 |
| `UPC-GEAB-Valledupar` | -73.3293 | 9.5596 | 157 |
| `UPRM_Lidar_Lab` | -67.1401 | 18.2101 | 32 |
| `USC_SEAPRISM` | -118.1178 | 33.5637 | 31 |
| `USC_SEAPRISM_2` | -118.1178 | 33.5637 | 31 |
| `USDA` | -76.8800 | 39.0300 | 50 |
| `USDA-BARC` | -76.9322 | 39.0313 | 46 |
| `USDA-Howard` | -76.8775 | 39.0542 | 53 |
| `USDA_ALARC` | -111.9734 | 33.0775 | 377 |
| `USGS_Flagstaff_ROLO` | -111.6344 | 35.2148 | 2180 |
| `USM_Penang` | 100.3023 | 5.3584 | 51 |
| `UTRGV_Edinburg` | -98.1713 | 26.3069 | 30 |
| `UTSA_Downtown` | -98.5025 | 29.4229 | 222 |
| `U_of_Wisconsin_SSEC` | -89.4114 | 43.0725 | 330 |
| `Uberlandia` | -48.2833 | -18.9000 | 864 |
| `Ubon_Ratchathani` | 104.8710 | 15.2455 | 120 |
| `UdeConcepcion-CEFOP` | -73.0253 | -36.8428 | 170 |
| `Ukiah` | -118.9189 | 45.1336 | 1028 |
| `Ulaangom` | 92.0782 | 49.9730 | 944 |
| `Umm_Al_Quwain` | 55.6583 | 25.5333 | 20 |
| `Union_Glacier` | -82.9131 | -79.7679 | 742 |
| `Univ_Milano-Bicocca` | 9.2118 | 45.5109 | 137 |
| `Univ_of_Auckland` | 174.7681 | -36.8526 | 100 |
| `Univ_of_Houston` | -95.3416 | 29.7177 | 65 |
| `Univ_of_Lethbridge` | -112.8690 | 49.6817 | 904 |
| `Univ_of_Nevada-Reno` | -119.8140 | 39.5409 | 1410 |
| `University_of_Nizwa` | 57.6741 | 22.9101 | 564 |
| `Upington` | 21.1560 | -28.3790 | 865 |
| `Upper_Buffalo` | -93.2030 | 35.8258 | 722 |
| `Ussuriysk` | 132.1635 | 43.7004 | 280 |
| `Utsteinen` | 23.3333 | -71.9500 | 1396 |
| `VCURRC_CharlesCity` | -77.2057 | 37.3262 | 25 |
| `Valladolid` | -4.7058 | 41.6636 | 705 |
| `Valladolid_Sci` | -4.7148 | 41.6562 | 701 |
| `Vechernaya_Hill` | 46.1580 | -67.6600 | 80 |
| `Venise` | 12.5083 | 45.3139 | 10 |
| `Veracruz_MAX_MEX` | -96.1867 | 19.1444 | 10 |
| `Victoria_JC` | 103.9194 | 1.3069 | 25 |
| `Vienna_BOKU` | 16.3316 | 48.2379 | 266 |
| `Vienna_UNIVIE` | 16.3558 | 48.2217 | 225 |
| `Vientiane` | 102.5696 | 17.9923 | 170 |
| `Villefranche` | 7.3289 | 43.6839 | 130 |
| `Vilnius` | 25.3257 | 54.7236 | 161 |
| `Vinon` | 5.7587 | 43.7092 | 304 |
| `VirginiaTech` | -80.4247 | 37.2308 | 690 |
| `Vishkhapatnam` | 83.3269 | 17.7239 | 30 |
| `WC_Whittier_CA` | -118.0299 | 33.9678 | 130 |
| `WFF_X-75_Sci_Obs` | -75.4775 | 37.8439 | 10 |
| `Walker_Branch` | -84.2875 | 35.9583 | 365 |
| `Wallops` | -75.4720 | 37.9329 | 37 |
| `Wallops_ACHIEVE` | -75.4710 | 37.9335 | 14 |
| `Walvis_Bay_airport` | 14.6400 | -22.9800 | 82 |
| `Wangdolcho_Station` | 129.7425 | 36.6858 | 30 |
| `Warsaw_UW` | 20.9826 | 52.2109 | 117 |
| `Waskesiu` | -106.0696 | 53.9144 | 569 |
| `Waters_Art_Gallery` | -76.6167 | 39.3000 | 38 |
| `Watnall_MO` | -1.2510 | 53.0057 | 120 |
| `WaveCIS_Site_CSI_6` | -90.4833 | 28.8667 | 34 |
| `Weevil` | -91.8130 | 33.5926 | 76 |
| `Weizmann_Institute` | 34.8105 | 31.9072 | 73 |
| `Welgegund` | 26.9392 | -26.5694 | 1480 |
| `Weybourne` | 1.1219 | 52.9500 | 15 |
| `White_Salmon` | -121.5125 | 45.7667 | 500 |
| `White_Sands` | -106.3510 | 32.9190 | 1197 |
| `White_Sands_HELSTF` | -106.3381 | 32.6349 | 1207 |
| `Windhoek-NUST` | 17.0730 | -22.5659 | 1676 |
| `Windpoort` | 15.4828 | -19.3656 | 1206 |
| `Windsor_B` | -83.0830 | 42.2830 | 200 |
| `Windsor_Corp_Park` | -76.7545 | 39.3265 | 157 |
| `Windsor_M` | -82.8700 | 42.1700 | 190 |
| `Wisconsin` | -89.6537 | 46.0519 | 505 |
| `Wits_University` | 28.0290 | -26.1924 | 1775 |
| `Worthington_ES` | -76.7930 | 39.2445 | 160 |
| `Wroclaw_UWR` | 17.0893 | 51.1057 | 116 |
| `Wytham_Woods` | -1.3325 | 51.7703 | 160 |
| `Xanthi` | 24.9189 | 41.1468 | 54 |
| `Xavier_Univ_LA` | -90.1074 | 29.9643 | 10 |
| `XiangHe` | 116.9615 | 39.7536 | 36 |
| `Xinglong` | 117.5783 | 40.3964 | 899 |
| `Xitun` | 120.6169 | 24.1622 | 91 |
| `XuZhou-CUMT` | 117.1417 | 34.2167 | 60 |
| `YUMA_SL` | -114.5828 | 32.6441 | 63 |
| `Yakutsk` | 129.3667 | 61.6617 | 118 |
| `Yale_Coastal` | -72.7312 | 41.2583 | 0 |
| `Yanqihu` | 116.6744 | 40.4083 | 100 |
| `Yaqui` | -109.9120 | 27.2808 | 40 |
| `Yekaterinburg` | 59.5450 | 57.0383 | 300 |
| `Yellowknife_Aurora` | -114.3762 | 62.4513 | 221 |
| `Yen_Bai` | 104.8689 | 21.7050 | 53 |
| `Yeomsan-Myeon` | 126.3030 | 35.2367 | 20 |
| `Yerba_Loca` | -70.2965 | -33.3302 | 2715 |
| `Yevpatoria` | 33.1422 | 45.2147 | 6 |
| `Yonsei_University` | 126.9348 | 37.5644 | 97 |
| `Yufa_PEK` | 116.1840 | 39.3090 | 20 |
| `Yulin` | 109.7167 | 38.2833 | 1080 |
| `Yuma` | -114.5828 | 32.6441 | 63 |
| `Yushan` | 120.9592 | 23.4874 | 3812 |
| `Zakum_Field` | 53.6132 | 24.8353 | 38 |
| `Zambezi` | 23.1072 | -13.5332 | 1073 |
| `Zaragoza` | -0.8823 | 41.6334 | 250 |
| `Zeebrugge-MOW1` | 3.1200 | 51.3620 | 15 |
| `Zhangye` | 100.2756 | 39.0789 | 1461 |
| `Zhengzhou` | 113.8031 | 34.7992 | 90 |
| `Zhongshan` | 113.3833 | 22.5158 | 39 |
| `Zhongshan_Univ` | 113.3900 | 23.0600 | 27 |
| `Zinder_Airport` | 8.9902 | 13.7767 | 456 |
| `Zinder_DMN` | 8.9841 | 13.7754 | 460 |
| `Zouerate-Fennec` | -12.4833 | 22.7500 | 343 |
| `Zugspitze_KIT` | 10.9860 | 47.4210 | 2961 |
| `Zvenigorod` | 36.7750 | 55.6950 | 200 |
