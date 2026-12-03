# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-03): 66 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.7 | [262 km WSW of Adak, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufaf) | 2026-12-03 10:59 | 18 km | ⚠️
| 2 | 5.6 | [southeast of Easter Island](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf91) | 2026-12-03 02:57 | 10 km |
| 3 | 5.4 | [21 km ESE of Tosya, Turkey](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufap) | 2026-12-03 12:01 | 10 km |
| 4 | 5.4 | [192 km NW of Tobelo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf62) | 2026-12-02 20:07 | 10 km |
| 5 | 5.3 | [64 km NNW of Ende, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufaj) | 2026-12-03 11:32 | 10 km |
| 6 | 5.0 | [7 km WNW of Tonosí, Panama](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufdw) | 2026-12-03 17:42 | 10 km |
| 7 | 4.9 | [Tonga region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufbh) | 2026-12-03 16:03 | 10 km |
| 8 | 4.9 | [Mariana Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufa2) | 2026-12-03 08:54 | 63 km |
| 9 | 4.9 | [48 km NNE of Eimeo, Australia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf8t) | 2026-12-03 02:21 | 10 km |
| 10 | 4.9 | [237 km WSW of Adak, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf6s) | 2026-12-02 21:47 | 9 km |

[Full report](data/2026/12/2026-12-03.md)
