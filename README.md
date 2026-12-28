# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-28): 45 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.8 | [216 km SE of Lorengau, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8wj) | 2026-12-27 21:29 | 10 km |
| 2 | 5.7 | [234 km WSW of Kavieng, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8wl) | 2026-12-27 21:43 | 10 km |
| 3 | 5.6 | [295 km E of Levuka, Fiji](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8z1) | 2026-12-28 07:08 | 619 km |
| 4 | 5.3 | [43 km NW of Fry, Greece](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8wr) | 2026-12-27 22:04 | 10 km |
| 5 | 5.1 | [61 km WSW of Ternate, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u91t) | 2026-12-28 18:45 | 64 km |
| 6 | 5.1 | [133 km SW of Merizo Village, Guam](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8wk) | 2026-12-27 21:40 | 35 km |
| 7 | 5.0 | [29 km W of Fry, Greece](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8zz) | 2026-12-28 11:26 | 10 km |
| 8 | 5.0 | [37 km WNW of Fry, Greece](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8zv) | 2026-12-28 10:27 | 10 km |
| 9 | 5.0 | [31 km SW of Ashkāsham, Afghanistan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8wt) | 2026-12-27 22:11 | 224 km |
| 10 | 4.9 | [Fiji region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u90m) | 2026-12-28 14:25 | 535 km |

[Full report](data/2026/12/2026-12-28.md)
