# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-21): 39 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.3 | [32 km ESE of Erciş, Turkey](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7lg) | 2026-12-21 12:40 | 10 km |
| 2 | 5.0 | [8 km NE of La Cocha, Argentina](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7kb) | 2026-12-21 07:23 | 10 km |
| 3 | 4.9 | [28 km W of Liuli, Tanzania](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7n8) | 2026-12-21 16:53 | 10 km |
| 4 | 4.9 | [132 km NW of Neiafu, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ir) | 2026-12-21 01:48 | 205 km |
| 5 | 4.8 | [150 km NW of Puerto Villamil, Ecuador](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ic) | 2026-12-21 00:06 | 10 km |
| 6 | 4.6 | [15 km S of Ōarai, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7k7) | 2026-12-21 06:54 | 40 km |
| 7 | 4.5 | [20 km SE of Ōfunato, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7lr) | 2026-12-21 13:15 | 57 km |
| 8 | 4.5 | [85 km SSW of Finschhafen, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7j0) | 2026-12-21 04:11 | 47 km |
| 9 | 4.4 | [176 km W of Neiafu, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7kg) | 2026-12-21 08:00 | 264 km |
| 10 | 4.4 | [16 km SE of Aktash, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7in) | 2026-12-21 01:19 | 10 km |

[Full report](data/2026/12/2026-12-21.md)
