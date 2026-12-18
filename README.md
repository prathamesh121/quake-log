# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-18): 41 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 7.1 | [East of Hokkaido, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u727) | 2026-12-18 12:54 | 80 km | ⚠️
| 2 | 5.9 | [76 km SSW of Ende, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6yx) | 2026-12-18 07:06 | 104 km |
| 3 | 5.2 | [52 km ENE of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6ya) | 2026-12-18 03:45 | 10 km |
| 4 | 5.2 | [59 km ENE of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6y7) | 2026-12-18 03:11 | 10 km |
| 5 | 4.9 | [100 km SSE of Lorengau, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u72g) | 2026-12-18 13:23 | 10 km |
| 6 | 4.9 | [180 km S of Lata, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u71l) | 2026-12-18 08:57 | 10 km |
| 7 | 4.8 | [296 km S of Sigatoka, Fiji](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u71r) | 2026-12-18 10:13 | 10 km |
| 8 | 4.8 | [98 km WNW of Kirakira, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6ye) | 2026-12-18 04:21 | 60 km |
| 9 | 4.8 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/usd001616m) | 2026-12-17 18:57 | 104 km |
| 10 | 4.6 | [south of the Fiji Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6yw) | 2026-12-18 06:52 | 524 km |

[Full report](data/2026/12/2026-12-18.md)
