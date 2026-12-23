# Buka Kafe

**Where near a Surabaya campus could you open a cafe?** A GIS analysis of 8 campus sites, with an interactive map drawn from scratch on Canvas 2D.

![Animation of the search radius growing around eight campuses, counting cafes and suitable plots](notebooks/animasi_buffer.gif)

## What we found

| | Within 500 m (baseline) | Within 1 km (scenario) |
|---|---|---|
| Existing cafes in OpenStreetMap | 23 | 59 |
| Observed sites | 20 | 22 |
| **Sites that are vacant or for rent** | **4** | **5** |

Doubling the radius more than doubled the competition but added only one usable site. The best-scoring site is a fenced plot on Jl. Raya Kalirungkut, about 240 m from Ubaya Tenggilis.

<details>
<summary>Map of all campuses, cafes and sites</summary>

![Map of the eight campuses with 500 m and 1 km buffers, cafes, and suitable and unsuitable sites](notebooks/peta_geopandas.png)

</details>

## Data

| Data | Source | Amount |
|---|---|---|
| Campus outlines (Unair, UKWMS, Ubaya) | OpenStreetMap | 8 |
| Existing cafes | OpenStreetMap, via Overpass (ODbL) | 206 |
| Candidate sites | Google Street View observations, 1–2 Nov 2026, collected with AI assistance and checked by Dharma | 22 |

Each observed site keeps its panorama ID, imagery date and a link, so anyone can check it. The map also has an optional layer of **simulated** sites. It is labelled as simulated and is not used in the results above.

## How it works

1. Reproject from WGS 84 to UTM zone 49S (EPSG:32749), so distances are in metres.
2. Build 500 m and 1 km buffers around each campus.
3. Spatially join sites and cafes to the campuses.
4. Score each site. Missing data lowers the coverage figure instead of being filled in, and star ratings stay hidden below 60% coverage.

## Run it

```bash
pip install -r requirements.txt
python scripts/gis_pipeline.py        # rebuild data/processed/
python -m http.server 8000            # then open http://localhost:8000/web/
```

The analysis is explained step by step in [`notebooks/analisis_geopandas.ipynb`](notebooks/analisis_geopandas.ipynb).

## Limits

- This is Street View observation, not a physical survey. Imagery dates range from 2024 to 2026.
- Rent and plot size are unknown for most sites, so no site reaches 60% data coverage. Treat the ranking as a shortlist, not a recommendation.
- OpenStreetMap cafes may be incomplete. Zero cafes near a campus may mean "not mapped" rather than "no competition".

## Team

Computer Graphics (AFL 2), Universitas Ciputra Surabaya.

- **Dharma** ([@HDSH-Dharma](https://github.com/HDSH-Dharma)): interactive map, Street View data, GeoPandas analysis
- **Filemon Jose Hagen**: GIS pipeline, site scoring, planner

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
