# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-27): 38 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.5 | [190 km SSE of Baubau, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8pf) | 2026-12-26 21:08 | 639 km |
| 2 | 5.4 | [124 km WNW of Ambon, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8rs) | 2026-12-27 04:03 | 10 km |
| 3 | 5.3 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8pv) | 2026-12-26 21:29 | 117 km |
| 4 | 5.1 | [115 km E of Sarangani, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8ra) | 2026-12-27 02:30 | 97 km |
| 5 | 5.0 | [Reykjanes Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8tj) | 2026-12-27 11:47 | 10 km |
| 6 | 5.0 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8sg) | 2026-12-27 08:41 | 150 km |
| 7 | 4.9 | [47 km NNE of Chamba, India](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8tp) | 2026-12-27 12:29 | 10 km |
| 8 | 4.7 | [Reykjanes Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8tg) | 2026-12-27 11:27 | 10 km |
| 9 | 4.7 | [30 km SE of Camiña, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8rj) | 2026-12-27 03:28 | 113 km |
| 10 | 4.6 | [250 km E of Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8qf) | 2026-12-26 22:31 | 10 km |

[Full report](data/2026/12/2026-12-27.md)
