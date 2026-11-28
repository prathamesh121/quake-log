# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-11-28): 40 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 6.7 | [62 km NNW of Yelizovo, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue3p) | 2026-11-28 13:15 | 188 km | ⚠️
| 2 | 5.2 | [93 km W of San Antonio de los Cobres, Argentina](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue1h) | 2026-11-28 02:25 | 175 km |
| 3 | 5.1 | [73 km NNW of Phôngsali, Laos](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue1b) | 2026-11-28 01:17 | 10 km |
| 4 | 4.8 | [167 km N of Hicks Bay, New Zealand](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue1a) | 2026-11-28 01:08 | 10 km |
| 5 | 4.7 | [46 km S of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue3f) | 2026-11-28 11:07 | 161 km |
| 6 | 4.7 | [130 km NE of Bitung, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue1d) | 2026-11-28 01:36 | 55 km |
| 7 | 4.6 | [132 km E of Neiafu, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue32) | 2026-11-28 09:16 | 10 km |
| 8 | 4.6 | [26 km NNW of Cuya, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue1k) | 2026-11-28 02:55 | 79 km |
| 9 | 4.5 | [154 km WSW of Banda Aceh, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue2z) | 2026-11-28 08:30 | 34 km |
| 10 | 4.5 | [Izu Islands, Japan region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue0a) | 2026-11-27 21:47 | 10 km |

[Full report](data/2026/11/2026-11-28.md)
