# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-14): 51 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.4 | [73 km ENE of Dingxi, China](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u61t) | 2026-12-13 21:13 | 10 km |
| 2 | 5.4 | [266 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u61d) | 2026-12-13 19:45 | 10 km |
| 3 | 5.2 | [77 km ENE of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u62m) | 2026-12-14 02:09 | 10 km |
| 4 | 5.2 | [5 km ESE of Santa Catarina Roatina, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u61z) | 2026-12-13 22:09 | 10 km |
| 5 | 5.1 | [144 km ESE of Kimbe, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u616) | 2026-12-13 18:15 | 10 km |
| 6 | 5.1 | [15 km SW of Lata, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5za) | 2026-12-13 08:39 | 10 km |
| 7 | 5.0 | [212 km ESE of Yigo Village, Guam](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5zg) | 2026-12-13 08:55 | 10 km |
| 8 | 4.9 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u62v) | 2026-12-14 03:07 | 10 km |
| 9 | 4.8 | [150 km W of Houma, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u612) | 2026-12-13 17:13 | 233 km |
| 10 | 4.7 | [19 km WNW of Ōtsuchi, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u611) | 2026-12-13 16:53 | 66 km |

[Full report](data/2026/12/2026-12-14.md)
