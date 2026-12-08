# PROJECT-LABOUR-FORCE-UNEMPLOYMENT

In-depth data analysis and visualization project exploring trends, demographics, and economic factors influencing labour force participation and unemployment rates.

 ## PROJECT OVERVIEW

Understanding shifts in the labour market is essential for economic planning and policy evaluation. This project examines historical and regional unemployment data to uncover key patterns across demographics, sectors, and timeframes.

## KEY OBJECTIVES

* Analyze overall trends in Labour Force Participation Rate and Unemployment Rate.
* Identify demographic disparities (e.g., age, gender, education level, urban vs. rural).
* Explore correlations between macroeconomic indicators and employment shifts.
* Build clear, actionable visualizations to communicate findings.
  
 ##  DATASET

* Source:https://catalog.data.gov/dataset/local-area-unemployment-statistics-laus-annual-average?from_hint=eyJzb3J0IjoicG9wdWxhcml0eSJ9
* Time Period:1990-2025
* Key Variables:
  * `Region / Country / State`
  * `Year / Quarter`
  * `Labour Force Participation Rate (%)`
  * `Unemployment Rate (%)`
  * `Demographic Breakdown` (Age, Gender, Education, Sector)

 ## EXPLANATION OF DATASET
 
Column 1 (Area Name) : The name of the specific geographic location being tracked.

Column 2 (Area Type) : The classification of that location such as State, Country, Metropolitan area or Sub-country place.

Column 3 (Year)      : The calender year of the recorded statistics (1990-2025)

Column 4 (Month)     : The reporting timeframe; set to `Annual` across all records.

Column 5 (Seasonally Adjusted(Y/N)):Indicates if data is seasonally adjusted (`N` for all rows, meaning unadjusted).

Column 6 (Status):Indicates data revision status (`Final` for all rows).

Column 7 (Labor Force): Total civilian population actively working or seeking employment.

Column 8 (Employment):Total number of employed individuals in the labor force.

Column 9 (Unemployment):Total number of unemployed individuals actively looking for work.

Column 10 (Unemployment Rate):Percentage of the labor force that is unemployed (`(Unemployment / Labor Force) * 100`).

 
## ANALYSING OF DATASET

Track how total labor force, employment levels, and unemployment counts have expanded or 
  contracted over the 36-year period (1990–2025).
* Contrast labor market performance across different geographic classifications
* Pinpoint which specific counties or cities consistently experience the highest 
  and lowest unemployment rates, highlighting structural economic differences across regions.
* Examine the relationship between Labor Force growth and Employment 
  absorption to assess whether job creation keeps pace with population and workforce growth.

## ANALYTICAL WORKFLOW

1.  Data Inspection & Cleaning: Verified schema integrity, confirmed zero null/duplicate entries, and
   standardized string formatting across categorical fields.
2. Statistical Aggregation (Non-Visual):Built multi-era pivot tables (1990–1999, 2000–2009, 2010–2019, 
   2020–2025) and grouped summaries by `Area Type` and `Year` to  measure mean/median rates, dispersion, and year-over-year
   (YoY) employment shifts.
3. Visual Exploration: Developed a 9-chart visualization suite—including line, area, bar, pie, donut, 
   box, violin, scatter, and correlation heatmap plots—to uncover temporal trends,  distribution skews, and  metricrelationships.

   ##  TOOLS AND TECHNOLOGIES USED
  
* Programming Language: Python
* Data Manipulation: Pandas, NumPy
* Data Visualization: Matplotlib, Seaborn
* Environment: Jupyter Notebook

  ## VISUAL EXLORATION
  There are 9 charts included this visualization. Those charts are mentioned below
1. Line chart
2. Pie Chart
3. Bar Chart
4. Donut Chart 
5. Box Plot
6. Heat Map
7. Area Chart
8. Scatter Plot
9. Voilin Plot

    ## EXCECUTIVE SUMMARY

An exploratory analysis of 18,069 annual labor market records across California from 1990 to 2025demonstrates long-term workforce expansion alongside recurring cyclical shocks and stark regional disparities. While statewide employment grew significantly over the 36-year period, unemploymentrecovery and rate stability vary sharply depending on geographic granularity.

## KEY FINDINGS
1.  Steady Long-Term Expansion Despite Cyclical Shocks
2.  Geographic Granularity Reveals Hidden Volatility
3.  Decade-by-Decade Recovery & Recent Cooling

 ## CONCLUSION

   Labor market exhibits strong macro-level resilience and job-absorption capacity over nearly four decades,yet micro-level analysis proves that economic recovery is uneven. Policymakers and workforce planners should rely on county and sub-county metrics rather than statewide averages alone to target structural unemployment in smaller or rural communities.

