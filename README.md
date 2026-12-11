# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-11): 41 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.1 | [Pulau Pulau Tanimbar, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhhj) | 2026-12-10 16:22 | 10 km |
| 2 | 5.1 | [121 km WNW of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhe5) | 2026-12-10 02:07 | 273 km |
| 3 | 4.9 | [110 km E of Gualaquiza, Ecuador](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhgr) | 2026-12-10 13:16 | 10 km |
| 4 | 4.9 | [269 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhf7) | 2026-12-10 07:39 | 10 km |
| 5 | 4.9 | [227 km NW of Port-Olry, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhet) | 2026-12-10 05:09 | 10 km |
| 6 | 4.7 | [296 km S of Aqqan, China](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhj2) | 2026-12-10 18:01 | 10 km |
| 7 | 4.7 | [44 km WNW of San Antonio de los Cobres, Argentina](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhhs) | 2026-12-10 16:56 | 192 km |
| 8 | 4.6 | [19 km ENE of Caraballeda, Venezuela](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhkr) | 2026-12-10 21:21 | 10 km |
| 9 | 4.5 | [289 km ESE of Levuka, Fiji](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhgd) | 2026-12-10 11:04 | 505 km |
| 10 | 4.3 | [67 km WNW of Arauco, Chile](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5hr) | 2026-12-11 00:33 | 16 km |

[Full report](data/2026/12/2026-12-11.md)
