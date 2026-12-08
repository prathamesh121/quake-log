# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-08): 51 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.0 | [180 km SE of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugx6) | 2026-12-08 01:28 | 10 km |
| 2 | 5.0 | [18 km NNE of Labuan Lombok, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugww) | 2026-12-08 01:03 | 10 km |
| 3 | 5.0 | [133 km ENE of Diego de Almagro, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug9m) | 2026-12-07 13:12 | 107 km |
| 4 | 4.9 | [180 km NW of Port-Olry, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug9d) | 2026-12-07 11:08 | 10 km |
| 5 | 4.9 | [249 km E of Levuka, Fiji](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug7h) | 2026-12-07 03:00 | 571 km |
| 6 | 4.8 | [100 km ESE of Madang, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug9g) | 2026-12-07 12:14 | 104 km |
| 7 | 4.8 | [108 km SSE of Lata, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug7p) | 2026-12-07 04:09 | 35 km |
| 8 | 4.7 | [122 km NNE of Caluula, Somalia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ugpu) | 2026-12-07 15:23 | 10 km |
| 9 | 4.6 | [2 km ESE of Tarragona, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug9i) | 2026-12-07 12:22 | 147 km |
| 10 | 4.6 | [71 km S of Gorontalo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug8f) | 2026-12-07 07:10 | 128 km |

[Full report](data/2026/12/2026-12-08.md)
