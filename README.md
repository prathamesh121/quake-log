# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-16): 46 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.7 | [Bonin Islands, Japan region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6fx) | 2026-12-16 01:00 | 567 km |
| 2 | 5.4 | [91 km SW of El Palmarcito, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6hb) | 2026-12-16 05:59 | 48 km |
| 3 | 5.3 | [24 km NW of Norsup, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6e1) | 2026-12-15 19:12 | 34 km |
| 4 | 5.2 | [South Sandwich Islands region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6bw) | 2026-12-15 14:11 | 114 km |
| 5 | 5.0 | [150 km ENE of Santa Cruz das Flores, Portugal](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6h6) | 2026-12-16 04:53 | 10 km |
| 6 | 4.9 | [271 km SSW of Pagar Alam, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6bu) | 2026-12-15 14:05 | 10 km |
| 7 | 4.9 | [3 km WNW of Nuing, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6br) | 2026-12-15 13:11 | 54 km |
| 8 | 4.8 | [Bonin Islands, Japan region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6dl) | 2026-12-15 17:52 | 10 km |
| 9 | 4.8 | [48 km E of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6ac) | 2026-12-15 08:08 | 28 km |
| 10 | 4.7 | [92 km SE of Gul’cha, Kyrgyzstan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6dw) | 2026-12-15 18:54 | 10 km |

[Full report](data/2026/12/2026-12-16.md)
