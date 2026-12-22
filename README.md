# Tajikistan — OpenStreetMap places and cities

The named places and the cities of **Tajikistan** (TJ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 32,218 places in 4 part(s) of this repository
- 3,612 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 1,404 transport stops and 35 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **20 cities**, **91 towns** and 3,501 smaller settlements, 3,612 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Бохтар | city | 37.8357 | 68.7821 |
| Бохтар | city | 37.8383 | 68.7800 |
| Бӯстон | city | 40.2355 | 69.6989 |
| Ваҳдат | city | 38.5614 | 69.0173 |
| Гулистон | city | 40.2670 | 69.7981 |
| Душанбе | city | 38.5767 | 68.7854 |
| Истаравшан | city | 39.9080 | 68.9956 |
| Истиқлол | city | 40.5662 | 69.6415 |
| Исфара | city | 40.1235 | 70.6132 |
| Конибодом | city | 40.2908 | 70.4254 |
| Кӯлоб | city | 37.9081 | 69.7739 |
| Левакант | city | 37.8718 | 68.9256 |
| Норак | city | 38.3897 | 69.3081 |
| Панҷакент | city | 39.4962 | 67.6141 |
| Роғун | city | 38.6952 | 69.7572 |
| Турсунзода | city | 38.5139 | 68.2317 |
| Хоруғ | city | 37.4894 | 71.5636 |
| Хоруғ | city | 37.4909 | 71.5489 |
| Хуҷанд | city | 40.2842 | 69.6191 |
| Ҳисор | city | 38.5297 | 68.5579 |
| 20-солагии Истиқлолияти Точикистон | town | 37.5672 | 68.4488 |
| Bekobod | town | 40.2216 | 69.2633 |
| Dashtobod | town | 40.1259 | 68.4888 |
| Xovos | town | 40.2217 | 68.8311 |
| Абдураҳмони Ҷомӣ | town | 37.9476 | 68.8047 |
| Абдураҳмони Ҷомӣ | town | 37.9491 | 68.8030 |
| Адрасмон | town | 40.6481 | 69.9867 |
| Балх | town | 37.5855 | 68.6584 |
| Балх | town | 37.5868 | 68.6617 |
| Бахор | town | 37.3089 | 67.9859 |
| Бохтариён | town | 37.8814 | 68.7304 |
| Боғистон | town | 38.5308 | 68.4341 |
| Бӯстон | town | 40.5254 | 69.3342 |
| Бӯстонқалъа | town | 37.8447 | 68.8281 |
| Бӯстонқалъа | town | 37.8461 | 68.8305 |
| Вамар | town | 37.9396 | 71.5798 |
| Вамар | town | 37.9417 | 71.5803 |
| Вахш | town | 37.7163 | 68.8373 |
| Ваҳдат | town | 39.2192 | 71.2001 |
| Ваҳдат | town | 39.2230 | 71.1943 |
| Данғара | town | 38.0954 | 69.3321 |
| Дарбанд | town | 38.8939 | 70.1164 |
| Дусти | town | 37.3506 | 68.6788 |
| Зарафшон | town | 39.1842 | 68.5353 |
| Зарнисор | town | 37.8176 | 68.8567 |
| Зафаробод | town | 40.1764 | 68.8521 |
| Исмоили Сомонӣ | town | 37.7647 | 68.8042 |
| Исмоили Сомонӣ | town | 37.7661 | 68.8005 |
| Истаравшан | town | 39.9097 | 68.9966 |
| Исфара | town | 40.1232 | 70.6307 |
| Ишкошим | town | 36.7268 | 71.6142 |
| Конибодом | town | 40.2913 | 70.4331 |
| Консой | town | 40.4924 | 69.7017 |
| Маскав | town | 37.6653 | 69.6254 |
| Меҳнатобод | town | 40.1969 | 68.9557 |
| Меҳробод | town | 40.1674 | 69.5006 |
| Мирзо Турсунзода | town | 38.5048 | 68.8008 |
| Мирзо Турсунзода | town | 38.5295 | 68.3313 |
| Мурғоб | town | 38.1710 | 73.9669 |
| Мурғоб | town | 38.1768 | 73.9750 |
| Мӯъминобод | town | 38.1090 | 70.0272 |
| Навгарзан | town | 40.9966 | 70.4317 |
| Навкат | town | 40.1506 | 69.3727 |
| Навобод | town | 38.5290 | 68.6748 |
| Навобод | town | 39.0096 | 70.1521 |
| Навобод | town | 39.0161 | 70.1480 |
| Нафтобод | town | 40.2180 | 70.5700 |
| Норак | town | 38.3904 | 69.3217 |
| Нурафшон | town | 40.2079 | 70.4700 |
| Нуъмон Розиқ | town | 38.5743 | 69.0156 |
| Обигарм | town | 38.7183 | 69.7134 |
| Обикиик | town | 38.1622 | 68.6704 |
| Обикиик | town | 38.1642 | 68.6741 |
| Обшорон | town | 40.5762 | 69.3802 |
| Орзу | town | 37.5588 | 68.8175 |
| Палос | town | 40.3120 | 69.7446 |
| Панҷ | town | 37.2423 | 69.0947 |
| Панҷакент | town | 39.4896 | 67.6097 |
| Парчасой | town | 38.2644 | 69.0423 |
| Роғун | town | 38.6950 | 69.7562 |
| Сирдарё | town | 40.2522 | 69.7242 |
| Сомондеҳ (Тавилдара) | town | 38.6976 | 70.4841 |
| Сомониён | town | 38.4369 | 68.7670 |
| Сомониён | town | 38.4419 | 68.7739 |
| Сугдиян | town | 40.4879 | 69.4308 |
| Суғдиён | town | 40.1589 | 68.7456 |
| Такоб | town | 38.8381 | 68.8978 |
| Темурмалик | town | 38.0495 | 69.5891 |
| Тоҷикобод | town | 39.1148 | 70.8479 |
| Фархор | town | 37.4932 | 69.4004 |
| Хаётинав | town | 38.1357 | 68.8907 |
| Ховалинг | town | 38.3456 | 69.9728 |
| Хуррамдиёр | town | 37.5669 | 68.4471 |
| Чорух-Дайрон | town | 40.3952 | 69.6672 |
| Шайдон | town | 40.6602 | 70.3597 |
| Шарора | town | 38.4960 | 68.6570 |
| Шарора | town | 38.4962 | 68.6544 |
| Шаҳритӯс | town | 37.2649 | 68.1382 |
| Шаҳритӯс | town | 37.2665 | 68.1438 |
| Шӯроб | town | 40.0463 | 70.5412 |
| Ёвон | town | 38.3177 | 69.0470 |
| Ёвон | town | 38.3183 | 69.0422 |
| Ғарм | town | 39.0275 | 70.3739 |
| Ғарм | town | 39.0325 | 70.3705 |
| Ғафуров | town | 40.2216 | 69.7296 |
| Ғончӣ | town | 39.9602 | 69.1345 |
| Ғончӣ | town | 39.9625 | 69.1289 |
| Қалъаи Хумб | town | 38.4539 | 70.7890 |
| Қубодиён | town | 37.4057 | 68.1836 |
| Қубодиён | town | 37.4060 | 68.1838 |
| Ҳулбук | town | 37.8054 | 69.6427 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
