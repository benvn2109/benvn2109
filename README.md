# Hi, I'm Vu 👋

**Data Science student at Deakin University, Melbourne** — final years of a Bachelor of Data Science (2024–2027), building end-to-end analytics projects and looking for an internship or graduate role.

I like problems where the answer changes what someone does on Monday: not just *what happened*, but *what to do about it*.

🔗 **[Full portfolio with write-ups →](https://datascienceportfol.io/benvn2109)**

---

## 🛠️ What I work with

| | |
|---|---|
| **Languages & querying** | Python (pandas, NumPy), SQL (MySQL, Snowflake, DuckDB) |
| **Visualisation & BI** | Power BI (DAX), Tableau, Streamlit, Plotly, Excel (PivotTables, Power Query, INDEX/MATCH), Matplotlib, Seaborn |
| **Working methods** | Data modelling (medallion architecture), data quality testing, data cleaning & consolidation, exploratory analysis, dashboard design, business recommendation |

---

## 📊 Selected projects

### Airline Analytics: End-to-End Flight Data Pipeline · Snowflake, dbt, Airflow

![Airline Analytics](assets/airline_project.png)

Airline Analytics Pipeline

An automated ELT pipeline that pulls daily flight data for six international airports (New York, London, Paris, Tokyo, Dubai, Sydney) from the OpenSky Network API. Airflow, running in Docker, loads it raw into Snowflake. dbt then models it through bronze, silver and gold layers: deduplication with window functions, surrogate keys, airport and airline dimensions from seed files, and tests on every layer. A Streamlit dashboard sits on top for an airport operations director.

What I found: the hardest part was the data, not the tooling. Repeated DAG runs duplicated flights, connecting airports came through with no names, and some records showed circular or 16-hour-plus flights, each handled in the silver layer or flagged by tests. Over a 7-day backfill, Tokyo Haneda ranked first of the six with 1,309 average daily movements against a peer average of 1,043, and spent 7 hours a day above 85% of its peak capacity, which points to off-peak slot incentives rather than more gates.

`Snowflake` · `dbt` · `Apache Airflow` · `Docker` · `Python` · `SQL` · `Streamlit` · `Data modelling` · `Data quality testing`

---

### Digital Marketing Strategy Analysis · SQL

![Digital Marketing Strategy Analysis](assets/sql-project.png)

Analysed 99,093 US web sessions from the Google Merchandise Store to work out where the marketing budget should go. The dataset had no usable session key, so I built one from visitor and visit IDs and resolved the midnight-boundary duplicates that created, then used window functions and CASE aggregations to measure bounce, conversion and revenue by channel, device, day and region.

**What I found:** mobile drove 24% of sessions but only 5% of the $373K revenue — a checkout problem, not an acquisition problem. Referral traffic converted at 6.6% against a 32.5% site-wide bounce rate, while affiliates bounced at 51% and converted once in 779 sessions. 79% of visitors never returned.

`SQL` · `Window functions` · `CTEs` · `Data cleaning` · `Channel analysis`

---

### LCK 2024–2026 Match Analysis · Python, DuckDB, Power BI

![LCK 2024–2026 Match Analysis](asssets/lck_project_banner.png)

An end-to-end analysis of every game played by teams in the LCK, Korea's top League of Legends league, from 2024 to 2026: 2,107 games across domestic play, Riot international events and invitationals. I converted Oracle's Elixir match data to Parquet, cleaned it in pandas (tagging each game as domestic, Riot international or third-party, and each opponent as LCK or not), and analysed it with DuckDB SQL. The results feed a Power BI dashboard built on a star schema with DAX measures and dependent slicers. I also built a player impact score: each player's stats compared only with others in the same position, as z-scores, scaled to a score out of 10.

What I found: Gen.G led the league at 72.7%, but the gap is closing: their win rate fell from 78.5% to 67.9% over three seasons while the bottom teams climbed. LCK teams won 69% of games against other regions at MSI, Worlds and First Stand. Gold lead at 15 minutes and baron control tracked team win rate almost perfectly (r ≈ 0.98), while first blood barely mattered (0.42). What really separated the top three teams was comebacks: they won 43% of games when behind at 15 minutes, against 23% for everyone else.

`Python` · `pandas` · `DuckDB` · `SQL` · `Parquet` · `Power BI` · `DAX` · `Data modelling` · `Statistical analysis`

### Optimal Stock Level Analysis · Python

![Optimal Stock Level Analysis](assets/python-project.png)

Consolidated six inventory datasets — opening and closing stock, purchases, sales, invoices, vendor pricing — into a single product-level table in pandas, validating the merge by reconciling on-hand totals against the source files before trusting any of it. Then built a reorder model: average daily sales and supplier lead time per product, feeding a Reorder Point, with EOQ for anything that had fallen below it.

**What I found:** the framing was backwards. Only 3 of the 20 best-selling products were at risk of stockout — the other 17 were carrying stock well above what demand and lead time justified, one at nearly nine times its reorder point. The discrepancy analysis also surfaced individual products with six figures of stock unaccounted for.

`Python` · `pandas` · `NumPy` · `Data consolidation` · `Inventory modelling (ROP & EOQ)`

---

### Executive Sales Performance Dashboard · Tableau

![Executive Sales Performance Dashboard](assets/tableau-project.png)

A parameter-driven KPI dashboard for a European tech retailer. Two parameters — year and metric — let one set of views serve four measures, with CASE calculations swapping the active metric and paired current/prior-year aggregations feeding KPI tiles that colour themselves on performance. A choropleth map of Europe doubles as a filter for the whole view.

**What I found:** sales grew 36.2% and profit 30.9%, but the customer base grew only 6.0% against a 26.7% rise in orders. The growth came from existing customers buying more often, which points at retention rather than acquisition spend.

`Tableau` · `Parameters` · `Calculated fields` · `Dual-axis charts` · `Choropleth mapping` · `Dashboard actions`

---

### Financial Performance Dashboard · Excel

![Financial Performance Dashboard](assets/excel-project.png)

A consulting firm's financial models lived in separate country-level files, so nobody could see the business as a whole. I consolidated eight years of revenue, gross profit and EBITDA across two countries, three service lines and two customer segments using INDEX/MATCH and VLOOKUP, then built the reporting layer with PivotTables, PivotCharts and slicers.

**What I found:** a healthy 60% gross margin collapsing to a 16% EBITDA margin — overheads, not cost of sales, were the problem. Marketing generated the most revenue and gross profit but the thinnest EBITDA margin of the three service lines.

`Excel` · `PivotTables` · `Power Query` · `INDEX/MATCH` · `Financial analysis` · `Dashboard design`

---

## 📫 Get in touch

- **Portfolio:** [datascienceportfol.io/benvn2109](https://datascienceportfol.io/benvn2109)
- **LinkedIn:** https://www.linkedin.com/in/benvunguyen/
- **Email:** benvn2109@gmail.com

Based in Melbourne, Australia 🇦🇺 — open to internship and graduate opportunities in data analytics, BI, data engineering and data science.
