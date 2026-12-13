# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-13): 54 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.4 | [199 km NW of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5ua) | 2026-12-12 11:20 | 51 km |
| 2 | 5.3 | [south of the Fiji Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5ws) | 2026-12-12 21:52 | 514 km |
| 3 | 5.2 | [129 km ENE of Mocímboa, Mozambique](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5u9) | 2026-12-12 11:17 | 10 km |
| 4 | 5.1 | [Reykjanes Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5ur) | 2026-12-12 13:09 | 10 km |
| 5 | 5.0 | [Mariana Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5xh) | 2026-12-13 01:15 | 150 km |
| 6 | 4.9 | [28 km SSW of Mendi, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5xn) | 2026-12-13 01:51 | 10 km |
| 7 | 4.9 | [41 km WSW of Panguna, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5wj) | 2026-12-12 20:37 | 125 km |
| 8 | 4.9 | [196 km NNW of Houma, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5vj) | 2026-12-12 15:35 | 272 km |
| 9 | 4.9 | [12 km ESE of Bukid, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5u2) | 2026-12-12 09:27 | 207 km |
| 10 | 4.8 | [131 km WSW of Nikolski, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5wn) | 2026-12-12 21:22 | 49 km |

[Full report](data/2026/12/2026-12-13.md)
