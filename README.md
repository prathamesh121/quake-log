# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-12): 38 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.1 | [238 km W of Adak, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5lg) | 2026-12-11 13:20 | 10 km | ⚠️
| 2 | 5.0 | [178 km NW of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5s0) | 2026-12-12 01:20 | 35 km |
| 3 | 5.0 | [104 km E of Tomioka, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5ly) | 2026-12-11 15:53 | 30 km |
| 4 | 5.0 | [77 km ENE of Mutsu, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5ld) | 2026-12-11 12:58 | 89 km |
| 5 | 4.9 | [12 km ESE of Bukid, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5u2) | 2026-12-12 09:27 | 207 km |
| 6 | 4.9 | [120 km SSE of Sarangani, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5m4) | 2026-12-11 16:24 | 89 km |
| 7 | 4.8 | [29 km SW of San Luqueño, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5th) | 2026-12-12 07:59 | 82 km |
| 8 | 4.7 | [16 km NE of Severo-Vostotchnyi Bank, Azerbaijan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5ta) | 2026-12-12 07:01 | 38 km |
| 9 | 4.7 | [145 km S of Isangel, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5p8) | 2026-12-11 19:02 | 35 km |
| 10 | 4.6 | [247 km SSW of Cilacap, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5sj) | 2026-12-12 03:25 | 10 km |

[Full report](data/2026/12/2026-12-12.md)
