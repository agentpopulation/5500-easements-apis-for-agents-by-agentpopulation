<p align="center"><img src="assets/banner.svg" width="100%" alt="Easements and rights of way: 5,548 API endpoints for AI agents. agentpopulation.com."></p>

# Easements and rights of way API endpoints

**5,548 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,614 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Easements_and_rights_of_way_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 5,548.

Selection rule: rows whose title contains one of these words: `easement, easements`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Easements_and_rights_of_way_API_Endpoints_AgentPopulation_part01.csv.gz` | 5,548 |
| `data/Easements_and_rights_of_way_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Easements_and_rights_of_way_API_Services_AgentPopulation.csv` | 1,614 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization eM2VFchGNirwcqj6 | services9.arcgis.com | 250 |
| ArcGIS organization FKurys6L1rsymCO4 | services7.arcgis.com | 89 |
| ArcGIS organization DzY5f75GNxPSBOcO | services-ap1.arcgis.com | 68 |
| Arkansas Department of Transportation (ArcGIS Online) | services.arcgis.com | 68 |
| Austin Transit Partnership (ArcGIS Online) | services7.arcgis.com | 61 |
| maps.pflugervilletx.gov | maps.pflugervilletx.gov | 60 |
| opendata.maryland.gov | opendata.maryland.gov | 58 |
| ArcGIS organization EtYD1cRq8Hkljjf7 | services8.arcgis.com | 48 |
| gis03.roanokeva.gov | gis03.roanokeva.gov | 48 |
| arcserver2.mccormicktaylor.com | arcserver2.mccormicktaylor.com | 45 |

## Examples

- [Easement or Right-Of-Ways Agents License Holder Information](https://data.texas.gov/resource/3p42-m5cn.json?$limit=5) · data.texas.gov · 2026-12-16
- [Easement Boundary](https://services9.arcgis.com/eM2VFchGNirwcqj6/arcgis/rest/services/MES_NFS_Base_File_rhys/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization eM2VFchGNirwcqj6 · 2026-12-19
- [Boundaries & Easements](https://services2.arcgis.com/tUcNZGjl0sYxJaxf/arcgis/rest/services/Exchange_Park_Survey_Map_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization tUcNZGjl0sYxJaxf · 2026-12-19
- [Conservation Easements](https://services1.arcgis.com/Sh1QwLSVKYk2AYjx/arcgis/rest/services/DOM_CRCH_RG_Commenter_Map/FeatureServer/59/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization Sh1QwLSVKYk2AYjx · 2026-12-20
- [Basemap/MiddletownCTBasemapV2 / Conservation Easement](https://gis.cityofmiddletown.com/arcgis/rest/services/Basemap/MiddletownCTBasemapV2/MapServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.cityofmiddletown.com · 2026-12-24

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,487, xml 29, geojson 21, csv 11.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
