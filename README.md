# Bosnia and Herzegovina — OpenStreetMap places and cities

The named places and the cities of **Bosnia and Herzegovina** (BA), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 26,801 places in 3 part(s) of this repository
- 14,606 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **13 cities**, **100 towns** and 14,493 smaller settlements, 14,606 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Banja Luka | city | 44.7721 | 17.1918 |
| Bihać | city | 44.8147 | 15.8690 |
| Bijeljina | city | 44.7574 | 19.2175 |
| Brčko | city | 44.8771 | 18.8095 |
| Doboj | city | 44.7325 | 18.0850 |
| Goražde | city | 43.6684 | 18.9759 |
| Mostar | city | 43.3436 | 17.8077 |
| Prijedor | city | 44.9801 | 16.7124 |
| Sarajevo | city | 43.8571 | 18.4126 |
| Trebinje | city | 42.7115 | 18.3447 |
| Tuzla | city | 44.5393 | 18.6749 |
| Zenica | city | 44.1998 | 17.9093 |
| Zvornik | city | 44.3854 | 19.1028 |
| Banovići | town | 44.4089 | 18.5292 |
| Bileća | town | 42.8749 | 18.4280 |
| Bosanska Krupa | town | 44.8824 | 16.1577 |
| Bosanski Petrovac | town | 44.5544 | 16.3687 |
| Bosansko Grahovo | town | 44.1795 | 16.3640 |
| Bratunac | town | 44.1840 | 19.3310 |
| Breza | town | 44.0183 | 18.2609 |
| Brod | town | 45.1464 | 17.9992 |
| Bugojno | town | 44.0558 | 17.4509 |
| Busovača | town | 44.0985 | 17.8791 |
| Bužim | town | 45.0613 | 16.0324 |
| Cazin | town | 44.9665 | 15.9423 |
| Derventa | town | 44.9767 | 17.9070 |
| Donji Vakuf | town | 44.1445 | 17.3950 |
| Drvar | town | 44.3741 | 16.3846 |
| Fojnica | town | 43.9634 | 17.8990 |
| Foča | town | 43.5059 | 18.7744 |
| Gacko | town | 43.1664 | 18.5358 |
| Glamoč | town | 44.0450 | 16.8499 |
| Gornji Vakuf-Uskoplje | town | 43.9386 | 17.5853 |
| Gradačac | town | 44.8781 | 18.4255 |
| Gradiška | town | 45.1462 | 17.2521 |
| Gračanica | town | 44.7043 | 18.3101 |
| Grude | town | 43.3723 | 17.4142 |
| Hadžići | town | 43.8223 | 18.2032 |
| Han Pijesak | town | 44.0813 | 18.9531 |
| Ilidža | town | 43.8306 | 18.3077 |
| Ilijaš | town | 43.9564 | 18.2662 |
| Jablanica | town | 43.6617 | 17.7618 |
| Jajce | town | 44.3397 | 17.2712 |
| Kakanj | town | 44.1286 | 18.1184 |
| Kalesija | town | 44.4430 | 18.8757 |
| Kalinovik | town | 43.5043 | 18.4467 |
| Kiseljak | town | 43.9432 | 18.0775 |
| Kladanj | town | 44.2252 | 18.6941 |
| Ključ | town | 44.5333 | 16.7762 |
| Kneževo | town | 44.4899 | 17.3801 |
| Konjic | town | 43.6544 | 17.9607 |
| Kostajnica | town | 45.2187 | 16.5463 |
| Kotor Varoš | town | 44.6203 | 17.3701 |
| Kozarska Dubica | town | 45.1827 | 16.8086 |
| Kreševo | town | 43.8657 | 18.0422 |
| Kupres | town | 43.9928 | 17.2775 |
| Laktaši | town | 44.9068 | 17.3018 |
| Livno | town | 43.8259 | 17.0042 |
| Ljubinje | town | 42.9517 | 18.0862 |
| Ljubuški | town | 43.1963 | 17.5448 |

The other 53 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
