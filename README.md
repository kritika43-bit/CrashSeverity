# 🚦 UK Road Safety Accident Analysis

## MLT Micro Project

**SIDDAGANGA INSTITUTE OF TECHNOLOGY**  
Department of Computer Science and Engineering

---

## 📋 Project Information

**Submitted by:**
- Kritika - 1SI23CI065
- Roshini C - 1SI23CI064

**Dataset:** UK Road Safety Accident Dataset from Kaggle
**Source:** https://www.kaggle.com/code/devansodariya/uk-road-safety-accident-analysis/input
**Data Coverage:** UK accidents with detailed road safety attributes
**Analysis Focus:** Road safety patterns, severity prediction, hotspot identification

---

## 🎯 Project Objectives

- Analyze UK Road Safety data to identify accident-prone areas and patterns
- Discover spatial and temporal patterns in UK traffic accidents
- Predict accident severity (Fatal/Serious/Slight) using machine learning
- Identify high-risk factors and provide targeted safety recommendations
- Develop data-driven insights for UK traffic safety improvement

---

## 📊 Methodology

### 1. Data Preprocessing
- Handling missing values and data cleaning
- Feature engineering (temporal, geospatial, categorical encoding)
- Data sampling for computational efficiency

### 2. Exploratory Data Analysis (EDA)
- Accident distribution analysis by severity
- Temporal patterns (hourly, daily, monthly, seasonal)
- Geographical analysis (states, cities, hotspots)
- Weather and environmental factor correlations

### 3. Machine Learning Techniques
- **Clustering**: K-Means and DBSCAN for accident hotspot identification
- **Classification**: Random Forest and Logistic Regression for severity prediction
- **Time Series**: ARIMA/SARIMA models for accident forecasting
- **Anomaly Detection**: Isolation Forest for unusual accident patterns

---

## 🛠 Implementation Tools

- **Python 3.8+**
- **Jupyter Notebook** - Interactive development environment
- **Pandas & NumPy** - Data manipulation and analysis
- **Matplotlib & Seaborn** - Data visualization
- **Scikit-learn** - Machine learning algorithms
- **Statsmodels** - Time series analysis
- **XGBoost** - Advanced gradient boosting (optional)

---

## 📁 Project Structure

