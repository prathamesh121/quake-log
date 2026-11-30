# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-11-30): 44 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.4 | [170 km NW of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue8i) | 2026-11-29 01:30 | 35 km |
| 2 | 5.3 | [central Mid-Atlantic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uea9) | 2026-11-29 07:34 | 10 km |
| 3 | 5.2 | [173 km NW of Sola, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uecw) | 2026-11-29 20:29 | 10 km |
| 4 | 5.1 | [78 km SSW of Lakatoro, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue96) | 2026-11-29 04:14 | 10 km |
| 5 | 5.1 | [182 km N of Hicks Bay, New Zealand](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue8s) | 2026-11-29 02:27 | 10 km |
| 6 | 5.0 | [36 km WNW of Naha, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue97) | 2026-11-29 04:17 | 38 km |
| 7 | 4.9 | [105 km ENE of Georgetown, Saint Helena](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ued7) | 2026-11-29 21:48 | 10 km |
| 8 | 4.9 | [182 km NW of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue9f) | 2026-11-29 04:54 | 35 km |
| 9 | 4.6 | [5 km SSW of Bayano, Panama](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ueci) | 2026-11-29 19:32 | 10 km |
| 10 | 4.6 | [59 km NE of Lae, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ueaf) | 2026-11-29 08:38 | 75 km |

[Full report](data/2026/11/2026-11-30.md)
