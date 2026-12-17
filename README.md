# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-17): 41 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.7 | [Rat Islands, Aleutian Islands, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6me) | 2026-12-16 21:13 | 146 km | ⚠️
| 2 | 5.1 | [80 km N of Ruteng, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6t1) | 2026-12-17 14:36 | 13 km |
| 3 | 5.0 | [south of Africa](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6rk) | 2026-12-17 08:18 | 10 km |
| 4 | 4.9 | [55 km ENE of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6nv) | 2026-12-16 23:36 | 10 km |
| 5 | 4.9 | [64 km NE of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6m1) | 2026-12-16 20:49 | 10 km |
| 6 | 4.8 | [167 km SSE of King Cove, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6s0) | 2026-12-17 10:25 | 10 km |
| 7 | 4.8 | [268 km SSW of Severo-Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6k3) | 2026-12-16 17:27 | 63 km |
| 8 | 4.7 | [174 km SSE of Alo, Wallis and Futuna](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6rt) | 2026-12-17 09:27 | 419 km |
| 9 | 4.6 | [58 km ENE of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6md) | 2026-12-16 21:05 | 10 km |
| 10 | 4.3 | [33 km ENE of Camiña, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6r1) | 2026-12-17 05:27 | 117 km |

[Full report](data/2026/12/2026-12-17.md)
