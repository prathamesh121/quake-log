# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-29): 32 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.3 | [48 km E of ‘Ohonua, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u97g) | 2026-12-29 13:17 | 10 km |
| 2 | 5.3 | [86 km SSW of Acajutla, El Salvador](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u928) | 2026-12-28 19:48 | 26 km |
| 3 | 5.1 | [61 km WSW of Ternate, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u91t) | 2026-12-28 18:45 | 64 km |
| 4 | 5.0 | [southern Mid-Atlantic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u94w) | 2026-12-29 04:46 | 10 km |
| 5 | 4.7 | [Southwest Indian Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u93a) | 2026-12-29 01:08 | 10 km |
| 6 | 4.7 | [153 km NNW of Caluula, Somalia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u921) | 2026-12-28 19:28 | 10 km |
| 7 | 4.6 | [167 km SSW of Severo-Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u96k) | 2026-12-29 08:59 | 35 km |
| 8 | 4.6 | [6 km NNW of Cepitá, Colombia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u96g) | 2026-12-29 08:50 | 143 km |
| 9 | 4.5 | [18 km ESE of Jurm, Afghanistan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u91j) | 2026-12-28 17:47 | 92 km |
| 10 | 4.4 | [12 km ESE of Puente Alto, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u95x) | 2026-12-29 07:33 | 104 km |

[Full report](data/2026/12/2026-12-29.md)
