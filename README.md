# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2027-01-02): 43 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.4 | [80 km WNW of Kirakira, Solomon Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9tn) | 2027-01-01 22:43 | 49 km |
| 2 | 5.2 | [117 km SSE of Pangai, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9t0) | 2027-01-01 20:35 | 10 km |
| 3 | 5.1 | [Macquarie Island region](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9qg) | 2027-01-01 06:44 | 10 km |
| 4 | 5.0 | [southeast of the Loyalty Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9qi) | 2027-01-01 06:54 | 10 km |
| 5 | 4.9 | [202 km NW of Oula Xiuma, China](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9td) | 2027-01-01 21:47 | 10 km |
| 6 | 4.6 | [257 km WNW of Houma, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9qy) | 2027-01-01 08:21 | 483 km |
| 7 | 4.5 | [8 km SSE of Piedecuesta, Colombia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9t8) | 2027-01-01 21:16 | 142 km |
| 8 | 4.5 | [9 km N of Coihueco, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9sy) | 2027-01-01 19:55 | 82 km |
| 9 | 4.5 | [92 km SE of Vilyuchinsk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9sx) | 2027-01-01 19:43 | 75 km |
| 10 | 4.5 | [south of the Fiji Islands](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9si) | 2027-01-01 17:39 | 543 km |

[Full report](data/2027/01/2027-01-02.md)
