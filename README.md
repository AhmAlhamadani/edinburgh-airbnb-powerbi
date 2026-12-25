# Edinburgh Airbnb in Power BI

A four-page Power BI report on Edinburgh's 6,342 Airbnb listings: where they are, what they earn, when guests come and who runs them. It uses public data from Inside Airbnb, collected on 19 September 2026.

![Map of listings by neighbourhood, with the ten largest areas](images/1-where-listings-are.jpg)

## What I found

- **Listings are concentrated.** Ten of the 111 neighbourhoods hold 44% of them. The Old Town area alone has 762.
- **A higher price doesn't always mean higher revenue.** A typical two-bedroom home in Meadowbank costs £226 a night and earns about £43,600 a year. In Deans Village it costs £327 and earns about £35,900.
- **August is the peak.** It gets more than three times as many reviews as January.
- **Small hosts earn more per home.** Entire homes run by hosts with one to five listings have a median estimated revenue of just over £34,000 a year. For hosts with six or more, it is just over £20,000.

Revenue is Inside Airbnb's estimate, not reported income.

## The other pages

![Price against revenue for two-bedroom homes](images/2-what-areas-earn.jpg)

This page compares only two-bedroom entire homes, in areas with at least 20 of them. Comparing all listings would mostly show which areas have bigger properties.

![Reviews by month and year, and nights unavailable](images/3-when-guests-come.jpg)

![Listings, revenue and licence numbers by type of host](images/4-who-the-hosts-are.jpg)

## How it was built

**Data.** Four source files: listings (6,342 rows), calendar (2.3 million), reviews (714,112) and neighbourhood boundaries.

**Cleaning, in Power Query**
- Turned prices from text into numbers. 1,097 listings have no price and were left blank, not filled in.
- Flagged 13 listings priced above £2,000 a night. They stay in the data, and the report uses medians so they have little effect.
- Split bathroom text into a count and a shared/private flag.
- Grouped licence text into number shown, not shown, pending and exempt.

**Model.** Listings links to calendar, reviews and neighbourhoods, and a date table links to calendar and reviews. All the DAX measures are in one table, `Key Measures`.

**Checks.** I compared the main figures with separate calculations made from the source files in Python.

## What the data can't tell you

- "Unavailable" nights are booked or blocked by the host, so they are not occupancy.
- Reviews stand in for stays. Not every guest leaves one.
- Only listings live on 19 September 2026 are included, so review counts for earlier years are too low.
- Prices are quotes for different check-in dates. The calendar file has no prices, so the report can't show how prices change through the year.
- A missing licence number doesn't prove a listing is unlicensed.

## Open it yourself

The data isn't in this repository, so the report opens empty until you add it.

1. Go to [Inside Airbnb's data page](https://insideairbnb.com/get-the-data/) and find Edinburgh. Download the detailed `listings.csv.gz`, `calendar.csv.gz` and `reviews.csv.gz`, plus `neighbourhoods.geojson`. A later snapshot will give different figures.
2. Unzip the three `.gz` files into one folder, so it holds `listings.csv`, `calendar.csv`, `reviews.csv` and `neighbourhoods.geojson`.
3. Open `Edinburgh Airbnb.pbip` in Power BI Desktop.
4. Go to **Transform data > Edit parameters**, set `DataFolder` to your folder and refresh.

The headings on the pages are fixed text for the September 2026 data.

## Credits

Data: [Inside Airbnb](https://insideairbnb.com/).