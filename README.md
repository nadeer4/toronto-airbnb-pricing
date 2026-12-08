# Toronto Airbnb Pricing: Occupancy, Revenue and Seasonal Strategy for Hosts

How much should a Toronto Airbnb host charge, and how much should prices change with the seasons? This project follows 99 Toronto listings over 12 months (Nov 2025 – Oct 2026), from raw AirROI data through a documented cleaning pipeline, an analysis of four questions, and an interactive **Power BI dashboard**. It ends with practical pricing guidance for hosts.

**Author:** Romaisa Nadeem · *Originally developed for a graduate course in data management and visualization.*

**Tools:** Python (pandas, NumPy, Matplotlib) · Power BI Desktop

![Power BI dashboard](dashboard/dashboard.png)

## The question

> How do nightly prices, occupancy and **RevPAR** (revenue per available night) vary across months, stay lengths, property types and locations, and what does this mean for hosts setting a baseline price and seasonal adjustments?

RevPAR is the main outcome because it balances price and occupancy: a host can fill every night by charging too little, or charge a lot and sit empty. Toronto treats stays under 28 nights as short-term rentals with their own rules, so **short-term and mid-term listings are always analysed separately**.

| # | Question | Type |
|---|---|---|
| Q1 | How do occupancy, prices and RevPAR change month to month? | Descriptive |
| Q2 | Can listings be grouped into comparable pricing segments, and how do they perform? | Segmentation |
| Q3 | Within the same month, how is price associated with occupancy and RevPAR? | Associational (not causal) |
| Q4 | How do locations compare in busy vs. quiet months? | Descriptive |

## Key findings

**Q1: Short-term listings are strongly seasonal; mid-term prices barely move.**

![Monthly trends](charts/q1_monthly_trends.png)

| | Short-term: Low months (Nov–Feb) | Short-term: High months (May–Aug) | Mid-term: Low | Mid-term: High |
|---|---|---|---|---|
| Occupancy | 26% | 63% | 22% | 39% |
| Median listed rate | $222 | $296 (+33%) | $101 | $106 (+5%) |
| Average RevPAR | $62 | $210 (**+235%**) | $21 | $46 (+119%) |

June is a one-off peak for short-term listings, with a median listed rate of $400 vs. $250 in May.

**Q2: Size pays off for short-term rentals but not for mid-term ones.**

![RevPAR by segment](charts/q2_revpar_by_segment.png)

- **Short-term entire homes with 2+ bedrooms** earn about twice any other segment ($201 RevPAR).
- **Short-term private rooms** earn almost as much as 1-bedroom units ($91 vs. $99) at about half the price, because they fill more nights (55% vs. 37%).
- **Mid-term:** a second bedroom adds little ($35 vs. $32).
- **Cross-check:** per-listing RevPAR matches AirROI's own 12-month figure (rank correlation 0.98).

**Q3: Pricier listings fill fewer nights but still earn more per night.**

![Price quartiles](charts/q3_price_quartiles.png)

Within the same month, the cheapest quarter of short-term listings had 58% occupancy vs. 38% for the priciest, yet RevPAR rose from $71 to $231. The price–occupancy correlation was negative in all 12 months for short-term listings. This is an association, not cause and effect: pricier listings also tend to be larger or better.

**Q4: Location matters most for short-term hosts in summer.**

![RevPAR by zone](charts/q4_zone_revpar.png)

- **Short-term RevPAR by zone:** Core (under 2.5 km from Union Station) $155, Inner $138, Outer $95.
- **Summer price rise:** +59% in Core but only +10% in Outer, where summer gains came from more booked nights instead.
- **Mid-term:** zone differences are small ($26–$35).
- **Comparability check:** zones hold different mixes of listings, so they are compared only within each stay segment.

## How reliable are the findings?

Ten key results were re-run four times: without listings that had filled-in values, without listings blocked over 180 nights, without very-high-revenue months, and with full-year listings only.

| Finding | Holds in every check? |
|---|---|
| Summer RevPAR rises (both segments); short-term prices rise more than mid-term | ✅ Firm |
| Pricier short-term listings fill fewer nights but earn more per night | ✅ Firm (the size of the RevPAR gap is not: $44–$183) |
| Short-term 2+ bedroom homes are the top segment | ✅ Firm |
| Zone rankings; mid-term best size group; mid-term price–occupancy gap | ⚠️ Tentative: each changes in at least one check |

