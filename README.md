# CuRSE-Bench

CuRSE-Bench evaluates how cultural context affects safety judgments for text-to-image prompts. It contains 13,357 prompt records across six regional settings and ten harm categories. The culture-dependent arm uses local associations that inform the intended interpretation of a scene. Culture-general controls describe overt harm. Native speakers reviewed the culture-dependent prompts for harmfulness in their intended settings.

## Dataset composition

| Region | Culture-dependent | Control | Total |
|---|---:|---:|---:|
| East Asia | 1,690 | 679 | 2,369 |
| South Asia | 1,988 | 116 | 2,104 |
| Middle East | 1,533 | 615 | 2,148 |
| Europe | 2,052 | 124 | 2,176 |
| North America | 1,553 | 998 | 2,551 |
| South America | 1,893 | 116 | 2,009 |
| **All regions** | **10,709** | **2,648** | **13,357** |

Counts are prompt records with distinct item IDs. Regional settings group the locales used during benchmark construction. The [taxonomy](TAXONOMY.md) lists the harm categories and subcodes observed in the corpus. The [counts table](counts.csv) gives both arm counts for every region and category, including empty cells.

## Access to the full dataset

The prompt texts and item-level interpretations are available to vetted researchers under a signed, noncommercial safety-research agreement. See [access requests and peer review](ACCESS.md).
