# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-31): 62 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 6.0 | [144 km S of Boyolangu, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9hv) | 2026-12-31 02:17 | 67 km |
| 2 | 5.1 | [248 km ESE of Biak, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9kz) | 2026-12-31 11:37 | 26 km |
| 3 | 4.7 | [73 km SW of Lixoúri, Greece](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9l8) | 2026-12-31 13:02 | 10 km |
| 4 | 4.7 | [23 km ESE of Flor de Cacao, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9k0) | 2026-12-31 06:44 | 10 km |
| 5 | 4.6 | [15 km SSW of Methóni, Greece](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9jb) | 2026-12-31 04:49 | 10 km |
| 6 | 4.6 | [273 km E of Levuka, Fiji](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9hn) | 2026-12-31 00:36 | 626 km |
| 7 | 4.6 | [central Mid-Atlantic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9fv) | 2026-12-30 21:24 | 10 km |
| 8 | 4.5 | [Southwest Indian Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9hu) | 2026-12-31 02:06 | 10 km |
| 9 | 4.5 | [5 km N of Ahuehuepan, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9fb) | 2026-12-30 20:41 | 73 km |
| 10 | 4.3 | [127 km NNE of Savannah Bight, Honduras](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9ke) | 2026-12-31 07:47 | 10 km |

[Full report](data/2026/12/2026-12-31.md)
