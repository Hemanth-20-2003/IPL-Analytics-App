# IPL-Analytics-App

A comprehensive data analysis project exploring Indian Premier League (IPL) cricket statistics using Python libraries including NumPy, Pandas, and Matplotlib.

## Project Overview

This project provides in-depth analysis of IPL cricket data across multiple dimensions, including player performance metrics, team statistics, and trend analysis over seasons. The analysis is organized into three focused Jupyter notebooks, each utilizing different Python data manipulation and visualization tools.

## Project Structure

```
IPL-Analytics-App/
├── ipl_numpy.ipynb                 # NumPy-based analysis
├── ipl_pandas.ipynb                # Pandas-based analysis
├── ipl_trend_analysis_final.ipynb  # Trend analysis over seasons
└── README.md                       # This file
```

## Notebooks

### 1. **ipl_numpy.ipynb** - NumPy Analysis
Performs IPL dataset analysis using NumPy library for efficient array operations:
- **Top Batters**: Identifies and ranks the top 5 batsmen by total runs scored
- **Strike Rates**: Calculates strike rates (runs per ball) for all batters
- **Bowling Economy**: Analyzes bowler performance metrics
- **Data Operations**: Demonstrates vectorized operations and array indexing

**Key Features:**
- Loads `deliveries.csv` and `matches.csv` data
- Uses `np.unique()` for unique value extraction
- Implements vectorized computation without explicit loops
- Calculates aggregate statistics efficiently

### 2. **ipl_pandas.ipynb** - Pandas Analysis
Comprehensive IPL match analysis using Pandas DataFrame operations:
- **Data Cleaning**: Handles missing values and normalizes data
- **Data Merging**: Combines deliveries and matches datasets
- **Aggregation Queries**: Groups data by various dimensions
- **Performance Metrics**: Calculates strike rates and economy rates
- **Top Performers**: Identifies top batters and bowlers

**Key Features:**
- Missing value treatment with strategic imputation
- Column standardization and renaming
- DataFrame merges and left joins
- GroupBy operations for multi-level aggregation
- Comprehensive player statistics

### 3. **ipl_trend_analysis_final.ipynb** - Trend Analysis
Analyzes how average first and second innings scores have evolved season by season:
- **Season-wise Trends**: Tracks scoring patterns across IPL seasons
- **Team Analysis**: Per-team trend visualization and comparison
- **Data Normalization**: Standardizes team and venue names for consistency
- **Visualization**: Creates styled charts with dark theme for presentation

**Key Features:**
- Team name consolidation (e.g., Delhi Daredevils → Delhi Capitals)
- Venue name normalization for data consistency
- Season-based grouping and averaging
- Matplotlib visualization with custom styling

## Data Files Required

The project requires two CSV files in the working directory:
- **deliveries.csv**: Ball-by-ball delivery data containing batter, bowler, runs, and match details
- **matches.csv**: Match-level information including teams, winner, venue, date, and player of match

## Key Analyses Performed

| Analysis | Notebook | Method |
|----------|----------|--------|
| Top 5 Batters | NumPy | Array sorting and indexing |
| Strike Rates | NumPy/Pandas | Runs ÷ Balls × 100 |
| Economy Rates | Pandas | Runs Conceded ÷ Overs |
| Trend Analysis | Pandas/Matplotlib | Season-wise averaging |
| Data Quality | Pandas | Missing value assessment |

## Requirements

- Python 3.7+
- NumPy
- Pandas
- Matplotlib

## How to Use

1. Ensure `deliveries.csv` and `matches.csv` are in the same directory as the notebooks
2. Open any notebook in Jupyter/JupyterLab
3. Run cells sequentially to execute the analyses
4. View outputs, tables, and visualizations inline

## Notes

- Data cleaning and normalization are crucial for accurate analysis
- Team names have been standardized to handle franchise rebranding over IPL seasons
- Venue names are normalized to consolidate stadium data
- All analyses use vectorized operations for optimal performance