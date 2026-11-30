# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-11-30): 116 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 7.4 | [295 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uee5) | 2026-11-30 03:07 | 10 km | ⚠️
| 2 | 6.8 | [4 km ESE of Nueva Palestina, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uei4) | 2026-11-30 13:36 | 139 km | ⚠️
| 3 | 6.0 | [287 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uee7) | 2026-11-30 03:12 | 10 km |
| 4 | 5.6 | [287 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ueee) | 2026-11-30 03:35 | 10 km |
| 5 | 5.4 | [287 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ueg6) | 2026-11-30 06:52 | 10 km | ⚠️
| 6 | 5.4 | [284 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ueea) | 2026-11-30 03:18 | 19 km |
| 7 | 5.3 | [northern Mid-Atlantic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uehk) | 2026-11-30 10:33 | 10 km |
| 8 | 5.3 | [281 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uefc) | 2026-11-30 05:21 | 10 km | ⚠️
| 9 | 5.2 | [269 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ueli) | 2026-11-30 20:24 | 10 km |
| 10 | 5.2 | [261 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uehy) | 2026-11-30 12:53 | 10 km |

[Full report](data/2026/11/2026-11-30.md)
