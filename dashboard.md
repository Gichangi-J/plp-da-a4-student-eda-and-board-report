# Duka Electronics Looker Studio Dashboard

**Status: publication required.** A public Looker Studio URL and screenshots cannot be generated without access to the owner's Google account. Add the real published URL and screenshots before submission; do not leave this as a placeholder at final submission.

## Recommended dashboard contents
1. Scorecards: Total Revenue (KES), Orders, Units Sold and Average Order Value.
2. Time series: monthly Revenue (KES), using `order_date`.
3. Breakdowns: Revenue by Branch, Product and Channel.
4. Filter controls: Date range, Branch, Product and Channel.
5. Use readable mobile layout, clear insight titles, KES units and consistent number formatting.

## Publish steps
1. Upload `duka_sales.csv` to Google Sheets or connect it as a data source in Looker Studio.
2. Create a calculated field: `Revenue = quantity * unit_price`.
3. Build the scorecards, time series, breakdowns and filters listed above.
4. Use Share → Manage access to enable viewing by anyone with the link, subject to your Google Workspace policy.
5. Test the published URL in an incognito/signed-out browser.
6. Add two genuine screenshots to `dashboard_screenshots/`:
   - `overview.png`: scorecards and monthly trend.
   - `breakdowns_filters.png`: branch/product/channel charts and filter controls.

## Published dashboard
[**Public Looker Studio URL:** ADD_REAL_PUBLIC_URL_HERE](https://datastudio.google.com/reporting/e164e709-f687-4db1-bdbd-83c468ef27b9)
