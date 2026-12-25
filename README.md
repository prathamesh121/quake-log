# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-25): 34 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.1 | [173 km ESE of Gizo, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8fv) | 2026-12-25 09:16 | 10 km |
| 2 | 5.0 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8gw) | 2026-12-25 11:45 | 115 km |
| 3 | 4.9 | [135 km SW of Puerto Madero, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8i2) | 2026-12-25 15:18 | 10 km |
| 4 | 4.8 | [17 km WSW of Orkney, South Africa](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8ek) | 2026-12-25 02:47 | 10 km |
| 5 | 4.8 | [2 km S of Yamato, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8dl) | 2026-12-24 23:00 | 107 km |
| 6 | 4.5 | [93 km SSW of Atocha, Bolivia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8ep) | 2026-12-25 03:29 | 236 km |
| 7 | 4.4 | [117 km NNW of Hirara, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8fm) | 2026-12-25 08:26 | 10 km |
| 8 | 4.3 | [297 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026zlpyqj) | 2026-12-25 05:03 | 1 km |
| 9 | 4.1 | [35 km E of Yakutat, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/attqlyja) | 2026-12-25 15:47 | 8 km | ⚠️
| 10 | 4.0 | [37 km E of Yakutat, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026zmlkgb) | 2026-12-25 15:46 | 5 km |

[Full report](data/2026/12/2026-12-25.md)
