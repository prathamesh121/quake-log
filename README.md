# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-23): 35 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.4 | [120 km S of Akureyri, Iceland](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7xj) | 2026-12-22 17:43 | 10 km |
| 2 | 5.2 | [229 km SE of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7y7) | 2026-12-22 20:21 | 10 km |
| 3 | 5.0 | [Southwest Indian Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u837) | 2026-12-23 14:38 | 10 km |
| 4 | 5.0 | [north of Svalbard](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u82u) | 2026-12-23 13:06 | 10 km |
| 5 | 4.9 | [south of the Fiji Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u81e) | 2026-12-23 07:10 | 522 km |
| 6 | 4.8 | [2 km WNW of Agrón, Spain](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7x6) | 2026-12-22 16:32 | 7 km |
| 7 | 4.7 | [7 km SE of El Cacao, Panama](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u804) | 2026-12-23 00:45 | 10 km |
| 8 | 4.7 | [62 km NW of Abra Pampa, Argentina](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7zv) | 2026-12-23 00:05 | 267 km |
| 9 | 4.7 | [152 km WSW of Santa Genoveva de Docordó, Colombia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7y1) | 2026-12-22 19:55 | 10 km |
| 10 | 4.6 | [99 km E of La Tirana, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u820) | 2026-12-23 09:11 | 123 km |

[Full report](data/2026/12/2026-12-23.md)
