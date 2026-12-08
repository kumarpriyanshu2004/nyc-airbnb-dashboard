# NYC Airbnb: The 30-Night City

An interactive dashboard exploring how New York City's short-term rental regulations reshaped the Airbnb market. Built with real listing data from June 2025.

**[View Live Dashboard](https://kumarpriyanshu2004.github.io/nyc-airbnb-dashboard/)**

---

## What This Explores

NYC's Local Law 18 effectively pushed most Airbnb hosts to require 30-night minimum stays. This dashboard investigates the pricing consequences across boroughs and neighborhoods using 21,690 priced listings.

### Key Findings

- **81% of NYC Airbnb listings** now require stays of 30 nights or longer
- Short-stay listings charge a **61% higher** nightly median than long-stay ones
- Manhattan's average price ($1,120) is **4.9x its median** ($228) due to luxury outliers — headline averages are misleading
- Prices vary **6x within the same borough** — Tribeca ($490) vs Washington Heights ($76), both in Manhattan

## Dashboard Sections

| Section | Analytical Move | What It Shows |
|---------|----------------|---------------|
| Short vs Long Stay | Compare | Nightly price gap between sub-30 and 30+ night listings |
| Borough × Room Type | Break Down | How room type and location interact on price |
| Mean vs Median | Re-measure | Luxury listings inflating borough averages |
| Neighborhood Rankings | Find Exceptions | Which neighborhoods break the borough-level pattern |
| Comparison Tool | Interactive | Head-to-head neighborhood price comparison |

## Data

- **Source:** [Inside Airbnb](http://insideairbnb.com/get-the-data/) — New York City listings, June 4, 2025
- **License:** Creative Commons Attribution 4.0
- **Records:** 36,587 total listings, 21,690 with valid nightly prices
- **Scope:** All five boroughs. Listings without a price are excluded. Outliers retained.

## Tech Stack

- **Vanilla HTML/CSS/JS** — no build tools, no frameworks
- **Plotly.js** — interactive charts with hover tooltips
- **Responsive design** — works on desktop and mobile
- **Single-file deployment** — one `index.html`, zero dependencies to install

## Run Locally

```bash
git clone https://github.com/kumarpriyanshu2004/nyc-airbnb-dashboard.git
cd nyc-airbnb-dashboard
open index.html
```

No server needed. Open the file directly in any modern browser.

## Methodology

All dollar figures are **median nightly asking prices** in USD unless labeled as mean. Medians are used because the price distribution is heavily right-skewed. The 30-night threshold for short-stay vs long-stay classification uses each listing's stated minimum nights. Neighborhood groupings follow Inside Airbnb's definitions. This is a point-in-time snapshot, not a trend analysis.

**Limitations:** Asking prices are not transaction prices. Listings with no bookings may set unrealistic prices. The dataset does not include hotel comparison data or historical pricing.
