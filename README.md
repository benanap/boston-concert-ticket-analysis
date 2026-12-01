# Boston Concert Ticket Explorer

Compares resale ticket prices for three Boston concerts at TD Garden (October 25 to 29, 2026) across balcony and lower-bowl seating. The notebook then recommends an option based on a ticket budget, an upgrade limit, and artist preference.

**Open in Colab:** add the Colab badge here after publishing, pointing to `boston_concert_ticket_explorer.ipynb` in this repo.

## Question

How much does upgrading from balcony to lower bowl cost, and which sampled option fits a fan's budget and artist preferences?

## Data

- 37 resale listing observations collected October 12, 2026, for KATSEYE, John Summit, and Rod Wave.
- Five lowest identified entries per seated tier, plus one GA offer each for John Summit and Rod Wave.
- Prices are per ticket, including fees, before taxes.
- The observations are embedded in the notebook, so no upload is needed.
- Listing URLs and the source spreadsheet link are omitted. The data reflects public resale listings as recorded on October 12, 2026; it is not a complete record of the market.

## Findings

- John Summit has the lowest median upgrade difference: $152.46.
- KATSEYE has the lowest cheapest-option upgrade difference: $129.95.
- Rod Wave has the cheapest sampled lower-bowl entry ($224.25) and the largest median percentage premium (191.1%). A low starting price inflates percentage increases.
- At a $500 ticket budget and a $150 upgrade limit, KATSEYE is the highest-preference eligible option. Raising the upgrade limit to $180 makes John Summit eligible and preferred.

## Two upgrade measures

- **Median difference** compares the median price of each tier.
- **Cheapest-option difference** compares the lowest sampled entry in each tier.

They answer different questions, and the rankings differ, so the metric you choose changes the recommendation.

## Limitations

- These are asking prices, not sales, demand, or optimal prices.
- The data is a historical snapshot from one day. Collection sessions ran at different times on October 12.
- Seat views and individual restrictions are not verified. Missing verification is not evidence of an unobstructed view.
- The sample covers the lowest-priced listings, not the whole market.

## Running

1. Open the notebook in Google Colab.
2. Choose Runtime, then Run all.
3. Use the sliders in section 3 to set your ticket budget, upgrade limit, and artist order.

The notebook imports pandas, matplotlib, and ipywidgets.
