# Soil moisture and C-band SAR backscatter, Anand district, Gujarat, India, 2022-2023

Data for: Naitik Thakor, Rucha Dave, Rutu Parekh, "Reliability of soil moisture prediction intervals from EOS-04 and Sentinel-1 SAR with a wireless sensor network in a rural area".

## soil_moisture_sar_matched.csv
One row per sensor, grid point and acquisition date (4930 rows: 2900 EOS-04, 2030 Sentinel-1). 145 points in 29 field clusters.

| Column | Meaning |
|---|---|
| sensor | EOS-04 (20 dates) or Sentinel-1 (14 dates) |
| date | Acquisition date, YYYY-MM-DD |
| point_id | Grid point: cluster number and letter A-E |
| lat, lon | Coordinates in decimal degrees, rounded to 0.01 degree (about 1 km) to protect field locations; use field_cluster to group points |
| backscatter_copol_dB | HH (EOS-04) or VV (Sentinel-1), sigma nought in dB |
| backscatter_crosspol_dB | HV (EOS-04) or VH (Sentinel-1), sigma nought in dB |
| soil_moisture_volpct | Surface soil moisture at 0-5 cm, vol% |
| crop_as_recorded | Crop name as written in the field; spellings not corrected |
| field_cluster | Cluster number, 1-29 |
| NDVI | Median Sentinel-2 NDVI around the date |
| ndvi_window_days | Half-width of the NDVI window used, in days |

## chirps_daily_rainfall.csv
Daily CHIRPS rainfall in mm at each point, 2022-05-01 to 2023-07-31.

## Notes
- Values are unfiltered. The paper removes readings of exactly 50.0 vol% (apparent probe limit) and above 60 vol% (recording errors: 283 and 605), and rows with missing values.
- Where the two satellites passed within two days of each other, most soil readings are shared, so some readings are up to two days from the overpass.
- NDVI is derived from Copernicus Sentinel-2 data and rainfall from CHIRPS.
