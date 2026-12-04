# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-04): 73 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.4 | [121 km S of Unalaska, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufjc) | 2026-12-04 03:23 | 17 km |
| 2 | 5.3 | [113 km WNW of Lata, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uflx) | 2026-12-04 12:47 | 10 km |
| 3 | 5.1 | [west of Macquarie Island](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufli) | 2026-12-04 11:07 | 10 km |
| 4 | 5.0 | [Prince Edward Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufpy) | 2026-12-04 18:30 | 10 km |
| 5 | 4.9 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufl5) | 2026-12-04 09:18 | 10 km |
| 6 | 4.9 | [275 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufg9) | 2026-12-03 21:37 | 10 km |
| 7 | 4.8 | [120 km ENE of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufj9) | 2026-12-04 02:44 | 10 km |
| 8 | 4.4 | [132 km SE of Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufpv) | 2026-12-04 18:07 | 35 km |
| 9 | 4.4 | [7 km ESE of Mazo Cruz, Peru](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufka) | 2026-12-04 06:34 | 210 km |
| 10 | 4.4 | [4 km ENE of Villa Comaltitlán, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufin) | 2026-12-04 01:35 | 115 km |

[Full report](data/2026/12/2026-12-04.md)
