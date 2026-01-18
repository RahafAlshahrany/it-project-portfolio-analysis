# IT Project Portfolio Analysis (PMO Style)

End-to-end portfolio analysis using Python to evaluate project value, delivery health, and governance signals.

## What’s inside
- Portfolio KPIs (Cost, Benefit, Completion)
- Status analysis (Completed / In Progress / On Hold / Cancelled)
- Benefit-to-Cost ratio analysis
- SPI & CPI indicators (Proxy, due to limited EVM fields)
- Executive Insights & Recommendations

## Tools
- Python (Pandas)
- Matplotlib
- Google Colab

## Dataset
PMO  Projects Dataset (CSV uploaded in this repository)

## Note on SPI/CPI
The dataset doesn’t include full Earned Value Management time-series fields (PV and AC).
- CPI (Proxy) = EV% derived from Completion%
- SPI (Proxy) = EV% / Planned% (time-based), using Start/End dates and the Year/Month snapshot


