# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-03): 52 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.7 | [262 km WSW of Adak, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufaf) | 2026-12-03 10:59 | 18 km | ⚠️
| 2 | 5.6 | [southeast of Easter Island](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf91) | 2026-12-03 02:57 | 10 km |
| 3 | 5.4 | [21 km ESE of Tosya, Turkey](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufap) | 2026-12-03 12:01 | 10 km |
| 4 | 5.4 | [192 km NW of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf62) | 2026-12-02 20:07 | 10 km |
| 5 | 5.3 | [64 km NNW of Ende, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufaj) | 2026-12-03 11:32 | 10 km |
| 6 | 5.2 | [171 km NW of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf3p) | 2026-12-02 15:59 | 35 km |
| 7 | 5.1 | [166 km SSW of ‘Ohonua, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf5f) | 2026-12-02 19:05 | 35 km |
| 8 | 5.1 | [southern Mid-Atlantic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf4y) | 2026-12-02 18:20 | 10 km |
| 9 | 5.1 | [West Chile Rise](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf4e) | 2026-12-02 16:51 | 10 km |
| 10 | 5.0 | [30 km S of Mulatupo, Panama](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf4v) | 2026-12-02 17:45 | 10 km |

[Full report](data/2026/12/2026-12-03.md)
