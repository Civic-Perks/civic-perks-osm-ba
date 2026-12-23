# Bosnia and Herzegovina — OpenStreetMap places and cities

The named places and the cities of **Bosnia and Herzegovina** (BA), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 73,472 places in 6 part(s) of this repository
- 14,606 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 4,425 transport stops and 210 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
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
| Lopare | town | 44.6368 | 18.8438 |
| Lukavac | town | 44.5344 | 18.5325 |
| Lukavica | town | 43.8219 | 18.3682 |
| Maglaj | town | 44.5469 | 18.1010 |
| Milići | town | 44.1692 | 19.0789 |
| Modriča | town | 44.9565 | 18.3011 |
| Mrkonjić Grad | town | 44.4166 | 17.0843 |
| Neum | town | 42.9259 | 17.6157 |
| Nevesinje | town | 43.2573 | 18.1119 |
| Novi Grad | town | 45.0490 | 16.3776 |
| Novi Travnik | town | 44.1707 | 17.6577 |
| Odžak | town | 45.0120 | 18.3261 |
| Olovo | town | 44.1269 | 18.5802 |
| Orašje | town | 45.0343 | 18.6943 |
| Pale | town | 43.8142 | 18.5696 |
| Posušje | town | 43.4712 | 17.3271 |
| Prnjavor | town | 44.8686 | 17.6632 |
| Prozor | town | 43.8217 | 17.6089 |
| Rogatica | town | 43.8003 | 19.0019 |
| Rudo | town | 43.6174 | 19.3656 |
| Sanski Most | town | 44.7652 | 16.6657 |
| Sokolac | town | 43.9359 | 18.7963 |
| Srbac | town | 45.0954 | 17.5199 |
| Srebrenica | town | 44.1063 | 19.2953 |
| Srebrenik | town | 44.7049 | 18.4913 |
| Stanari | town | 44.7517 | 17.8379 |
| Stolac | town | 43.0831 | 17.9580 |
| Teslić | town | 44.6066 | 17.8595 |
| Tešanj | town | 44.6129 | 17.9858 |
| Tomislavgrad | town | 43.7169 | 17.2278 |
| Travnik | town | 44.2259 | 17.6662 |
| Trnovo | town | 43.6655 | 18.4465 |
| Trnovo | town | 43.6722 | 18.4488 |
| Ugljevik | town | 44.6930 | 18.9946 |
| Vareš | town | 44.1634 | 18.3285 |
| Velika Kladuša | town | 45.1843 | 15.8069 |
| Visoko | town | 43.9895 | 18.1816 |
| Vitez | town | 44.1508 | 17.7915 |
| Višegrad | town | 43.7862 | 19.2940 |
| Vlasenica | town | 44.1821 | 18.9412 |
| Vogošća | town | 43.9018 | 18.3433 |
| Zavidovići | town | 44.4389 | 18.1458 |
| Čajniče | town | 43.5566 | 19.0722 |
| Čapljina | town | 43.1133 | 17.7050 |
| Čelinac | town | 44.7242 | 17.3194 |
| Čelić | town | 44.7212 | 18.8204 |
| Čitluk | town | 43.2267 | 17.6963 |
| Šamac | town | 45.0607 | 18.4693 |
| Šekovići | town | 44.2978 | 18.8524 |
| Šipovo | town | 44.2809 | 17.0853 |
| Široki Brijeg | town | 43.3832 | 17.5929 |
| Žepče | town | 44.4242 | 18.0376 |
| Živinice | town | 44.4516 | 18.6501 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