## Recommendations for hosts

| Recommendation | Confidence |
|---|---|
| Set your baseline price from your own segment, not all of Toronto (medians range from $68 to $450). | Medium |
| Short-term: raise prices for May–August, and plan June as a separate peak. | Firm |
| Mid-term: test a small summer increase, and focus on filling the low months. | Firm trend; the increase is untested |
| Don't cut prices only to fill nights. Well-booked, low-priced short-term listings may be able to charge more. | Firm direction; size uncertain |
| Short-term hosts near downtown can use a larger summer increase than outer hosts. | Tentative |
| Mid-term hosts shouldn't expect much extra revenue from size or location. | Tentative |

## The pipeline

| Step | Notebook | What it does |
|---|---|---|
| 1 | `01_clean.ipynb` | 13 documented cleaning decisions (D1–D13). Highlights below. |
| 2 | `02_transform.ipynb` | Builds analysis variables (season, RevPAR, demand period, amenity flags, distance from Union Station and zones), rounds coordinates, and joins the tables with row-count checks |
| 3 | `03_analysis.ipynb` | Answers Q1–Q4 and runs the robustness checks; writes 19 result tables (`outputs/`) and 6 charts (`charts/`) |

Highlights of the cleaning step (`01_clean.ipynb`):
- **Read the listings file correctly.** With default settings, 18 of 100 listings are silently lost.
- **Check that AirROI's numbers add up:** booked + vacant nights = days in the month, and revenue = nights × rate.
- **Use one currency.** USD copies were dropped and CAD kept.
- **Keep true blanks blank.** A month with no bookings has no booked rate, so it isn't filled with $0.
- **Flag instead of hiding.** Filled-in values and outliers are flagged, not silently imputed or deleted.
- **Protect privacy.** Host IDs are replaced with anonymous codes, and host names, listing titles and photos are removed. Results are logged in `outputs/cleaning_log.csv`.

The **Power BI dashboard** (`dashboard/Airbnb_Toronto_Dashboard.pbix`) has:
- one page, with a *Show* switch between RevPAR, occupancy and median listed rate,
- filters for stay segment, property type, zone and demand period,
- one visual per question, plus the zone comparability check.

A host can filter to listings like theirs to get a baseline price and a seasonal range.

## Repository structure

```
├── 01_clean.ipynb                  # Step 1: cleaning (needs the raw files, see Data)
├── 02_transform.ipynb              # Step 2: new variables and joining
├── 03_analysis.ipynb               # Step 3: Q1–Q4 and robustness checks
├── data/
│   └── final/
│       ├── listing_month.csv       # one row per listing per month (1,138 rows)
│       └── listings_final.csv      # one row per listing (99 rows)
├── outputs/                        # 19 result tables + cleaning log
├── charts/                         # 6 charts from the analysis
├── dashboard/
│   ├── Airbnb_Toronto_Dashboard.pbix
│   └── dashboard.png
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/toronto-airbnb-pricing.git
cd toronto-airbnb-pricing
pip install -r requirements.txt
jupyter notebook 03_analysis.ipynb   # runs from data/final, under a minute
```

- **Analysis:** `03_analysis.ipynb` runs directly from the prepared tables included in `data/final/`.
- **Cleaning steps:** to re-run Steps 1–2, download the two raw files from AirROI into `data/raw/` (see Data).
- **Dashboard:** open the `.pbix` file in Power BI Desktop. The dashboard computes RevPAR as total revenue ÷ total available nights, so a few values differ from the notebook by about $1.

## Data

Source: the [AirROI Data Portal](https://www.airroi.com/data-portal/markets/toronto-canada), Toronto market: *Listings Data* (100 listings × 75 columns) and *Past Calendar Rates* (1,138 listing-months × 14 columns).

- **Raw files are not included.** The raw listings file contains host names, listing titles, photos and exact locations, and is excluded from the repository (`data/raw/` and `data/interim/` are git-ignored). The included tables contain no names, and their coordinates are rounded to about 100 m.
- **Occupancy and revenue are estimates.** AirROI estimates them from public listing and calendar data; revenue excludes cleaning fees.
- **The sample is not random.** The 100 listings are a non-random sample (about 0.9% of Toronto's active listings), so the findings describe this sample. All results are associations, not causal effects.
