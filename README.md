# Conspicuous Consumption and Income Inequality: A Cross-Country Empirical Pilot Study

An applied quantitative economics project investigating how income inequality and per capita income relate to aggregate household consumption and luxury brand search interest across 8 economies.

## Research Questions
1. Does income inequality increase aggregate household consumption propensity across countries?
2. Is luxury brand interest driven primarily by GDP per capita, or do cultural norms and socio-economic status signaling outweigh pure income effects?

## Data & Methodology
- **Sample (8 Economies):**
  - *Low Inequality / High Income Cluster:* Sweden, Norway, Denmark, Germany
  - *High Inequality / Status-Oriented Cluster:* Türkiye, Brazil, South Korea, Italy
- **Macroeconomic Indicators (World Bank Open Data):** GDP per Capita (PPP $), Gini Index, and Household Final Consumption Expenditure (% of GDP).
- **Consumer Perception Proxy (Google Trends):** Composite Luxury Interest Index (0–100) calculated as the 5-year mean relative search interest across four global luxury brands (*Louis Vuitton, Gucci, Rolex, Cartier*).
- **Tools:** Python (`pandas`, `pytrends`, `scipy`, `seaborn`, `matplotlib`).
## Dataset Summary (Latest Available Observations)

| Country | ISO Code | GDP per Capita (PPP $) | Gini Index | Consumption (% GDP) | Luxury Interest Index |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Brazil | BRA | 23,433.29 | 50.3 | 63.44 | 13.25 |
| Denmark | DNK | 83,218.07 | 29.9 | 43.65 | 44.25 |
| Germany | DEU | 75,406.69 | 33.7 | 53.20 | 41.25 |
| Italy | ITA | 62,802.51 | 34.3 | 57.57 | 62.75 |
| Norway | NOR | 104,043.67 | 26.5 | 42.53 | 31.50 |
| South Korea | KOR | 63,124.92 | 32.9 | 48.02 | 10.00 |
| Sweden | SWE | 72,528.89 | 29.3 | 45.98 | 33.50 |
| Türkiye | TUR | 45,288.48 | 43.7 | 54.71 | 18.50 |

## Key Findings
- **Income Inequality Strongly Drives Aggregate Consumption ($r = 0.88, p = 0.004$):** Higher-inequality economies (e.g., Brazil, Türkiye) allocate a significantly larger share of GDP to household consumption compared to egalitarian Nordic economies (e.g., Norway, Sweden), supporting Duesenberry's *Relative Income Hypothesis*.
- **Per Capita Income Alone Does Not Explain Luxury Brand Interest ($r = 0.44, p = 0.274$):** Cultural norms ("quiet luxury" in Nordic countries vs. status signaling in Italy) outweigh pure income elasticity.

![Empirical Results](luxury_consumption_analysis.png)

## Repository Contents
- `CONSPICUOUS CONSUMPTION.pdf` — Two-page academic summary paper with methodology, dataset table, and references.
- `Conspicuous Consumption and Income Inequality Analysis.ipynb` — Python Jupyter Notebook for data processing, correlation analysis, and visualization.
- `luxury_consumption_analysis.png` — High-resolution regression and scatter plots.
