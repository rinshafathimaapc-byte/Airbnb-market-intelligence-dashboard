# Airbnb Market Intelligence: Listings, Pricing and Reviews Dashboard

AnalystLab Africa Experience Lab, Week 1, Track A (Data Analytics).

## Purpose
An interactive Power BI dashboard that shows how Airbnb listings are distributed, how advertised prices vary, how hosts differ and how recorded review activity looks across 10 cities.

## Tools
- MySQL Workbench (MySQL 8): data inspection, validation and KPI queries
- Power BI Desktop with Power Query and DAX: modelling and dashboard

## Folder structure
```
dashboard/   Power BI file (.pbix) and screenshots
sql/         Airbnb_TrackA_MySQL_Queries.sql, 03_reload_reviews_and_checks.sql
docs/        Data_Quality_Assessment.md, KPI sheet, Findings_and_Recommendations.md, validation evidence
presentation/ recorded walkthrough
```

## Dashboard pages
1. Market Overview: total listings, cities, listings by city, room type, property type
2. Pricing and Property Analysis: median price by city, room type, capacity and property type
3. Host Performance Analysis: listings per host, response and acceptance rates, superhosts
4. Review Activity and Listing Scores: recorded reviews, review trend, rating comparisons

Filters: city, room type, property type, currency, district.

## Method
1. Loaded Listings and Reviews into MySQL and ran the checks in the SQL file (keys, orphans, duplicates, missing values, price ranges).
2. Cleaned in Power Query: converted text dates to Date, text True/False to Boolean, blank name and district to "Unknown".
3. Treated prices of 0 or below as missing (`price_clean`); extreme prices were kept and medians are used.
4. Added a `Currency` column and an `ExchangeRates` table to handle the missing currency field (see below).
5. Built DAX measures (Total Listings, Median Price (Local), Median Price (USD), Listings per Host and others) and the four pages.
6. Validated key numbers against SQL results (see validation evidence).

## Currency handling
The data has no currency field. Currency per city is an assumption: Bangkok THB, Cape Town ZAR, Hong Kong HKD, Istanbul TRY, Mexico City MXN, New York USD, Paris EUR, Rio de Janeiro BRL, Rome EUR, Sydney AUD.
- Within-city analysis uses local prices.
- Cross-city comparison uses `Price_USD`, converted with ECB euro reference rates dated 10 Dec 2026 (published by the ECB, republished by Banca d'Italia). This is a single-date approximation.
- Raw prices from different cities are never added or averaged together.

## Key definitions
- **Listing count:** distinct `listing_id`.
- **Advertised price:** nightly price in the listing record (not revenue).
- **Median price:** median of `price_clean` (values above 0).
- **Review records:** rows in the Reviews table (a count of recorded reviews, not satisfaction).

## Assumptions and limitations
- The Reviews table used has 1,048,575 of the 5,373,143 source records (about 19.5%). Review-based results describe this partial extract only.
- 279,708 listings were available against 279,712 in the brief (4 records not present; cause not confirmed).
- District is missing for about 86.8% of listings.
- Possible zero-valued blanks in rating and host fields.
- No booking or occupancy data, so no conclusions about revenue, demand or occupancy.
- Findings show association, not causation.

## How to reproduce
1. Load the supplied CSVs into MySQL tables named `listings` and `reviews`.
2. Run `sql/Airbnb_TrackA_MySQL_Queries.sql` and compare the outputs with the dashboard.
3. Open the `.pbix` file in Power BI Desktop and refresh.

## Sources and attribution
- Dataset: Airbnb Listings and Reviews Dataset supplied by AnalystLab Africa.
- Exchange rates: ECB euro foreign exchange reference rates, 10 Dec 2026.
- Tools: MySQL, Power BI.

## Privacy
Reviewer identifiers and host identifying information are not displayed in the dashboard.

## Author
Rinsha Fathima PC, AnalystLab Africa Experience Lab, Batch H.# Airbnb-market-intelligence-dashboard
Airbnb market intelligence dashboard in Power BI with MySQL data validation (AnalystLab Africa, Week 1)
