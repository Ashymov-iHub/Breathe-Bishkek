# Breathe Bishkek

Bishkek is one of the most polluted cities in the world during
the winter heating season. Public sensors show current values,
but there is no open, structured record of how air quality moves
together with weather over time.

This repository collects that record.

## What it does

A GitHub Action is scheduled every 3 hours. In practice GitHub runs only part of the
scheduled jobs, so the file gets about 2–4 rows per day. Each run appends one row to
`data/bishkek_air.csv`.

| Column | Meaning |
|---|---|
| `time` | Hour of the model value (Asia/Bishkek) |
| `collected_at` | When the script ran |
| `model_pm2_5`, `model_pm10`, `model_co` | Open-Meteo (CAMS) model values, µg/m³ |
| `sensor_count` | Number of sensor.community sensors that reported |
| `sensor_pm2_5_median`, `_min`, `_max`, `sensor_pm10_median` | Latest readings across those sensors, µg/m³ |
| `sensor_raw` | Latest PM2.5 reading per sensor ID |
| `temp`, `humidity`, `wind`, `pressure` | Model weather: °C, %, km/h, hPa |

## Data sources

- [Open-Meteo](https://open-meteo.com): modelled air quality (CAMS) and weather. These are model values, not measurements.
- [sensor.community](https://sensor.community): low-cost SDS011 sensors run by volunteers. Not calibrated against a reference monitor.

`bishkek_history.csv` holds hourly Open-Meteo values from 2022-01-01; PM values start on 2022-08-04.

## Status

Collecting since 27 August 2026; sensors added on 8 September 2026.

---

Built by Ibrahim, Bishkek.

## Preliminary findings (Jan–Oct 2026)

Hourly PM2.5 from 3–5 community SDS011 sensors (sensor.community) in central and eastern Bishkek
was compared with the Open-Meteo/CAMS model for the city centre on matched hours
(network = median of at least 3 sensors).

- **Heating season (Jan–Mar):** the sensor network median is 1.6–2.1x the model
  (40.9 vs 19.5 µg/m³ in January). For hours with model RH < 80% (to limit SDS011 humidity bias)
  the ratio is 1.4x; for RH >= 80% it is 2.3x.
- **Apr–Sep:** the network median is 3–5 µg/m³ vs 8–10 for the model (ratio 0.3–0.7x), a gap of the
  same order as the sensors' stated measurement error.
- Individual sensors disagree strongly (January monthly medians range from 22 to 87 µg/m³).
  One sensor shows uncorroborated spikes up to ~500 µg/m³; the >=3-sensor median rule suppresses them.

**Limitations:** sensors are not calibrated against a reference monitor; the network is concentrated
on the eastern side of the city; a model grid cell is not a point measurement; humidity bias
is not removed, only stratified.

![Network vs model](docs/fig_network_vs_model.png)

## Pre-registered check (written 28 Oct 2026, before any November data)

If the Jan–Mar 2026 finding holds, the sensor-network / model ratio of monthly median PM2.5
for November 2026 will be at least 1.4, using the same method (median of at least 3 sensors,
matched hours, Open-Meteo/CAMS at 42.8746, 74.5698).
If the ratio is below 1.4, I will report that the winter gap did not replicate.

## Winter 2026–27 log

**October 2026** (same method: median of at least 3 sensors vs Open-Meteo/CAMS, matched hours)

- The weekly sensor/model ratio rose from 0.7 (week to 4 Oct, mean temperature 18 °C)
  to 1.4–1.7 (5–25 Oct) and 2.7 (26–28 Oct, mean temperature about 5 °C).
- At wind speeds below 1 m/s the network median was 26.5 µg/m³ vs 13.2 for the model (2.0x);
  at 2 m/s and above the two were similar. Calm hours are also mostly night hours,
  so the effects of wind, time of day and temperature are not yet separated.
- After 15 Oct the daily profile shows a night peak (about 45–50 µg/m³, 20:00–02:00)
  and an afternoon minimum (about 7 µg/m³).
- The daily mean exceeded the WHO 24-hour guideline (15 µg/m³) on 18 of 28 days.
  The highest daily mean was 61.6 µg/m³ on 28 October.

![October 2026](docs/fig_october.png)

**November 2026: result of the pre-registered check**

- Network median 24.4 µg/m³ vs model median 14.1 µg/m³
  over 720 matched hours: ratio 1.74 (threshold 1.4).
  The pre-registered prediction held.
- Weekly ratios ranged from 1.3 (16–22 Nov) to 2.3 (2–8 Nov).
- For hours with model RH < 80%, the ratio was 1.67.
- The daily mean exceeded the WHO 24-hour guideline (15 µg/m³) on 25 of 30 days.
- The highest daily mean was 103.7 µg/m³ on 15 November. All five sensors reported
  for all 24 hours that day, and even the lowest one (36.2 µg/m³) was above
  the November network median.
