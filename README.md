# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-30): 37 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 6.0 | [50 km WNW of San Antonio de los Cobres, Argentina](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9d2) | 2026-12-30 13:08 | 187 km |
| 2 | 5.1 | [88 km S of Lata, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9ay) | 2026-12-30 04:22 | 10 km |
| 3 | 5.1 | [13 km SSE of Aomori, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9ah) | 2026-12-30 02:14 | 10 km |
| 4 | 5.0 | [West Chile Rise](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9an) | 2026-12-30 03:48 | 10 km |
| 5 | 5.0 | [103 km W of Lata, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u983) | 2026-12-29 17:01 | 77 km |
| 6 | 4.9 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u99t) | 2026-12-29 23:12 | 10 km |
| 7 | 4.6 | [28 km S of Palaióchora, Greece](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9df) | 2026-12-30 15:26 | 53 km |
| 8 | 4.6 | [11 km N of Cortes, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9d9) | 2026-12-30 14:11 | 78 km |
| 9 | 4.5 | [Bonin Islands, Japan region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u984) | 2026-12-29 16:59 | 20 km |
| 10 | 4.4 | [248 km NW of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u99p) | 2026-12-29 22:40 | 73 km |

[Full report](data/2026/12/2026-12-30.md)
