# US 2020 Election Analysis

## Project Overview
This project explores voting behavior in the 2020 US Presidential Election using data visualization techniques in Tableau.

Rather than simply presenting results, the analysis focuses on uncovering patterns in political alignment, regional differences, and demographic influence on voting outcomes.

The goal was to explore voting patterns across states, focusing on:
- Party dominance by state
- Urban vs rural voting behavior
- Swing state dynamics
- Demographic influence on voting trends

## Tableau Dashboard
View the interactive dashboard here:
https://public.tableau.com/views/US_2020-Election_Analysis/US2020PresidentialElectionDataAnalysisandInsights?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

This interactive dashboard provides a comprehensive view of the 2020 US Election, enabling exploration of voting patterns, demographic influences, and regional political trends.

Key features:
- State-level vote distribution analysis
- Urban vs rural voting comparisons
- Swing state margin visualization
- Demographic correlation insights

## Data Source

The dataset includes county-level voting data from the 2020 US Presidential Election, combined with demographic and historical indicators such as:

- Population density
- Median income
- Education levels
- Historical voting trends

The data was cleaned and structured to enable comparative analysis across states and regions.

## Key Insights
- Republican dominance is more pronounced in rural regions, indicating a strong geographic divide in political alignment.
- Democratic support shows a strong positive correlation with population density, suggesting urban concentration plays a significant role in political behavior.
- Swing states exhibit significantly tighter vote margins, highlighting their strategic importance in election outcomes.
- Demographic factors such as income and education display measurable correlations with voting patterns across states.

## Visualizations

The following visualizations highlight the key analytical findings from the dataset:

### Main Dashboard
![Main Dashboard](Images/Main_Dashboard.png)

### Demographic Analysis
![Demographic Analysis](Images/demographic_analysis.png)

### Party Win Count
![Party Win Count](Images/party_win_count.png)

### Swing States
![Swing States](Images/swing_states.png)

### Urban vs Rural
![Urban vs Rural](Images/urban_rural.png)


## Project Structure
- `Data/` — cleaned primary and historical voting datasets (CSV)
- `Notebooks/` — Jupyter notebooks for EDA and analysis
- `Images/` — exported dashboard visuals
- `Presentation/` — slides and stakeholder summary
- `Reports/` — written findings and analysis reports



## Tools & Technologies
- Python (Pandas, Jupyter Notebook) — data cleaning and exploratory analysis
- Tableau Public — interactive dashboard and visualization



## How to Run
1. Clone this repository
2. Install dependencies: `pandas`, `jupyter`, `matplotlib`/`seaborn` (if used)
3. Open `Notebooks/ElectionVIZ_Project- EDA.ipynb` in Jupyter to see the exploratory analysis
4. Open `Notebooks/ElectionVIZ_Project.ipynb` for the main analysis
5. Raw and cleaned data files are located in `Data/`


## License
This project is licensed under the terms specified in the LICENSE file.


## Contact
For questions, reach out via GitHub issues.
