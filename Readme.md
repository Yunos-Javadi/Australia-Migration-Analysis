# Australia Migration Analysis (1982–2024)

This project analyzes Australia's quarterly population change between 1982 and 2024.  
The analysis focuses on two main questions:  
1. What role has Net Overseas Migration (NOM) played in Australia's population change?  
2. How large is the share of NOM compared to Natural Increase in driving population change?

---

## Files Included
- 310102.xlsx → Raw ABS dataset (quarterly population components)  
- Australia_Migration_Data.xlsx → Cleaned dataset (1982–2024)  
- AUS_magration_data_notebook.ipynb → Full Python workflow for data cleaning, analysis, and visualization  
- Australia_NOM.png → Line chart of quarterly NOM and moving average  
- Australia_Share_NOM_PosNeg.png → Area chart showing NOM's share in population change  

---

## Methodology
1. Data extraction from ABS Excel file  
2. Data cleaning: rename columns, convert types, drop invalid rows, filter time range (1982–2024)  
3. Indicator calculation:  
   - Population Change = Natural Increase + NOM  
   - Share of NOM = NOM / Population Change × 100  
4. Export cleaned dataset for reproducibility  
5. Visualization of NOM trends and NOM share in population change  

---

## Data Source
- Australian Bureau of Statistics (ABS)  
- Catalogue: **3101.0 – Australian Demographic Statistics**  
- Direct download: [ABS Data Downloads – National, State and Territory Population](https://www.abs.gov.au/statistics/people/population/national-state-and-territory-population/latest-release#data-downloads-data-cubes)  
- Coverage: 1982–2024
