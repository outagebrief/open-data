# UPS run times by load: 37 home and office models

Minutes of battery run time at 50, 100, 200 and 300 W for 37 UPS models from APC, CyberPower, Eaton and Tripp Lite, copied from each maker’s own runtime chart, with the rated VA, watts and output on battery from the maker’s specifications.

- **Rows:** 37.
- **Columns:** Maker, Model, Rated VA, Rated watts, Output on battery, Minutes at 50 W, Minutes at 100 W, Minutes at 200 W, Minutes at 300 W, Lightest load charted (W), Minutes at the lightest load, Watt-hours delivered at 100 W (our calculation), Every point on the maker’s chart.
- `data.csv`: one row per table row. Each column that has a source is followed by a `<column> source` column with the page it was read on.
- `data.json`: the same rows with the column list, source pages, license and notes.

Notes:
- Each cell’s source is the address in the column after it in the CSV: Tripp Lite runtime chart and spec sheet PDFs (assets.tripplite.com), CyberPower product pages (the data drawn by each page’s runtime chart), APC Back-UPS and Back-UPS Pro brochures (download.se.com), Eaton runtime graph pages (eg.eaton.com). All read 15 December 2026.
- Minutes are copied unchanged. A blank means the maker does not chart that exact load; we do not fill gaps by estimating between points. Every charted point is in the last column.
- APC charts 10, 40, 80 and 180 W (Back-UPS) and 40, 79, 119, 240 and 335 W (Back-UPS Pro), so its rows have no 50, 100, 200 or 300 W figure. APC gives router-load times in hours (2.3, 4.3, 5.9); they are converted to minutes.
- Eaton’s runtime graph pages give no VA, watt or waveform figure, and Eaton’s product pages refused our reader, so those cells are blank.
- wh_at_100w is our calculation: 100 W x minutes at 100 W / 60, rounded. It is the energy the chart says reaches your devices, not the battery’s size.
- Makers’ figures are for new, fully charged batteries. CyberPower calls its curve approximate; Eaton says actual runtime may vary +/- 15%. Older batteries give less.
- Not covered: models with extended battery packs (except where named in the text), rack-mount and three-phase units, and whether a model is in stock. A chart on a maker’s site does not show that the model is still sold.

Source and latest version: https://outagebrief.com/battery-backup-ups/ups-run-times-by-load/

As of 2026-12-15. License: CC BY 4.0. Credit Outage Brief and link to the page.

Cite as: Outage Brief. UPS run times by load: 37 home and office models. https://outagebrief.com/battery-backup-ups/ups-run-times-by-load/. Retrieved 2026-12-17.

Embed the live table:

```html
<iframe src="https://outagebrief.com/battery-backup-ups/ups-run-times-by-load/embed/" width="100%" height="640" loading="lazy" title="UPS run times by load: 37 home and office models, Outage Brief"></iframe>
```