```
uk_road_safety_analysis/
│
├── uk_road_safety_analysis.ipynb      # Main UK analysis notebook
├── requirements.txt                   # Python dependencies
├── UK_Accident.csv                   # UK Road Safety Dataset
├── README.md                        # Project documentation
└── MICRO_TO BUILD.docx              # Project specifications
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook
- ~4GB RAM (recommended for full dataset processing)

### Installation

1. **Clone or download the project files**

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Dataset is already included:**
   - `UK_Accident.csv` is provided in the project directory
   - **Note:** Dataset size is large, ensure adequate storage for processing

### Running the Analysis

1. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

2. **Open the analysis notebook:**
   - Navigate to `uk_road_safety_analysis.ipynb`
   - Run cells sequentially from top to bottom

3. **Analysis Workflow:**
   - **Section 1**: Data loading and exploration
   - **Section 2**: Data preprocessing and feature engineering
   - **Section 3**: Exploratory data analysis with visualizations
   - **Section 4**: Machine learning model implementation
   - **Section 5**: Results summary and conclusions

---

## 🔬 Key Analysis Components

### Data Preprocessing
- Handles ~7.7 million accident records
- Creates temporal features (hour, day, month, season)
- Encodes categorical variables
- Manages missing data appropriately

### Exploratory Analysis
- **Severity Analysis**: Distribution across 1-4 severity levels
- **Temporal Patterns**: Rush hour peaks, weekday patterns, seasonal trends
- **Geographic Insights**: State-wise and city-wise accident distributions
- **Environmental Factors**: Weather conditions correlation with accidents

### Machine Learning Models

#### Clustering Analysis
- **K-Means**: Identifies accident hotspots using geographical coordinates
- **DBSCAN**: Density-based clustering for irregular accident patterns
- **Performance**: Silhouette scores and Davies-Bouldin indices

#### Classification Models
- **Random Forest**: Multiclass severity prediction (1-4 levels)
- **Logistic Regression**: Binary classification (high vs low severity)
- **Features**: Weather, time, location, road conditions

#### Time Series Forecasting
- **ARIMA Model**: Daily accident count forecasting
- **Stationarity Testing**: Augmented Dickey-Fuller test
- **Performance**: MAE and RMSE metrics

#### Anomaly Detection
- **Isolation Forest**: Identifies unusual accident patterns
- **Contamination Parameter**: Configurable anomaly detection threshold
- **Visualization**: Geographic and temporal anomaly distributions

---

## 📈 Expected Outcomes

### Deliverables
- ✅ Interactive Data Visualizations
- ✅ Trained Machine Learning Models
- ✅ Risk Assessment Reports
- ✅ Temporal Analysis Insights
- ✅ Model Performance Metrics

### Performance Metrics
- **Classification**: Accuracy, Precision, Recall, F1-Score, ROC-AUC
- **Clustering**: Silhouette Score, Davies-Bouldin Index
- **Time Series**: MAE, RMSE, Forecast Accuracy
- **Anomaly Detection**: Detection Rate, False Positive Rate

---

## 🎯 Key Findings Summary

*(Results will vary based on data sample analyzed)*

- **Peak Accident Times**: Typically 7-9 AM and 4-6 PM (rush hours)
- **High-Risk Days**: Friday and weekdays show elevated incidents
- **Seasonal Patterns**: Winter/fall months often have higher rates
- **Geographic Hotspots**: Major metropolitan areas show highest concentrations
- **Weather Impact**: Poor visibility and adverse conditions increase severity
- **Model Performance**: Random Forest typically achieves 70-85% accuracy

---

## 🚨 Safety Recommendations

### Infrastructure Improvements
- Enhanced traffic signals in high-risk intersections
- Improved road signage and markings
- Additional lighting for night-time safety
- Smart traffic management systems

### Time-Based Interventions
- Increased police presence during peak hours
- Traffic calming measures on high-risk days
- Weather-adaptive speed limits
- Winter road maintenance programs

### Geographic Targeting
- State-specific safety campaigns
- City-level accident prevention programs
- Emergency response optimization
- Local community outreach

### Technological Solutions
- Predictive accident warning systems
- Real-time traffic monitoring
- Enhanced GPS navigation with risk overlays
- Mobile safety alert applications

---

## 📊 Model Performance Summary

| Model | Purpose | Performance Metric | Typical Results |
|-------|---------|-------------------|-----------------|
| Random Forest | Severity Prediction | Accuracy | 75-85% |
| Logistic Regression | High vs Low Risk | AUC-ROC | 70-80% |
| K-Means | Hotspot Identification | Silhouette Score | 0.3-0.6 |
| DBSCAN | Density Clustering | Cluster Count | Variable |
| Isolation Forest | Anomaly Detection | Detection Rate | 95%+ |

---

## 🔄 Future Enhancements

### Scalability Improvements
- Big Data Processing (Dask/Apache Spark)
- Cloud deployment (AWS/Google Cloud)
- API development for model serving
- Automated model retraining pipelines

### Advanced Features
- Real-time prediction systems
- Integration with traffic camera data
- Deep learning time series models (LSTM)
- Mobile application development

### Extended Analysis
- Additional data sources integration
- Cross-validation and hyperparameter optimization
- Advanced geospatial analysis
- Government dashboard development

---

## ⚠️ Technical Notes

### Memory Requirements
- **Minimum**: 4GB RAM for 100K sample analysis
- **Recommended**: 8GB+ RAM for full dataset (7.7M records)
- **Storage**: ~4GB for dataset + analysis artifacts

### Computational Time
- **Data Loading**: 2-5 minutes (large dataset)
- **Preprocessing**: 1-2 minutes
- **ML Training**: 5-15 minutes per model
- **Visualization Generation**: 2-5 minutes

### Dataset Considerations
- Large file size (~3GB compressed)
- Mixed data types requiring careful handling
- Temporal data spans 2016-2023
- Geographic coverage: 49 US states

---

## 🤝 Contributing

This project serves as a comprehensive template for traffic safety analysis. Extensions and improvements are welcome through:

1. **Model Enhancements**: Additional algorithms or optimization
2. **Feature Engineering**: New predictive variables
3. **Visualization Improvements**: Better interactive dashboards
4. **Real-world Integration**: Connection to live traffic data

---

## 📄 License

This project is developed for educational purposes as part of the MLT Micro Project curriculum.

---

## 📞 Contact

For questions or clarifications about this analysis:

- Kritika - 1SI23CI065
- Roshini C - 1SI23CI064
- Siddaganga Institute of Technology
- Department of Computer Science and Engineering

---

**🎉 Thank you for exploring our Traffic Accident Area Analysis project!**

This comprehensive analysis demonstrates the power of data science in addressing real-world transportation safety challenges and provides actionable insights for improving road safety infrastructure and policies.
