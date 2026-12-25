# Baby name data from official birth statistics (CSV)

Three ready-to-use CSV files compiled by [GetName](https://getname.net/en/baby-name-data/) from official birth statistics in seven places: the United States, England & Wales, Scotland, Ireland, Northern Ireland, France and Québec.

Full documentation, column notes and examples: **https://getname.net/en/baby-name-data/**

## Files

| File | Rows | What it holds |
|---|---|---|
| [`data/us-baby-names-birth-years-1880-2025.csv`](data/us-baby-names-birth-years-1880-2025.csv) | 12,657 | One row per US name and sex with at least 1,000 recorded births since 1880: total births, first and last year, peak year, and the years that hold the middle half of registered births |
| [`data/baby-names-2025-seven-places.csv`](data/baby-names-2025-seven-places.csv) | 673 | Every spelling in the top 100 of at least one of the seven places in 2025, with its rank and births in each place |
| [`data/baby-name-ranks-2015-2025-seven-places.csv`](data/baby-name-ranks-2015-2025-seven-places.csv) | 952 | Every spelling in the top 100 of at least one place in at least one year from 2015 to 2025, with its rank in every place and year |

Column prefixes: `us` (United States), `ew` (England & Wales), `sc` (Scotland), `ie` (Ireland), `ni` (Northern Ireland), `fr` (France), `qc` (Québec). A blank cell means the spelling is not in that office's ranked list for that year. It does not mean zero births.

## A few things in the data

- Only 18 spellings are in the 2025 top 100 in all seven places.
- Noah is the only name in the 2025 top 10 everywhere.
- Lily (girls) went from 13th to 2nd in England & Wales and from 11th to 1st in Ireland between 2015 and 2025.

## Licence and credit

Our selection and calculations are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use them for any purpose, including commercial, as long as you credit GetName with a link:

> Source: GetName, “Baby name data”, https://getname.net/en/baby-name-data/ (CC BY 4.0), based on official birth statistics through 2025.

The original figures stay under each office’s licence, so credit the office whose figures you use as well:

| Place | Source | Licence |
|---|---|---|
| United States | Social Security Administration (SSA) | CC0 1.0 |
| England & Wales | Office for National Statistics (ONS) | Open Government Licence v3.0 |
| Scotland | National Records of Scotland (NRS) | Open Government Licence v3.0 |
| Ireland | Central Statistics Office (CSO) | CC BY 4.0 |
| Northern Ireland | NISRA | Open Government Licence |
| France | Insee (counts rounded to the nearest 5) | Licence Ouverte 2.0 |
| Québec | Retraite Québec | CC BY 4.0 |

UK figures contain public sector information licensed under the Open Government Licence. Québec counts children eligible for the family allowance, not only births in Québec. None of these offices endorses GetName.

## Updates

The files are regenerated when the offices publish new yearly figures. The latest copy is always at https://getname.net/en/baby-name-data/.

Want a name lookup on your own site? Try the free [name age widget](https://getname.net/en/name-age-widget/).
