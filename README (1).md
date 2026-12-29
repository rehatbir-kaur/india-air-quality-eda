# India's Air, 2015–2020: Who Breathes the Worst, When, and Why

Exploratory data analysis of daily air quality across Indian cities, using CPCB data (Kaggle: *Air Quality Data in India 2015–2020*, file `city_day.csv`, 29,531 rows, 26 cities).

## Questions
1. Which cities have the worst air?
2. Which months are the worst?
3. What does Diwali do to the air?
4. What happened during the 2020 lockdown?
5. Which pollutants move together, and which drive AQI?
6. How many days are "Severe" in each city?

## Key findings
- **Delhi is worst:** median AQI **257 ("Poor")** over 1,999 days, then Patna (215), Gurugram (208), Lucknow (198).
- **Winter drives it:** Delhi's median AQI is **384 in November vs 111 in August**. North Indian cities hit "Very Poor" from November to January; Bengaluru and Chennai stay near 100.
- **The day after Diwali is the peak:** Lucknow goes **332 → 472**, Delhi **354 → 452**, and Delhi stays near 450 for a week (2015–2019 medians).
- **Lockdown (25 Mar – 31 May 2020 vs 2019):** AQI **−37%**, PM2.5 **−43%**, NO2 **−43%**, Delhi 224 → 122.5.
- **Traffic, not power plants:** NO2 (vehicles) fell 43% while SO2 (coal plants, industry) fell only **2%**.
- **Dust and smoke drive AQI:** PM10 (r = 0.91) and PM2.5 (r = 0.89) track AQI far more closely than any gas.
- **Weeks of Severe air:** Delhi had **239 Severe days** (AQI > 400) out of 1,999 (12%), Patna 174 (12%). About 38% of their days are Very Poor or worse. Bengaluru, Thiruvananthapuram and Visakhapatnam had **zero** Severe days.

![City ranking](city_aqi_ranking.png)
![Month heatmap](aqi_month_heatmap.png)
![Diwali](diwali_aqi.png)
![Lockdown](lockdown_change.png)
![Pollutant correlation](pollutant_correlation.png)
![Severe days](severe_days.png)

## Cleaning decisions
- Dropped **Xylene** (61% missing). Kept only rows with AQI for AQI analysis.
- Added **AQI_capped** (official scale ends at 500) for charts; original AQI kept.
- **Ahmedabad excluded** from comparisons: its median CO is about 10x any other city, which looks like a sensor issue.
- 773 CO readings of exactly 0 flagged as likely sensor errors.
- Only cities with at least 1,000 days of AQI data are ranked.

## Limitations
- Diwali overlaps with stubble burning and winter onset, so the jump is not all firecrackers.
- Weather in 2020 vs 2019 was not controlled for.
- Cities entered the dataset at different times, so long-run trends across all cities are not compared.
- The correlation heatmap pools all cities and seasons, so part of it is simply "winter makes everything worse".

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn

## Run it
1. Download `city_day.csv` from Kaggle: *Air Quality Data in India (2015–2020)*.
2. Put it next to `india_air_quality_eda.ipynb` and run all cells.
