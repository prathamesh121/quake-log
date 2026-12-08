# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-08): 54 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.0 | [120 km SSW of Kokopo, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugxt) | 2026-12-08 05:12 | 57 km |
| 2 | 5.0 | [180 km SE of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugx6) | 2026-12-08 01:28 | 10 km |
| 3 | 5.0 | [18 km NNE of Labuan Lombok, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugww) | 2026-12-08 01:03 | 10 km |
| 4 | 5.0 | [133 km ENE of Diego de Almagro, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug9m) | 2026-12-07 13:12 | 107 km |
| 5 | 4.9 | [175 km NE of Lospalos, Timor Leste](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugxw) | 2026-12-08 05:55 | 138 km |
| 6 | 4.9 | [174 km NNW of Sola, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugxm) | 2026-12-08 04:18 | 209 km |
| 7 | 4.9 | [180 km NW of Port-Olry, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug9d) | 2026-12-07 11:08 | 10 km |
| 8 | 4.8 | [100 km ESE of Madang, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug9g) | 2026-12-07 12:14 | 104 km |
| 9 | 4.7 | [87 km SSE of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugxs) | 2026-12-08 05:06 | 10 km |
| 10 | 4.7 | [122 km NNE of Caluula, Somalia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugpu) | 2026-12-07 15:23 | 10 km |

[Full report](data/2026/12/2026-12-08.md)
