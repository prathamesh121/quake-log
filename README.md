# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-06): 44 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.6 | [D'Entrecasteaux Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug3j) | 2026-12-06 12:21 | 10 km |
| 2 | 5.6 | [108 km NNE of Bangkalan, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug1q) | 2026-12-06 06:03 | 589 km |
| 3 | 5.2 | [249 km ESE of Tadine, New Caledonia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug3n) | 2026-12-06 12:47 | 10 km |
| 4 | 4.9 | [D'Entrecasteaux Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug3i) | 2026-12-06 12:17 | 10 km |
| 5 | 4.8 | [D'Entrecasteaux Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug3f) | 2026-12-06 11:40 | 10 km |
| 6 | 4.8 | [Fiji region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug3a) | 2026-12-06 10:00 | 588 km |
| 7 | 4.8 | [south of the Kermadec Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufz5) | 2026-12-05 19:22 | 10 km |
| 8 | 4.7 | [Antarctic Peninsula](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug4m) | 2026-12-06 16:17 | 10 km |
| 9 | 4.7 | [88 km NW of Campo Verde, Peru](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug04) | 2026-12-05 21:55 | 10 km |
| 10 | 4.6 | [52 km NNW of Pante Makasar, Timor Leste](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug40) | 2026-12-06 13:50 | 127 km |

[Full report](data/2026/12/2026-12-06.md)
