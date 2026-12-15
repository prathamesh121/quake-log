# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-15): 33 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.3 | [52 km ENE of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6a3) | 2026-12-15 06:21 | 10 km |
| 2 | 5.2 | [103 km SE of Vilyuchinsk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u64g) | 2026-12-14 14:53 | 48 km |
| 3 | 4.9 | [3 km WNW of Nuing, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6br) | 2026-12-15 13:11 | 54 km |
| 4 | 4.8 | [48 km E of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6ac) | 2026-12-15 08:08 | 28 km |
| 5 | 4.8 | [68 km E of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u699) | 2026-12-15 02:54 | 10 km |
| 6 | 4.8 | [Mid-Indian Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u66z) | 2026-12-14 21:03 | 10 km |
| 7 | 4.7 | [125 km WNW of Ternate, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u69t) | 2026-12-15 05:15 | 40 km |
| 8 | 4.7 | [14 km W of Sarangani, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u694) | 2026-12-15 02:25 | 78 km |
| 9 | 4.7 | [161 km ESE of Taira, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u693) | 2026-12-15 02:19 | 10 km |
| 10 | 4.6 | [97 km WSW of Abra Pampa, Argentina](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6a6) | 2026-12-15 06:43 | 235 km |

[Full report](data/2026/12/2026-12-15.md)
