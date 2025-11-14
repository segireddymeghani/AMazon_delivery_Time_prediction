# Amazon Delivery Time Prediction - Resume Format

---

## **PROJECT OVERVIEW**

**Project Name:** Amazon Delivery Time Prediction  
**Project Type:** Regression | Machine Learning | End-to-End ML Pipeline  
**Domain:** E-commerce | Logistics Optimization  
**Tools & Technologies:** Python, Scikit-learn, XGBoost, Pandas, NumPy, Matplotlib, Seaborn, MLflow, Streamlit  
**Duration:** Individual Project  

---

## **PROBLEM STATEMENT**

Developed a machine learning-based predictive model to accurately forecast delivery times for Amazon e-commerce orders based on operational and environmental factors including traffic conditions, weather patterns, vehicle types, geographical distance, agent performance metrics, and product categories. The solution aims to enhance customer satisfaction, optimize logistics operations, and reduce operational costs through data-driven delivery time predictions.

---

## **KEY RESPONSIBILITIES & ACHIEVEMENTS**

### **1. Data Collection & Preprocessing**
- Analyzed and processed **43,739 delivery records** with 16 features
- Performed comprehensive data cleaning: handled missing values using mean imputation for continuous variables (Agent_Rating) and mode imputation for categorical variables (Traffic)
- Removed erroneous and incomplete records, resulting in **43,648 clean records**
- Engineered datetime features by combining Order_Date, Order_Time, and Pickup_Time into unified datetime objects

### **2. Feature Engineering**
- Created **Distance_km** feature using Haversine formula from geographical coordinates (latitude/longitude)
- Extracted temporal features: **Order_DayOfWeek**, **Order_Hour**, and **Wait_Time_min**
- Applied Label Encoding to 5 categorical variables: Weather, Traffic, Vehicle, Area, and Category
- Standardized numerical features using StandardScaler for optimal model performance
- Final feature set: **15 engineered features** ready for modeling

### **3. Exploratory Data Analysis (EDA)**
- Conducted comprehensive EDA with **15+ visualizations** following UBM approach (Univariate, Bivariate, Multivariate analysis)
- **Key Insights Discovered:**
  - Identified multimodal distribution in delivery times indicating express, standard, and delayed delivery categories
  - Traffic conditions showed significant impact on delivery duration
  - Motorcycles identified as most frequently used vehicle type (operational insight)
  - Distance alone proved to be a weak predictor; operational factors (traffic, weather) had stronger influence

### **4. Statistical Hypothesis Testing**
- Performed **One-way ANOVA** to validate delivery time variance across traffic conditions (statistically significant)
- Conducted statistical tests confirming delivery time differences across vehicle types
- Applied **Pearson correlation analysis** revealing weak correlation between distance and delivery time
- All hypotheses validated with measurable significance levels (p-values)

### **5. Machine Learning Model Development**

#### **Models Implemented:**

**Model 1: Ridge Regression (Baseline Linear Model)**
- Hyperparameter Tuning: GridSearchCV
- Best Parameter: alpha = 1.0
- **Performance Metrics:**
  - RMSE: 45.01 minutes
  - MAE: 34.93 minutes
  - R² Score: 0.253 (25.3%)
- **Result:** Rejected due to underfitting and poor variance explanation

**Model 2: Random Forest Regressor (Ensemble Model)**
- Hyperparameter Tuning: RandomizedSearchCV
- Best Parameters: n_estimators=200, max_depth=16, min_samples_split=5, min_samples_leaf=1
- **Performance Metrics:**
  - RMSE: 22.86 minutes
  - MAE: 17.52 minutes
  - R² Score: 0.807 (80.7%)
- **Result:** Strong performance with 49% improvement over Ridge

**Model 3: XGBoost Regressor (Final Production Model)** ✅
- Hyperparameter Tuning: RandomizedSearchCV
- Best Parameters: n_estimators=100, max_depth=6, learning_rate=0.1, subsample=1.0
- **Performance Metrics:**
  - RMSE: 22.57 minutes
  - MAE: 17.40 minutes
  - R² Score: 0.812 (81.2%)
- **Result:** Selected as final model - Best performance across all metrics

