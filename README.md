# Mexico real-estate listings, portal D (January–February 2026): aggregates and data dictionary

343,350 sale and rental listings from a real-estate portal operating in Mexico, collected January 5 to February 13, 2026, in one table with INEGI municipality codes and quality flags. This repository is a free trailer of that table: listing counts by state, operation and property type, a coverage map in 0.1° cells and the data dictionary; the sample rows are on Kaggle and Hugging Face.

This is not a list of current offers: it is an archive of what the portal showed when each listing was collected.

**Full dataset:** 343,350 rows in 37 columns; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-real-estate-portal-d-listings-sample) or write to contacto@noctivel.com

## What is in this repository

| File | What it is |
|---|---|
| Sample rows | On [Kaggle](https://www.kaggle.com/datasets/noctivel/mexico-real-estate-portal-d-listings-sample) and [Hugging Face](https://huggingface.co/datasets/noctivel-data/mexico-real-estate-portal-d-listings-sample); this repository carries no rows |
| `aggregates/listings_by_state_and_operation.csv` | Listings per state (with INEGI state keys) and operation, counted on the full file |
| `aggregates/listings_by_state_and_type.csv` | Listings per state (with INEGI state keys) and property type, counted on the full file |
| `aggregates/coverage_cells_0_1_degree.csv` | One row per 0.1° cell with 25 listings or more, named by its centre: a size class for all listings, for sale and for rent (classes 1 to 9 start at 25, 50, 100, 250, 500, 1,000, 2,500, 5,000, 10,000 listings; 0 means fewer than 25). Listings offered for both count only in the total. No counts, prices or exact coordinates; listings without usable coordinates and cells that are almost a single point are left out |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | License, version history and file checksums |

## Coverage of the full file

- 343,350 listings: 227,944 for sale, 115,212 for rent and 194 for both, collected January 5 to February 13, 2026.
- Municipality on 81.7% of rows, neighborhood on 79.6% and postal code on 29.2%, from the address each listing publishes.
- Each row has the operation, property type, asking price and currency, state, municipality, neighborhood, postal code and coordinates, bedrooms, bathrooms, parking spaces, built and land area and the collection timestamps.

## What Noctivel adds

- A short common vocabulary for property type, from the category that opens each listing's title.
- State names written as the 32 federal entities and, where the municipality is known, its official (INEGI) code.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags for prices, currency, operation, areas, rooms, parking and coordinates, and for repeated content; rows are flagged, not removed.
- Its own row identifier; no contact columns and no free text in this edition.

## Provenance

Listings from the website of a real-estate portal operating in Mexico (result lists and each listing's page), collected from January 5, 2026 to February 13, 2026 by Noctivel, automatically and without the portal's participation. The reads from February 2, 2026 on were made without an account or login, with our own software. 295,346 rows were first read before that date, and 41,677 of them were not read again from then on: of those earlier reads only this is confirmed: Noctivel made them on those dates. Noctivel has no licence or agreement with the source, and the source does not endorse this product. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices published on the portal, not the prices at which properties sold or rented; not a property valuation. All prices are recorded in MXN: on 27 rows the listing's text gives the same figure in US dollars (flag_price_in_dollars). 2,548 rows have no price.
- It is what the portal showed to our software, not the market or a census. Coverage by state is very uneven, and 5,559 rows have no state.
- No publication date: how long a listing had been up, or whether it was still available, is not known. Operation, type, price and location are from the last read; bedrooms, bathrooms, parking, areas and coordinates from the first.
- Do not use area_built_m2 for land, warehouses, buildings or ranches: figures written with a thousands separator were cut (1,250 m² became 250). 7,742 rows are flagged and others cannot be detected.
- Land area is present on only 5.4% of rows and is read from the description; 16,878 parking values are doubtful (flag_parking_uncertain).
- Coordinates are present on 97.6% of rows and are not verified; 60,820 rows share their point with 9 or more others.
- Incomplete fields (share of rows with a value): built area 71.7%, bathrooms 66.0%, bedrooms 59.2%, parking 20.0%.
- Values are as published: implausible prices, areas and rooms occur. They are flagged, not corrected; filter on the flag columns before computing averages.
- The exception: in 335 rows of the full file the price field held 10 or more digits, which is not a credible price; it was left empty and marked in flag_price_removed.
- 9,199 rows repeat the content of an earlier one; they are flagged, not removed.
- One source: listings also published on other sites are not matched or removed.
- A fixed-date file, collected January 5 to February 13, 2026: there are no later deliveries and no price history.

## License

Noctivel grants you a free, non-exclusive license to download these files and use them to evaluate the data, including in internal analyses and tests. You may not resell or redistribute them, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/

## Citation

Noctivel (2026). Mexico real-estate listings, portal D: aggregates and data dictionary. Version v2026.12.
