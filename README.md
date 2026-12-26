# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-26): 27 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.5 | [190 km SSE of Baubau, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8pf) | 2026-12-26 21:08 | 639 km |
| 2 | 5.3 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8pv) | 2026-12-26 21:29 | 117 km |
| 3 | 5.1 | [0 km WNW of Yunjin, China](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8mq) | 2026-12-26 08:58 | 10 km |
| 4 | 5.0 | [77 km WNW of Diego de Almagro, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8nl) | 2026-12-26 14:57 | 35 km |
| 5 | 4.9 | [Mid-Indian Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8mi) | 2026-12-26 07:41 | 10 km |
| 6 | 4.6 | [49 km NNE of Chamba, India](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8mn) | 2026-12-26 08:56 | 22 km |
| 7 | 4.6 | [183 km SE of Gizo, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8ly) | 2026-12-26 05:05 | 10 km |
| 8 | 4.6 | [23 km SE of Kushima, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8l1) | 2026-12-26 01:53 | 49 km |
| 9 | 4.4 | [20 km SSW of Púcuro, Panama](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8mg) | 2026-12-26 07:17 | 32 km |
| 10 | 4.4 | [280 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8k5) | 2026-12-25 22:33 | 10 km |

[Full report](data/2026/12/2026-12-26.md)
