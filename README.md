# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-16): 47 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.7 | [Rat Islands, Aleutian Islands, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6me) | 2026-12-16 21:13 | 159 km | ⚠️
| 2 | 5.7 | [Bonin Islands, Japan region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6fx) | 2026-12-16 01:00 | 567 km |
| 3 | 5.4 | [91 km SW of El Palmarcito, Mexico](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6hb) | 2026-12-16 05:59 | 48 km |
| 4 | 5.2 | [southeast of Easter Island](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6ik) | 2026-12-16 10:53 | 10 km |
| 5 | 5.0 | [277 km SSW of Severo-Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6ia) | 2026-12-16 09:47 | 82 km |
| 6 | 5.0 | [150 km ENE of Santa Cruz das Flores, Portugal](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6h6) | 2026-12-16 04:53 | 10 km |
| 7 | 4.9 | [64 km NE of Ossora, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6m1) | 2026-12-16 20:49 | 10 km |
| 8 | 4.9 | [27 km E of Marihatag, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6iq) | 2026-12-16 11:51 | 10 km |
| 9 | 4.8 | [268 km SSW of Severo-Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6k3) | 2026-12-16 17:27 | 63 km |
| 10 | 4.6 | [3 km E of Kimbe, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6hu) | 2026-12-16 08:09 | 107 km |

[Full report](data/2026/12/2026-12-16.md)
