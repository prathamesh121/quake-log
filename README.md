# Quake Log

A daily archive of every magnitude 2.5+ earthquake worldwide, from the [USGS real-time feed](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php). USGS feeds only keep recent events, so this repo keeps a permanent day-by-day record in `data/YYYY/MM/YYYY-MM-DD.md`.

## How it works

A GitHub Actions workflow (`.github/workflows/update.yml`) runs `scripts/update.mjs` once a day and commits the new data. The script is plain Node.js 22 with no dependencies.

```bash
node scripts/update.mjs
```

<!-- latest -->
## Last 24 hours (2026-12-02): 49 quakes

| # | Mag | Location | Time (UTC) | Depth |
|---|---|---|---|---|
| 1 | 5.3 | [71 km N of Isangel, Vanuatu](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uezw) | 2026-12-02 06:02 | 243 km |
| 2 | 5.2 | [40 km SSE of Severo-Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf17) | 2026-12-02 11:07 | 72 km |
| 3 | 5.2 | [33 km WSW of Nanwalek, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026xuzgkh) | 2026-12-02 02:57 | 70 km | ⚠️
| 4 | 5.1 | [225 km E of Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf0v) | 2026-12-02 10:01 | 35 km |
| 5 | 5.1 | [264 km WSW of Adak, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uf01) | 2026-12-02 06:28 | 10 km |
| 6 | 4.8 | [9 km NW of Point MacKenzie, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026xvdqji) | 2026-12-02 05:09 | 38 km | ⚠️
| 7 | 4.8 | [156 km S of Severo-Kuril’sk, Russia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uez8) | 2026-12-02 04:10 | 40 km |
| 8 | 4.8 | [Rat Islands, Aleutian Islands, Alaska](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ueu4) | 2026-12-01 15:59 | 9 km |
| 9 | 4.8 | [179 km WSW of Gorontalo, Indonesia](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uetj) | 2026-12-01 12:11 | 186 km |
| 10 | 4.7 | [22 km S of Hihifo, Tonga](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uey8) | 2026-12-02 01:06 | 108 km |

[Full report](data/2026/12/2026-12-02.md)
