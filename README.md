# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-24): 44 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.4 | [Pacific-Antarctic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u89z) | 2026-12-24 05:55 | 10 km |
| 2 | 5.3 | [76 km SSE of Pondaguitan, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8bk) | 2026-12-24 14:37 | 115 km |
| 3 | 5.3 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u83r) | 2026-12-23 16:21 | 35 km |
| 4 | 5.2 | [78 km WSW of Tuapejat, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8bi) | 2026-12-24 14:22 | 10 km |
| 5 | 5.1 | [88 km SE of Shinmachi, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u89g) | 2026-12-24 04:06 | 42 km |
| 6 | 5.1 | [124 km S of Kokopo, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u85u) | 2026-12-23 20:12 | 10 km |
| 7 | 5.0 | [south of the Fiji Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8b6) | 2026-12-24 12:47 | 531 km |
| 8 | 5.0 | [31 km N of Port-Olry, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u87h) | 2026-12-23 22:20 | 76 km |
| 9 | 4.9 | [71 km SSE of Copiapó, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u83i) | 2026-12-23 15:57 | 89 km |
| 10 | 4.8 | [15 km NNE of Netrakona, Bangladesh](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u89s) | 2026-12-24 05:23 | 10 km |

[Full report](data/2026/12/2026-12-24.md)
