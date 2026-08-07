Temperature and CO₂ Data Analysis
This project performs an exploratory data analysis (EDA) and trend analysis on historical climate data, examining the relationship between global temperature anomalies and atmospheric CO₂ concentrations. The goal is to uncover patterns and correlations between these two critical climate indicators over time.

📊 Project Overview
The core of this project is to analyze the long-term trends in global temperature and CO₂ levels, and to explore the statistical relationship between them. By processing and visualizing historical climate data, we can observe the warming trend and the corresponding rise in greenhouse gas concentrations, providing data-driven insights into climate change.

🔬 Key Features & Analysis
Data Collection
Temperature Data: Historical temperature anomalies from 1961-2022 for various countries

CO₂ Data: Monthly atmospheric CO₂ concentration measurements

Data Preprocessing
Reshaping: Converted temperature data from wide to long format for easier analysis

Aggregation: Aggregated monthly CO₂ data to yearly averages for comparison

Cleaning: Filtered numeric columns and handled missing values appropriately

Exploratory Data Analysis (EDA)
Statistical Summary: Computed mean, median, and variance for both datasets

Trend Analysis: Examined patterns and changes over the entire time period

Correlation Assessment: Explored the relationship between CO₂ levels and temperature changes

Data Visualization with Plotly
Interactive Time-Series Plots: Visualized trends with hover tooltips and zoom capabilities

Combined Analysis: Overlaid temperature and CO₂ trends for direct comparison

Customizable Views: Toggle between different trace visibility for focused analysis

🛠️ Technologies Used
Python: Primary programming language

Jupyter Notebook: Interactive development environment

Pandas: Data manipulation and analysis

NumPy: Numerical computations

Plotly: Interactive data visualization

Matplotlib/Seaborn: Supplementary static visualizations

📈 Key Insights
Temperature Trends: Mean temperature anomaly of approximately 0.54°C, with a median of 0.47°C, indicating a warming trend

CO₂ Concentrations: Mean of 180.72 ppm, with high variability (variance of 32,600), showing significant increase over time

Correlation: Visual analysis suggests a strong positive correlation between rising CO₂ levels and temperature increases

🚀 How to Use the Notebook
Clone the Repository:

bash
git clone https://github.com/yourusername/climate-data-analysis.git
cd climate-data-analysis
Install Dependencies:

bash
pip install -r requirements.txt
Run the Analysis:

Open the Untitled.ipynb file in Jupyter Notebook or Jupyter Lab

Run all cells sequentially to reproduce the analysis

📊 Visualizations
The notebook generates several key visualizations:

Temperature Trend: Shows global temperature anomalies over time

CO₂ Trend: Displays the steady rise in atmospheric CO₂

Combined Analysis: Overlays both trends to visualize correlation

Interactive Features:
Hover tooltips showing exact values

Zoom and pan capabilities

Toggle visibility of different traces

📝 Dataset Details
Temperature Data (temperature.csv)
Format: Wide format with country-level data

Columns: Country identifiers (ObjectId, Country, ISO2, ISO3) and yearly columns (F1961-F2022)

Values: Temperature anomalies in degrees Celsius

CO₂ Data (carbon_emmission.csv)
Format: Long format with monthly measurements

Columns: ObjectId, Country, Date (YYYYMM format), Value (ppm)

Values: Atmospheric CO₂ concentration in parts per million

🔄 Future Improvements
□ Add country-specific trend analysis
□ Implement advanced statistical correlation tests
□ Include confidence intervals and uncertainty analysis
□ Add machine learning models for prediction
□ Incorporate additional climate indicators (sea level, ice coverage, etc.)
