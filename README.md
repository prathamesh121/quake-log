# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-20): 48 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.8 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ci) | 2026-12-20 01:00 | 10 km |
| 2 | 5.8 | [34 km ESE of Erciş, Turkey](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7bn) | 2026-12-19 21:36 | 10 km |
| 3 | 5.4 | [northern Mid-Atlantic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ea) | 2026-12-20 08:56 | 10 km |
| 4 | 5.2 | [185 km NE of Neiafu, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7f6) | 2026-12-20 13:09 | 10 km |
| 5 | 4.9 | [146 km WSW of Ternate, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7e5) | 2026-12-20 08:16 | 35 km |
| 6 | 4.9 | [southeast of Easter Island](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7e2) | 2026-12-20 08:01 | 10 km |
| 7 | 4.9 | [6 km E of Corinto, Nicaragua](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7dn) | 2026-12-20 05:48 | 123 km |
| 8 | 4.9 | [Southwest Indian Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7da) | 2026-12-20 04:01 | 10 km |
| 9 | 4.8 | [43 km S of Guisa, Cuba](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7cg) | 2026-12-20 00:32 | 10 km |
| 10 | 4.7 | [60 km E of Madang, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ep) | 2026-12-20 10:40 | 144 km |

[Full report](data/2026/12/2026-12-20.md)
