# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-19): 43 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.7 | [252 km SE of Masohi, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u78j) | 2026-12-19 06:03 | 10 km |
| 2 | 5.6 | [244 km N of Saipan, Northern Mariana Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u76p) | 2026-12-18 22:28 | 113 km |
| 3 | 5.5 | [56 km S of Champerico, Guatemala](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u78e) | 2026-12-19 04:56 | 35 km |
| 4 | 5.5 | [central Mid-Atlantic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u75e) | 2026-12-18 19:42 | 10 km |
| 5 | 5.3 | [45 km SSE of Champerico, Guatemala](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u78b) | 2026-12-19 04:12 | 35 km |
| 6 | 5.1 | [100 km W of El Aguilar, Argentina](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u76t) | 2026-12-18 22:38 | 203 km |
| 7 | 5.0 | [central Mid-Atlantic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u775) | 2026-12-18 23:00 | 10 km |
| 8 | 5.0 | [57 km WSW of Puerto Madero, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u76d) | 2026-12-18 22:11 | 86 km |
| 9 | 4.9 | [17 km WSW of Charikar, Afghanistan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u77a) | 2026-12-18 23:21 | 10 km |
| 10 | 4.6 | [43 km SE of Astypálaia, Greece](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u79f) | 2026-12-19 08:30 | 128 km |

[Full report](data/2026/12/2026-12-19.md)