### **6. Model Performance Comparison**

| Model | RMSE | MAE | R² Score | Improvement |
|-------|------|-----|----------|-------------|
| Ridge Regression | 45.01 | 34.93 | 25.3% | Baseline |
| Random Forest | 22.86 | 17.52 | 80.7% | +49% vs Ridge |
| **XGBoost (Final)** | **22.57** | **17.40** | **81.2%** | **+50% vs Ridge** |

### **7. Model Selection Rationale**
- **XGBoost selected** for production deployment based on:
  - Lowest RMSE (22.57 minutes) - fewer large prediction errors
  - Lowest MAE (17.40 minutes) - average error within 17 minutes
  - Highest R² (81.2%) - explains 81% of delivery time variance
  - Superior handling of non-linear relationships and feature interactions
  - Built-in regularization preventing overfitting
  - Optimized for scalability and parallel processing

### **8. Model Deployment & Tracking**
- Implemented **MLflow** for experiment tracking, model versioning, and performance monitoring
- Logged all 3 models with hyperparameters, metrics, and artifacts for comparison
- Developed **Streamlit web application** for real-time delivery time predictions
- Created production-ready, deployment-ready code with end-to-end pipeline execution

---

## **TECHNICAL SKILLS DEMONSTRATED**

**Programming & Libraries:**
- Python, Pandas, NumPy, Scikit-learn, XGBoost, SciPy

**Data Analysis & Visualization:**
- Matplotlib, Seaborn, Statistical Analysis, Hypothesis Testing

**Machine Learning:**
- Regression Models, Ensemble Methods, Hyperparameter Tuning (GridSearchCV, RandomizedSearchCV)
- Feature Engineering, Cross-Validation, Model Evaluation (RMSE, MAE, R²)

**MLOps & Deployment:**
- MLflow (Experiment Tracking), Streamlit (Web App Development)
- Model Versioning, Production-Ready Code

**Statistical Methods:**
- ANOVA, Pearson Correlation, Levene's Test, Hypothesis Testing

---

## **BUSINESS IMPACT**

- **Prediction Accuracy:** Achieved 81.2% variance explanation with average error of only 17.4 minutes
- **Operational Efficiency:** Enables better route planning and resource allocation, reducing idle time
- **Customer Satisfaction:** Accurate delivery time estimates improve customer experience and trust
- **Cost Reduction:** Optimized logistics planning reduces operational costs and delays
- **Data-Driven Decisions:** Provides actionable insights for delivery operations management
- **Scalability:** Model handles 40K+ records efficiently and can scale for larger datasets

---

## **KEY DELIVERABLES**

1. ✅ Cleaned and preprocessed dataset (43,648 records)
2. ✅ 15+ comprehensive EDA visualizations with business insights
3. ✅ 3 trained and tuned ML models (Ridge, Random Forest, XGBoost)
4. ✅ Production-ready XGBoost model with 81.2% R² score
5. ✅ MLflow experiment tracking and model registry
6. ✅ Streamlit web application for real-time predictions
7. ✅ Complete Jupyter notebook with documented code and analysis

---

## **QUANTIFIABLE RESULTS**

- 📊 **50% reduction** in prediction error (RMSE: 45.01 → 22.57 minutes)
- 📊 **81.2% accuracy** in explaining delivery time variance
- 📊 **17.4 minutes** average prediction error (MAE)
- 📊 **43,648 records** processed and analyzed
- 📊 **15+ features** engineered from raw data
- 📊 **3 ML models** developed, compared, and optimized

---

## **PROJECT LINKS**

- **GitHub Repository:** [Add your GitHub link]
- **Live Demo (Streamlit):** [Add your Streamlit app link if deployed]
- **Jupyter Notebook:** [Add notebook link]

---

## **RESUME BULLET POINTS (Copy-Paste Ready)**

### **For Resume - Concise Version:**

