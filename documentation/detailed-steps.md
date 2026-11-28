# How I built this, and what I checked

A short log of the checks and changes behind the dashboard. It records reasoning, not clicks.

## Data used

Two tables from the Kaggle *Airbnb Listings 2016* dataset:
- **Listings:** one row per listing (bedrooms, zip code, price, and more).
- **Calendar:** one row per listing per night (date, available or not, price).

## Checks and what they showed

| Check | What I found | What I did |
|---|---|---|
| Is the calendar price filled in on every night? | No. Nights marked not available (`f`) have **0** price values. Available nights (`t`) have 699,862. | Removed the "Revenue" chart. Price on open nights is an asking price, not revenue, and booked nights cannot be told apart from host-blocked ones. |
| Average vs median price by bedroom | Averages were 96.2, 175.4, 249.7, 315.4, 450.0, 584.8. Medians (grouped) are 89, 156, 232, 350. | Used the median. A few expensive listings pull the average up. |
| How many listings sit behind each bedroom group? | 1,811 / 483 / 206 / 55 / 20 / 5 for 1 to 6 bedrooms. | Grouped 4, 5 and 6 bedrooms as "4+" (80 listings), because 20 and 5 are too few to trust. |
| Listings with 0 or missing bedrooms | Excluded by the bedroom filter. | Noted it in the findings (2,580 listings are covered). |
| How many listings per zip code? | Largest 368, smallest 5. Seven groups have fewer than 30, including one group of 6 with no zip code. | Showed only zip codes with at least 30 listings, and said what was left out in a caption. |
| Zip code colouring | Each zip had its own colour, which carries no meaning, and the legend repeated colours. | Coloured the map by median price and added a legend and price labels. |
| Duplicate zip chart | A bar chart repeated the map. | Removed it. |

## What the final dashboard shows

- Median listed price by number of bedrooms, with listing counts.
- Median listed price by zip code (zip codes with at least 30 listings).
- Median listed price per night by month (available nights only).

## What I would do next

- Get booking data to measure occupancy and revenue.
- Test how sensitive the zip-code view is to the minimum group size.
- Check whether the monthly movement reflects price changes or changes in which listings were open.
