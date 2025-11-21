#  Multiple Linear Regression Projects

### **Startup Profit Prediction & Toyota Corolla Price Prediction**

This repository contains two **Multiple Linear Regression (MLR)**
projects with complete steps including **EDA, preprocessing, feature
engineering, outlier handling, model building, and evaluation**.

------------------------------------------------------------------------

#  Project 1: Startup Profit Prediction (50_Startups Dataset)

##  **Use Case**

Companies want to estimate future profit based on business investments.\
MLR helps understand how **R&D Spend, Marketing Spend, Administration,
and State** influence profitability.


##  **Key Insights**

-   **R&D Spend shows the strongest positive correlation** with Profit.
-   Administration has very weak correlation → dropped during feature
    selection.
-   Marketing Spend moderately influences Profit.
-   Encoding + Standardization applied for improved model performance.
-   Distribution plots reveal that numeric features are skewed but
    manageable.

------------------------------------------------------------------------

##  **Model Details**

-   **Algorithm**: Linear Regression
-   **Preprocessing**:
    -   State encoded manually (NY=1, CA=2, FL=3)\
    -   StandardScaler used for numerical features\
-   **Train-test split**: 80/20
-   Model training and prediction timed for performance analysis.

------------------------------------------------------------------------

##  **Model Performance**

-   **R² Score**: Good model fit\
-   **RMSE**: Low error, indicating stable predictions\
-   **MAPE**: Good percentage accuracy

------------------------------------------------------------------------

#  Project 2: Toyota Corolla Price Prediction

##  **Use Case**

Used-car dealerships and buyers want to **predict the price of a car**
based on technical specifications.\
MLR helps estimate fair market value considering car age, mileage,
horsepower, engine capacity, weight, etc.


##  **Key Insights**

-   Dataset contains **outliers** → replaced using **quantile capping
    (5%--95%)**
-   Skewness reduced significantly after outlier treatment.
-   Boxplots before/after demonstrate improvement in distribution.

------------------------------------------------------------------------

##  **Preprocessing Steps**

-   Column removal for irrelevant categorical features.
-   Deduplication and missing value checks.
-   Outlier handling using quantile capping.
-   StandardScaler and MinMaxScaler used for comparison.
-   Features scaled independently for stable regression training.

------------------------------------------------------------------------

##  **Model**

-   **Algorithm**: Linear Regression\
-   **Scaling**: MinMaxScaler performed best\
-   **Train-test split**: 80/20

------------------------------------------------------------------------

##  **Model Evaluation**

-   **R² Score**: Demonstrates strong predictive capability\
-   **RMSE**: Small error after outlier corrections\
-   **MAPE**: Indicates reliable performance for pricing predictions

------------------------------------------------------------------------

#  Tools & Technologies Used

  Category           Tools
  ------------------ ---------------------------------
  Programming        Python
  Data Handling      Pandas, NumPy
  Visualization      Matplotlib, Seaborn
  Preprocessing      StandardScaler, MinMaxScaler
  Machine Learning   Scikit-learn
  Environment        Jupyter Notebook / Google Colab

------------------------------------------------------------------------

#  Repository Structure

    📦 Multiple-Linear-Regression-Projects
    │
    ├── Startup_Profit/
    │   ├── 50_Startups.csv
    │   ├── model.ipynb
    │   └── Graphs/
    │
    ├── Toyota_Corolla_Price/
    │   ├── ToyotaCorolla.csv
    │   ├── model.ipynb
    │   └── Graphs/
    │
    └── README.md

------------------------------------------------------------------------

#  Project Highlights

-   End-to-end MLR workflow\
-   Feature scaling + encoding\
-   Outlier-handled regression model\
-   Practical business use cases\
-   Visualization-driven insights

------------------------------------------------------------------------

#  Keywords for GitHub SEO

    multiple-linear-regression
    startup-profit-prediction
    car-price-prediction
    toyota-corolla-ml
    machine-learning
    python-ml-projects
    sklearn-regression
    data-preprocessing
    outlier-detection
    feature-scaling
    predictive-modelling
    regression-analysis

------------------------------------------------------------------------

#  Conclusion

These two MLR models demonstrate how regression can solve real-world
business and automotive pricing challenges.\
Both projects highlight the importance of **EDA, scaling, feature
selection, and outlier handling** in building accurate predictive
models.