**Amazon Delivery Time Prediction | Machine Learning | Python, XGBoost, MLflow, Streamlit**
- Developed end-to-end ML pipeline predicting delivery times for 43K+ Amazon orders with 81.2% accuracy (R² score)
- Engineered 15+ features from raw data including distance calculation (Haversine formula), temporal features, and categorical encodings
- Implemented and compared 3 regression models (Ridge, Random Forest, XGBoost); achieved 50% error reduction (RMSE: 45→22.57 min)
- Performed comprehensive EDA with 15+ visualizations and statistical hypothesis testing (ANOVA, Pearson correlation)
- Deployed production-ready XGBoost model with MLflow tracking and Streamlit web interface for real-time predictions
- **Impact:** Enabled data-driven logistics optimization, reducing average prediction error to 17.4 minutes

---

### **For Resume - Detailed Version:**

**Amazon Delivery Time Prediction | Regression | E-commerce Logistics Optimization**  
*Technologies: Python, Scikit-learn, XGBoost, Pandas, NumPy, MLflow, Streamlit, Matplotlib, Seaborn*

- Built predictive ML model for Amazon delivery time estimation using 43,648 delivery records with 16 operational features
- Conducted data preprocessing: handled missing values, engineered 15+ features (distance via Haversine, temporal features, wait time), and applied label encoding to categorical variables
- Performed comprehensive EDA with 15+ visualizations (univariate, bivariate, multivariate) revealing key insights: traffic conditions as primary delivery time driver, weak distance-time correlation
- Validated hypotheses using statistical tests (One-way ANOVA, Pearson correlation) confirming significant impact of traffic and vehicle type on delivery duration
- Developed and optimized 3 regression models using GridSearchCV and RandomizedSearchCV:
  - Ridge Regression: R²=0.253, RMSE=45.01 (baseline)
  - Random Forest: R²=0.807, RMSE=22.86 (80% improvement)
  - XGBoost: R²=0.812, RMSE=22.57, MAE=17.40 (best performance - selected for production)
- Achieved 81.2% variance explanation with average prediction error of 17.4 minutes using XGBoost
- Implemented MLflow for experiment tracking, model versioning, and performance monitoring across all models
- Deployed Streamlit web application enabling real-time delivery time predictions for operational use
- **Business Impact:** 50% error reduction, improved customer satisfaction through accurate ETAs, optimized route planning and resource allocation

---

## **INTERVIEW TALKING POINTS**

### **When asked "Tell me about this project":**

"I developed an end-to-end machine learning solution to predict Amazon delivery times using 43,000+ historical delivery records. The project involved comprehensive data preprocessing, feature engineering using techniques like the Haversine formula for distance calculation, and extensive exploratory analysis that revealed traffic conditions as the primary driver of delivery times.

I implemented three regression models - Ridge, Random Forest, and XGBoost - using hyperparameter tuning with RandomizedSearchCV. The final XGBoost model achieved 81.2% accuracy with an average prediction error of just 17.4 minutes, representing a 50% improvement over the baseline Ridge model.

I deployed the solution using MLflow for experiment tracking and built a Streamlit web application for real-time predictions. This enables logistics teams to make data-driven decisions for route optimization and resource allocation, ultimately improving customer satisfaction through accurate delivery time estimates."

### **Technical Deep-Dive Questions:**

**Q: Why did you choose XGBoost over Random Forest?**
- "While Random Forest performed well with 80.7% R², XGBoost achieved 81.2% R² with lower RMSE (22.57 vs 22.86). More importantly, XGBoost's gradient boosting approach better captured the non-linear relationships between features like traffic, weather, and delivery time. It also has built-in regularization to prevent overfitting and is optimized for production deployment with parallel processing capabilities."

**Q: What was your feature engineering approach?**
- "I created several key features: Distance_km using the Haversine formula from lat/long coordinates, temporal features like Order_Hour and Order_DayOfWeek to capture time-based patterns, and Wait_Time_min to measure pickup delays. I also applied label encoding to categorical variables and standardized numerical features. This resulted in 15 engineered features that captured both spatial and temporal dynamics affecting delivery times."

**Q: How did you handle model evaluation?**
- "I used three complementary metrics: RMSE to penalize large errors (critical for delivery predictions), MAE for interpretability (average error in minutes), and R² to measure variance explained. I also performed cross-validation during hyperparameter tuning and used statistical tests like ANOVA to validate insights before modeling."

---

**END OF DOCUMENT**
