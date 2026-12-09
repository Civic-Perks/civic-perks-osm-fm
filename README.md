# Micronesia — OpenStreetMap places and cities

The named places and the cities of **Micronesia** (FM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,875 places in 1 part(s) of this repository
- 320 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **5 towns** and 315 smaller settlements, 320 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Colonia | town | 9.5162 | 138.1216 |
| Kolonia | town | 6.9643 | 158.2091 |
| Nukuoro | town | 3.8405 | 154.9732 |
| Palikir | town | 6.9207 | 158.1627 |
| Tamworohi | town | 6.8430 | 158.3076 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
