# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-22): 40 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.5 | [54 km W of Atka, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7qu) | 2026-12-21 20:47 | 119 km | ⚠️
| 2 | 5.3 | [32 km ESE of Erciş, Turkey](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7lg) | 2026-12-21 12:40 | 10 km |
| 3 | 5.1 | [Izu Islands, Japan region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7pn) | 2026-12-21 18:55 | 54 km |
| 4 | 5.0 | [8 km NE of La Cocha, Argentina](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7kb) | 2026-12-21 07:23 | 10 km |
| 5 | 4.9 | [28 km W of Liuli, Tanzania](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7n8) | 2026-12-21 16:53 | 10 km |
| 6 | 4.9 | [132 km NW of Neiafu, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ir) | 2026-12-21 01:48 | 205 km |
| 7 | 4.6 | [136 km S of Dampit, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7nf) | 2026-12-21 16:56 | 35 km |
| 8 | 4.6 | [15 km S of Ōarai, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7k7) | 2026-12-21 06:54 | 40 km |
| 9 | 4.5 | [20 km SE of Ōfunato, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7lr) | 2026-12-21 13:15 | 57 km |
| 10 | 4.5 | [85 km SSW of Finschhafen, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7j0) | 2026-12-21 04:11 | 47 km |

[Full report](data/2026/12/2026-12-22.md)
