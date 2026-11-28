# Seattle Airbnb Listed Prices (2016): Tableau Dashboard

A one-page Tableau dashboard of typical **listed** nightly prices for Seattle Airbnb listings in 2016, by home size, zip code and month.

**Live Dashboard Link:** https://public.tableau.com:9443/views/SeattleAirbnbListedPrices2016/Dashboard1?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

**Data:** [Airbnb Listings 2016 Dataset on Kaggle](https://www.kaggle.com/datasets/alexanderfreberg/airbnb-listings-2016-dataset) (a listings table and a calendar table)

**Tools:** Tableau Public

![Dashboard](dashboard/Dashboard.png)

## The question

**Assumed audience (a practice scenario, not a real stakeholder):** a product manager for a host pricing tool at an Airbnb-style marketplace.
**Decision:** what benchmark price should the tool show a new host choosing a nightly price?

The dashboard answers three questions: how do typical listed prices change with home size, with zip code, and through the year?

## Findings

- **Price rises with home size.** Median listed price is 89 for 1 bedroom (1,811 listings), 156 for 2 (483), 232 for 3 (206) and 350 for 4 or more (80). Listings with 0 or missing bedrooms are excluded.
- **Price varies widely by zip code.** Among zip codes with at least 30 listings, median listed prices run from 59.50 to 150.00.
- **Prices moved only modestly through the year.** The monthly median starts near 100, sits slightly higher in mid-year (about 115, read from the chart), and eases back in the autumn.
- **Suggestion (not a proven result):** show new hosts the median listed price for their home size and zip code as a starting benchmark.

## Decisions I made, and why

| Decision | Reason |
|---|---|
| **Removed a "Revenue" chart** | Price is filled in only for nights marked *available*. Nights marked not available have **no price** (0 price values on those nights in the calendar table). So summing price does not measure revenue, and can even move the wrong way. Booked and host-blocked nights cannot be told apart. |
| **Used the median, not the average** | A few expensive listings pull the average up. The median is steadier. |
| **Grouped 4, 5 and 6 bedrooms as "4+"** | The separate groups had only 20 and 5 listings, so their averages were unreliable. The grouped bar has 80. |
| **Showed zip codes with at least 30 listings** | A median from a handful of listings swings with one listing. 30 is a rule of thumb, not a tested threshold. |
| **Noted what was left out** | Zip codes under 30 listings and 6 listings with no zip code are not shown. |
| **Coloured the map by price** | Colouring by zip code carries no meaning. |

## Limitations

- **These are asking prices on open nights, not bookings.** The dashboard cannot say what guests paid, how often listings were booked, or what hosts earned.
- **The monthly line depends on which nights were open.** A change may reflect which listings were available, not hosts changing prices.
- **One city and one year (2016).** The pattern may not hold elsewhere or today.
- **The currency is not stated in the dataset page I checked.** Prices are shown as given.
- **Nothing here shows why prices differ.** Home size, location and quality are mixed together.
- **The zip-code minimum (30) is a judgment call.** A different threshold would show a different set of zip codes.

## What I would ask the company for

Booking data (which nights were actually booked, and the price paid), so revenue and occupancy can be measured, and the currency.
