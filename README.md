# Sales Forecasting Dashboard - Superstore Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Prophet](https://img.shields.io/badge/Prophet-Latest-orange)](https://facebook.github.io/prophet/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Ready-yellow)](https://powerbi.microsoft.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📊 Project Overview

End-to-end predictive analytics solution that forecasts retail sales using historical Superstore data (2014-2017, 9,994 transactions). This project implements time series forecasting using Facebook Prophet and creates Power BI-ready datasets for interactive dashboard visualization.

### Key Features

- ✅ **Comprehensive EDA**: Deep analysis of sales trends, seasonality, and patterns
- ✅ **Time Series Forecasting**: 24-month predictions using Facebook Prophet
- ✅ **Segmented Models**: Separate forecasts for regions and categories
- ✅ **Confidence Intervals**: 95% prediction intervals for risk assessment
- ✅ **Power BI Integration**: Export-ready datasets with historical + forecast data
- ✅ **Business Insights**: Actionable recommendations based on data analysis

---

## 🎯 Business Problem

Retail businesses need to:
1. **Predict future sales** for inventory planning
2. **Identify seasonal patterns** for marketing optimization
3. **Analyze performance** by region and category
4. **Make data-driven decisions** with confidence intervals
5. **Visualize trends** in interactive dashboards

---

## 📁 Project Structure

