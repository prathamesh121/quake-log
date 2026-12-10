# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-10): 43 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.9 | [western Indian-Antarctic Ridge](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uh7x) | 2026-12-09 14:49 | 10 km |
| 2 | 5.3 | [268 km SSE of Tabiauan, Philippines](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uh77) | 2026-12-09 11:07 | 544 km |
| 3 | 5.1 | [121 km WNW of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhe5) | 2026-12-10 02:07 | 273 km |
| 4 | 5.1 | [30 km S of Kimbe, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhct) | 2026-12-09 21:41 | 99 km |
| 5 | 5.1 | [25 km SSW of Lae, Papua New Guinea](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uh6v) | 2026-12-09 09:08 | 24 km |
| 6 | 5.0 | [Kermadec Islands, New Zealand](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhdh) | 2026-12-09 23:45 | 10 km |
| 7 | 5.0 | [61 km SSW of Trenggalek, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhb3) | 2026-12-09 18:01 | 64 km |
| 8 | 4.9 | [269 km ESE of Attu Station, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhf7) | 2026-12-10 07:39 | 10 km |
| 9 | 4.9 | [227 km NW of Port-Olry, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhet) | 2026-12-10 05:09 | 10 km |
| 10 | 4.6 | [80 km SSW of Lakatoro, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uhc0) | 2026-12-09 20:21 | 10 km |

[Full report](data/2026/12/2026-12-10.md)
