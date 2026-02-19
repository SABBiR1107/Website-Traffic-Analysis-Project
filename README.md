# Website Traffic Analysis Project

## Overview
This project analyzes website traffic data to understand user behavior, conversion patterns, and the effectiveness of different traffic sources. The analysis includes performance metrics, visualizations, and correlation studies to identify key drivers of conversions.

## Dataset
- **File**: `website_traffic.csv`
- **Total Records**: 2000+ sessions
- **Columns**:
  - Page Views
  - Session Duration
  - Bounce Rate
  - Traffic Source (Organic, Social, Paid, Direct, Referral)
  - Time on Page
  - Previous Visits
  - Conversion Rate

## Project Structure
```
├── README.md                 # Project documentation
├── traffic_analysis.ipynb    # Main analysis notebook
└── website_traffic.csv       # Traffic data dataset
```

## Features & Analysis

### 1. **Overall Performance Metrics**
- Average Page Views per session
- Average Session Duration
- Overall Website Conversion Rate

### 2. **Traffic Source Performance Analysis**
- Breakdown of metrics by traffic source:
  - Average Page Views
  - Average Session Duration
  - Bounce Rate
  - Conversion Rate
- Identifies which traffic sources drive the highest conversions

### 3. **Visualizations**
- **Conversion by Traffic Source**: Bar chart comparing conversion rates across channels
- **Session Duration vs Bounce Rate**: Scatter plot showing relationship between session length and user bounce behavior
- **Conversion Rate by Page Views**: Line chart displaying how conversion improves with more page views
- **Conversion Rate by Previous Visits**: Analysis of returning customers vs new visitors
- **Correlation Heatmap**: Visual representation of relationships between all numerical variables

### 4. **Correlation Analysis**
- Statistical analysis of relationships between:
  - Session Duration and Conversion Rate
  - Page Views and Conversion Rate
  - Bounce Rate and Conversion Rate
  - Previous Visits and Conversion Rate

### 5. **KPI Dashboard Metrics**
- Total sessions analyzed
- Average engagement metrics
- Overall conversion performance

## Key Insights
- **Returning Visitors**: Users with previous visits show different conversion patterns
- **Page Views Impact**: More pages viewed generally correlates with higher conversion rates
- **Session Duration**: Longer sessions typically indicate higher engagement
- **Traffic Source Effectiveness**: Different channels have varying conversion efficiencies
- **Bounce Rate**: Lower bounce rates correlate with better conversion outcomes

## How to Run
1. Ensure Python and required libraries are installed:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

2. Open the Jupyter notebook:
   ```bash
   jupyter notebook traffic_analysis.ipynb
   ```

3. Run all cells to generate analysis and visualizations

## Requirements
- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn

## Output
The analysis generates:
- Summary statistics in console output
- Multiple visualization charts (bar, scatter, line, heatmap)
- Correlation matrix for statistical relationships
- Performance metrics breakdown by traffic source

## Use Cases
- Marketing team: Optimize traffic source allocation
- Product team: Identify low-friction user journeys
- Analytics team: Monitor key performance indicators
- Business stakeholders: Track conversion efficiency by channel
