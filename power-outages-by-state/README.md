# Power outages by U.S. state, 2025 and 2024

Hours without power, interruptions per customer and average outage length for the 50 states and DC in 2025 and 2024, from EIA Electric Power Annual Table 11.3 (any method), with two battery-sizing columns calculated by Outage Brief.

- **Rows:** 51.
- **Columns:** State, Customers covered by the 2025 figures (%), SAIDI 2025, all events (minutes), SAIDI 2024, all events (minutes), Hours without power, 2025, Hours without power, 2024, Interruptions per customer, 2025 (SAIFI), Interruptions per customer, 2024 (SAIFI), Average outage, 2025 (minutes, CAIDI), Average outage, 2024 (minutes, CAIDI), SAIDI 2025 without major events (minutes), Interruptions 2025 without major events, Battery Wh for a typical fridge through an average 2025 outage (our calculation), Battery Wh for a typical fridge through all of 2024's outage time (our calculation).
- `data.csv`: one row per table row. Each column that has a source is followed by a `<column> source` column with the page it was read on.
- `data.json`: the same rows with the column list, source pages, license and notes.

Notes:
- Source of every EIA figure: https://www.eia.gov/electricity/annual/html/epa_11_03.html (Form EIA-861, any method: IEEE and non-IEEE utilities combined).
- Hours = SAIDI minutes / 60, rounded to one decimal.
- fridge_wh_* columns are calculated by Outage Brief: hours x 52.17 W (ENERGY STAR median certified full-size refrigerator, 457 kWh a year) / 0.85 inverter factor. Planning figures, not measurements.
- U.S. total (not a row): SAIDI 262.6 min in 2025, 611.3 in 2024; SAIFI 1.338 and 1.521; CAIDI 196.3 and 401.9.

Source and latest version: https://outagebrief.com/backup-power/power-outages-by-state/

As of 2026-12-04. License: CC BY 4.0. Credit Outage Brief and link to the page.

Cite as: Outage Brief. Power outages by U.S. state, 2025 and 2024. https://outagebrief.com/backup-power/power-outages-by-state/. Retrieved 2026-12-17.

Embed the live table:

```html
<iframe src="https://outagebrief.com/backup-power/power-outages-by-state/embed/" width="100%" height="640" loading="lazy" title="Power outages by U.S. state, 2025 and 2024, Outage Brief"></iframe>
```
