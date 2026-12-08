# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-08): 36 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.0 | [120 km SSW of Kokopo, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugxt) | 2026-12-08 05:12 | 57 km |
| 2 | 5.0 | [180 km SE of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugx6) | 2026-12-08 01:28 | 10 km |
| 3 | 5.0 | [18 km NNE of Labuan Lombok, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugww) | 2026-12-08 01:03 | 10 km |
| 4 | 4.9 | [175 km NE of Lospalos, Timor Leste](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugxw) | 2026-12-08 05:55 | 138 km |
| 5 | 4.9 | [174 km NNW of Sola, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugxm) | 2026-12-08 04:18 | 209 km |
| 6 | 4.7 | [87 km SSE of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugxs) | 2026-12-08 05:06 | 10 km |
| 7 | 4.6 | [82 km SE of Gorontalo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uh1e) | 2026-12-08 20:10 | 159 km |
| 8 | 4.6 | [17 km S of Neochórion, Greece](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugyu) | 2026-12-08 11:07 | 10 km |
| 9 | 4.5 | [148 km S of Severo-Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugz7) | 2026-12-08 14:06 | 51 km |
| 10 | 4.5 | [11 km SW of Camargo, Bolivia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugyx) | 2026-12-08 11:59 | 325 km |

[Full report](data/2026/12/2026-12-08.md)
