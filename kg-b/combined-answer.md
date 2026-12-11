# Nobel laureates per million inhabitants

**Scope:** this ranks only the 27 countries with the most laureates, not all countries. Smaller countries left out (such as Saint Lucia or Iceland) would likely enter the top 10.

## Top 10

| Rank | Country | Laureates (coordinator, kg-b) | Population (kg-a) | Population date (kg-a) | Per million (computed) |
|---|---|---|---|---|---|
| 1 | Sweden | 34 | 10,623,148 | 2026-10-31 | 3.20 |
| 2 | Switzerland | 27 | 9,175,991 | 2026-09-30 | 2.94 |
| 3 | Austria | 25 | 9,228,795 | 2026-10-01 | 2.71 |
| 4 | Norway | 14 | 5,646,598 | 2026-10-30 | 2.48 |
| 5 | Denmark | 14 | 6,047,010 | 2026-11-01 | 2.32 |
| 6 | United Kingdom | 143 | 69,487,000 | 2025-06-30 | 2.06 |
| 7 | Ireland | 11 | 5,525,600 | 2026-04-01 | 1.99 |
| 8 | Hungary | 16 | 9,488,428 | 2026-01-01 | 1.69 |
| 9 | Germany | 116 | 83,298,787 | 2026-06-30 | 1.39 |
| 10 | Israel | 14 | 10,310,300 | 2026-10-31 | 1.36 |

## Other compared countries

| Rank | Country | Laureates (coordinator, kg-b) | Population (kg-a) | Population date (kg-a) | Per million (computed) |
|---|---|---|---|---|---|
| 11 | United States | 426 | 341,784,857 | 2025-07-01 | 1.25 |
| 12 | Netherlands | 22 | 18,192,693 | 2026-09-30 | 1.21 |
| 13 | France | 78 | 69,081,996 | 2026-01-01 | 1.13 |
| 14 | Belgium | 12 | 11,956,868 | 2026-10-01 | 1.00 |
| 15 | Canada | 30 | 41,798,407 | 2026-07-01 | 0.72 |
| 16 | Belarus | 6 | 9,056,080 | 2026-01-01 | 0.66 |
| 17 | Czech Republic | 6 | 10,903,655 | 2026-06-30 | 0.55 |
| 18 | Australia | 15 | 27,921,150 | 2026-03-31 | 0.54 |
| 19 | Poland | 19 | 37,212,000 | 2026-09-30 | 0.51 |
| 20 | Italy | 21 | 58,946,570 | 2026-08-31 | 0.36 |
| 21 | Japan | 34 | 122,430,000 | 2026-11-01 | 0.28 |
| 22 | Ukraine | 7 | 28,500,000 | 2026-07-01 | 0.25 |
| 23 | Russia | 30 | 146,028,325 | 2025-01-01 | 0.21 |
| 24 | South Africa | 12 | 63,522,380 | 2026-06-30 | 0.19 |
| 25 | Spain | 8 | 49,935,642 | 2026-10-01 | 0.16 |
| 26 | Egypt | 6 | 108,613,296 | 2026-01-01 | 0.06 |
| 27 | India | 13 | 1,429,404,000 | 2026-07-01 | 0.01 |

## Who gave which number

- **Laureates:** coordinator session, from its Nobel graph's source (`graphify-out/converted/nobel_622da880.md`, sheet ByCountry; Wikipedia "List of Nobel laureates by country", retrieved 2026-12-11).
- **Population and date:** kg-a session ("countries.xlsx sheets and rows"), reported from its `graphify-out/graph.json` (Wikipedia "List of countries and dependencies by population", retrieved 2026-12-11, recorded at sheet level only). The coordinator did not read kg-a files, so these were not independently checked.
- **Per million:** computed by the coordinator as laureates / (population / 1,000,000).

## Missing data

- **Population:** none missing for the 27 countries compared.
- **Taiwan:** the laureate count is blank in the ByCountry sheet, so it is not ranked. kg-a gave its population as 23,204,000 (2026-10-31).

## Limits

- The ranking covers only the top countries by laureate count: 27 rather than 25, because Belarus, Czech Republic and Egypt tie at 6. Based on general knowledge of their size (not from either graph), Iceland (3 laureates), Saint Lucia (2), Faroe Islands (1) and Luxembourg (2) would likely rank high.
- A laureate can be listed under more than one country in the source.
- Population dates range from 2025-01-01 to 2026-11-01.
- The `graphify query` run (budget 1500) was truncated and returned no counts, so they were read from the sheet behind the graph.