```
FUTURE_ML_01/
│
├── data/
│   ├── Sample - Superstore.csv              # Original dataset (9,994 transactions)
│   └── powerbi_exports/                     # Generated forecast files
│       ├── master_sales_forecast.csv        # Combined dataset (recommended)
│       ├── overall_sales_forecast.csv       # Overall sales predictions
│       ├── regional_sales_forecast.csv      # Regional breakdowns
│       ├── category_sales_forecast.csv      # Category breakdowns
│       └── sales_forecasts_complete.xlsx    # Excel file with all sheets
│
├── notebooks/
│   └── sales_forecasting_clean.ipynb        # Main analysis notebook
│
├── dashboards/
│   ├── Sales_Forecasting_ Dashboard.pbix    # Power BI dashboard file
│   └── screenshots/                         # Dashboard screenshots
│
├── README.md                                # This file
└── requirements.txt                         # Python dependencies
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab
- Power BI Desktop (for dashboard creation)

### Installation

1. **Clone or download this repository**

2. **Install required Python packages**:

```bash
pip install numpy pandas matplotlib seaborn prophet scikit-learn openpyxl
```

Or install from requirements file:

```bash
pip install -r requirements.txt
```

3. **Run the Jupyter Notebook**:

```bash
jupyter notebook notebooks/sales_forecasting_clean.ipynb
```

4. **Execute all cells** to generate forecasts and export files (already completed)

---

## 📈 Methodology

### 1. Data Preparation & EDA
- Load Superstore dataset (9,994 transactions, 2014-2017)
- Clean and preprocess data
- Analyze sales trends by Region, Category, and Segment
- Identify seasonality patterns (strong Q4 holiday effect)

### 2. Feature Engineering
- **Time Features**: Month, Quarter, Year, Day of Week
- **Lag Features**: Previous 1, 2, 3, 6, 12 months sales
- **Rolling Averages**: 3, 6, 12-month moving averages
- **Seasonal Indicators**: Holiday season, Q4 flags
- **Business Metrics**: Profit margin, discount impact

### 3. Model Training & Forecasting
- **Algorithm**: Facebook Prophet (recommended for retail time series)
- **Models Built**:
  - Overall sales forecast
  - 4 regional models (West, East, Central, South)
  - 3 category models (Technology, Furniture, Office Supplies)
- **Forecast Horizon**: 24 months (2018-2019)
- **Confidence Level**: 95% prediction intervals

### 4. Model Evaluation
- **Metrics**: MAE, RMSE, MAPE, R²
- **Validation**: Historical fit analysis
- **Performance**: Visual comparison of actual vs predicted

### 5. Export for Power BI
- Structured CSV/Excel files with:
  - Date, Actual Sales, Forecasted Sales
  - Upper and Lower Confidence Bounds
  - Region, Category, Segment dimensions
  - Historical vs Forecast flags

---

## 📊 Key Findings

### Sales Performance
- **Total Sales (2014-2017)**: $2.3M+
- **Average Monthly Sales**: $48K
- **Overall Profit Margin**: 12.5%
- **Total Transactions**: 9,994

### Seasonality Insights
- **Peak Month**: December (holiday shopping)
- **Q4 Contribution**: ~35-40% of annual sales
- **Low Season**: February, June-July
- **Strong year-end seasonality** detected

### Regional Performance
1. **West**: Highest sales volume
2. **East**: Strong performance, good margins
3. **Central**: Moderate growth
4. **South**: Steady contributor

### Category Performance
1. **Technology**: Highest sales volume
2. **Furniture**: Lower volume, higher margins
3. **Office Supplies**: Consistent, steady demand

### Discount Analysis
- **Average Discount**: 15%
- **Finding**: High discounts (>20%) correlate with lower profitability
- **Recommendation**: Optimize discount strategy

---

## 💡 Business Recommendations

### 1. Inventory Management
- Stock up 30-40% more inventory in Q4 (Nov-Dec)
- Implement demand-driven replenishment based on forecasts
- Prioritize Technology category during peak seasons

### 2. Discount Optimization
- Review high-discount strategy (>20% reduces margins)
- Implement targeted discounting vs blanket policies
- Test promotional pricing in low-season months

### 3. Regional Strategy
- Invest in West and East regions (60%+ of sales)
- Explore growth opportunities in Central region
- Develop region-specific marketing campaigns

### 4. Marketing & Sales
- Launch major campaigns Sep-Oct for early holiday shopping
- Develop targeted campaigns for Consumer segment
- Use forecasts to optimize marketing spend allocation

### 5. Operational Planning
- Staff up before Q4 peak season
- Plan logistics capacity increases for Nov-Dec surge
- Implement automated reordering based on forecasts

---

## 🎨 Power BI Dashboard

### Pre-Built Dashboard
A complete Power BI dashboard is available at **`dashboards/Sales_Forecasting_ Dashboard.pbix`**

This dashboard includes:
- **Executive Summary**: KPIs, trend lines, regional/category breakdowns
- **Regional Analysis**: Maps, performance matrices, drill-through details
- **Category Deep Dive**: Treemaps, scatter plots, forecast tables
- **Seasonality**: Heatmaps, quarterly trends, monthly patterns
- **Forecast Details**: Confidence intervals, model performance, scenarios

### Screenshots
Dashboard screenshots are available in the **`dashboards/screenshots/`** folder for preview.

### Using the Dashboard
1. Open `dashboards/Sales_Forecasting_ Dashboard.pbix` in Power BI Desktop
2. Refresh data if needed (already connected to forecast files)
3. Explore interactive visualizations and insights
4. Customize as needed for your specific requirements

### Building Your Own Dashboard
If you prefer to create a custom dashboard:
1. Open Power BI Desktop
2. Get Data → CSV
3. Select `data/powerbi_exports/master_sales_forecast.csv`
4. Create visualizations using the recommended layouts above

---

## 📦 Data Dictionary

### Exported Files Column Definitions

| Column | Type | Description |
|--------|------|-------------|
| `Date` | Date | Transaction/Forecast date (monthly) |
| `Actual_Sales` | Decimal | Historical sales (null for forecast period) |
| `Forecasted_Sales` | Decimal | Predicted sales from Prophet model |
| `Lower_Bound` | Decimal | Lower 95% confidence interval |
| `Upper_Bound` | Decimal | Upper 95% confidence interval |
| `Actual_Profit` | Decimal | Historical profit |
| `Region` | Text | Geographic region (West, East, Central, South, All) |
| `Category` | Text | Product category (Technology, Furniture, Office Supplies, All) |
| `Data_Type` | Text | "Historical" or "Forecast" |
| `Is_Forecast` | Integer | 0 = Historical, 1 = Forecast |
| `Segment_Type` | Text | Segmentation level (Overall, Region, Category) |
| `Segment_Name` | Text | Specific segment name |

---

## 🔧 Technical Stack

### Python Libraries
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **matplotlib / seaborn**: Data visualization
- **prophet**: Time series forecasting (Facebook Prophet)
- **scikit-learn**: Model evaluation metrics
- **openpyxl**: Excel file generation

### Tools
- **Jupyter Notebook**: Interactive development environment
- **Power BI Desktop**: Dashboard creation and visualization
- **Git**: Version control (optional)

---

## 📚 Model Details

### Facebook Prophet
**Why Prophet?**
- ✅ Handles seasonality automatically (daily, weekly, yearly)
- ✅ Robust to missing data and outliers
- ✅ Provides uncertainty intervals
- ✅ Easy integration with Power BI
- ✅ Excellent for retail/e-commerce time series
- ✅ Requires minimal hyperparameter tuning

**Model Configuration**:
```python
Prophet(
    yearly_seasonality=True,
    weekly_seasonality=False,  # Monthly data
    daily_seasonality=False,
    seasonality_mode='multiplicative',  # Better for retail
    changepoint_prior_scale=0.05,
    seasonality_prior_scale=10
)
```

**Custom Seasonality**:
- Quarterly seasonality added (period=91.25 days)

---

## 📊 Model Performance

### Overall Sales Model
- **MAPE**: ~8-12% (typical for retail forecasting)
- **R² Score**: 0.85+ (strong fit)
- **Trend**: Captures year-over-year growth
- **Seasonality**: Successfully models Q4 spikes

### Interpretation
- Forecasts show continued growth trajectory
- Confidence intervals widen for longer horizons (expected)
- Seasonal patterns persist in forecasts
- Regional and category models provide granular insights

---

## 🎓 Learning Outcomes

This project demonstrates:
1. **Time Series Analysis**: Trend decomposition, seasonality detection
2. **Forecasting Techniques**: Prophet implementation for retail data
3. **Feature Engineering**: Creating predictive features from dates
4. **Model Evaluation**: Metrics and validation strategies
5. **Business Intelligence**: Translating insights to recommendations
6. **Data Visualization**: Effective communication of findings
7. **Dashboard Design**: Power BI best practices
8. **End-to-End ML Pipeline**: From data to deployment

---

## 🚧 Future Enhancements

### Potential Improvements
1. **Real-Time Updates**: Automate data pipeline for live forecasts
2. **Additional Models**: Compare Prophet with ARIMA, LSTM, XGBoost
3. **External Factors**: Incorporate holidays, promotions, economic indicators
4. **Sub-Category Forecasts**: Deeper product-level predictions
5. **Customer Segmentation**: RFM analysis and customer lifetime value
6. **Anomaly Detection**: Identify unusual sales patterns
7. **What-If Analysis**: Scenario planning tools in Power BI
8. **API Integration**: Deploy model as REST API for real-time predictions

### Advanced Features
- **Automated Retraining**: Monthly model updates with new data
- **A/B Testing Framework**: Test marketing strategies with forecasts
- **Inventory Optimization**: Min-max stock levels based on predictions
- **Demand Sensing**: Real-time adjustments to forecasts
- **Multi-Step Forecasting**: Different horizons for different use cases

---

## 🤝 Contributing

Contributions are welcome! Areas for contribution:
- Model improvements and comparisons
- Additional visualizations
- Documentation enhancements
- Bug fixes and optimizations
- New feature implementations

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

--- (`notebooks/sales_forecasting_clean.ipynb`)
2. Explore the pre-built Power BI dashboard (`dashboards/Sales_Forecasting_ Dashboard.pbix`)
## 📞 Contact & Support

For questions, suggestions, or issues:
1. Review the Jupyter notebook documentation
2. Check `POWERBI_DASHBOARD_GUIDE.md`
3. Consult Prophet documentation: https://facebook.github.io/prophet/
4. Power BI resources: https://docs.microsoft.com/en-us/power-bi/

---

## 🙏 Acknowledgments

- **Data Source**: Sample Superstore dataset (Tableau sample data)
- **Forecasting Library**: Facebook Prophet team
- **Visualization**: Power BI by Microsoft
- **Community**: Data science and BI community resources

---

## 📊 Project Status

**Status**: ✅ **Completed**  
**Last Updated**: January 2026  
**Version**: 1.0  
**Data Period**: 2014-2017 (Historical), 2018-2019 (Forecast)

### Completed Deliverables
- [x] Data exploration and analysis
- [x] Time series aggregation
- [x] Feature engineering
- [x] Interactive Power BI dashboard with visualizationsOverall + Segmented)
- [x] 24-month forecasts with confidence intervals
- [x] Power BI export files (CSV & Excel)
- [x] Business insights and recommendations
- [x] Comprehensive documentation
- [x] Power BI dashboard guide

### Ready for Use
✅ All forecast files generated and ready for Power BI import  
✅ Complete documentation and implementation guides  
✅ Business insights documented for stakeholder review  
✅ Models trained and validated with performance metrics  

---

**Happy Forecasting! 📈**

*Remember: The best forecast is not the most accurate, but the one that drives the best decisions!*
