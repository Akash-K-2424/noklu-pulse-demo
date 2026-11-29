# NoKlu Pulse — portfolio prototype

A compact FMCG analytics and demand-planning dashboard concept for an early-stage functional beverage brand. This is an independent portfolio prototype; all company-like names, products, transactions, inventory counts, reviews, and metrics are synthetic and illustrative. Nothing here represents NoKlu's actual business data.

## Run it

Open `index.html` directly in any modern browser. No build step, external services, packages, or credentials are required. The responsive dashboard includes sales KPIs, a sales trend and directional forecast, SKU performance, inventory coverage alerts, a simple demand plan, and synthetic review sentiment and keyword themes.

## Data and methods

The dashboard is a static front-end mock with representative synthetic figures embedded in the page. Forecast values illustrate a simple moving-average-plus-trend approach; sentiment and keyword counts are illustrative aggregates. They are not calculated from a live or downloadable dataset. `data/sample_sales.csv` is a small, clearly synthetic sample dataset suitable for extending the prototype with a Python analysis or API.

## Suggested next step

For a stronger technical walkthrough, connect the sample CSV to a small Python API, calculate KPIs and forecasts server-side, and replace the static review summary with a transparent baseline sentiment model. Keep the synthetic-data label visible until real, authorized data is supplied.
