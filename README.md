<p align="center"><img src="assets/banner.svg" width="100%" alt="Virgin Islands, U.S.: 1,550 API endpoints for AI agents. agentpopulation.com."></p>

# Virgin Islands, U.S. API endpoints

**1,550 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 7 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Virgin_Islands_U_S_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 1,550.

Selection rule: rows where `country` is `VI` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-19 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Virgin_Islands_U_S_API_Endpoints_AgentPopulation_part01.csv.gz` | 1,550 |
| `data/Virgin_Islands_U_S_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Virgin_Islands_U_S_API_Services_AgentPopulation.csv` | 7 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| GeoCAS Institute (ArcGIS Online) | services1.arcgis.com | 1,171 |
| TRD SYSTEMS & MAPPING (ArcGIS Online) | services9.arcgis.com | 305 |
| TRD Systems & Mapping (ArcGIS Online) | services8.arcgis.com | 27 |
| GIS Division - Office of the Lt. Governor (ArcGIS Online) | services3.arcgis.com | 23 |
| DPNR - Division of Territorial Parks & Protected Areas (ArcGIS Online) | services3.arcgis.com | 21 |
| Virgin Islands Housing Finance Authority (ArcGIS Online) | services8.arcgis.com | 2 |
| Rebuild USVI SPMO (ArcGIS Online) | services6.arcgis.com | 1 |

## Examples

- [tasteoftennis Outline final](https://services9.arcgis.com/s2Q4wPFHjnrOLa62/arcgis/rest/services/tastefoftennie_vector/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · TRD SYSTEMS & MAPPING (ArcGIS Online) · 2026-12-19
- [Businesses 0.141k Insurance](https://services9.arcgis.com/s2Q4wPFHjnrOLa62/arcgis/rest/services/NVI_LAYERS_WFL1/FeatureServer/266/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · TRD SYSTEMS & MAPPING (ArcGIS Online) · 2026-12-19
- [Category 2 Hurricane Inundation](https://services1.arcgis.com/s7sf6tjwacbC63i1/arcgis/rest/services/USVI_Flooding_Risk_WFL1/FeatureServer/119/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GeoCAS Institute (ArcGIS Online) · 2026-12-19
- [8 ft Sea Level Rise](https://services1.arcgis.com/s7sf6tjwacbC63i1/arcgis/rest/services/Health_Care_Characteristics_and_Flood_Zones_WFL1/FeatureServer/132/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GeoCAS Institute (ArcGIS Online) · 2026-12-20
- [NWISMapperExport](https://services1.arcgis.com/s7sf6tjwacbC63i1/arcgis/rest/services/Map_WFL1/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GeoCAS Institute (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 1,549, geojson 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
