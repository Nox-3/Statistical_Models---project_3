# Project 3 - AI Impact on Jobs Analysis (2030)

## 📋 Project Description

This project performs multiple linear regression analysis (OLS) to predict average salaries based on professional characteristics, AI exposure, automation probability, and skill profile, using the "AI Impact on Jobs 2030" dataset.

## 🎯 Objective

To predict average salary (`Average_Salary`) from characteristics such as experience, education, AI exposure, technological growth, automation probability, and skill profile, investigating which factors are associated with higher salaries and how automation/AI relates to compensation.

## 📊 Dataset

**Source**: [AI Impact on Jobs 2030 - Kaggle](https://www.kaggle.com/datasets/khushikyad001/ai-impact-on-jobs-2030)

The dataset contains **3,000 records** with the following variables:

### Independent Variables (Features)

**Professional Characteristics:**
- **Job_Title**: Job title
- **Years_Experience**: Years of experience
- **Education_Level**: Education level (High School, Bachelor's, Master's, PhD)

**AI and Technology Factors:**
- **AI_Exposure_Index**: AI exposure index (0-1)
- **Tech_Growth_Factor**: Technology growth factor
- **Automation_Probability_2030**: Automation probability until 2030 (0-1)
- **Risk_Category**: Risk category (Low, Medium, High)

**Skill Profile:**
- **Skill_1 to Skill_10**: 10 different skills (values 0-1)

### Dependent Variable (Target)
- **Average_Salary**: Average salary (transformed to log_salary)

## 🔧 Technologies Used

- **Python 3.x**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numeric computing
- **Matplotlib & Seaborn**: Data visualization
- **Scikit-learn**: Data split and metrics
- **Statsmodels**: OLS regression and statistical diagnostics
- **SciPy**: Statistical tests

## 📁 Project Structure

```
Statistical_Models - project_3/
│
├── datasets/
│   └── AI_Impact_on_Jobs_2030.csv    # Original dataset
│
├── Stat_Models.ipynb            # Main notebook
│
└── README.md                         # This file
```

## 🚀 How to Run

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy jupyter
```

### Running the Notebook

1. Clone the repository or download the files
2. Ensure the CSV file is in the `datasets/` folder
3. Open Jupyter Notebook:
   ```bash
   jupyter notebook Stat_Models.ipynb
   ```
4. Execute the cells sequentially

## 📈 Methodology

### 1. Data Processing
- Dataset loading
- Missing values and data type verification
- Outlier analysis (IQR)
- Logarithmic transformation of salary to reduce skewness

### 2. Descriptive Analysis
- Salary distribution (original and log-transformed)
- Categorical variable counts (Education_Level, Risk_Category)
- Descriptive statistics of all variables

### 3. Correlation Analysis
- Correlation matrix between numeric variables
- Specific analysis: Salary vs Automation Probability
  - Pearson correlation
  - Spearman correlation
  - Visualization with linear regression

### 4. Modeling (OLS)
- **Target variable**: log_salary (log of average salary)
- **Independent variables**:
  - Years_Experience
  - AI_Exposure_Index
  - Tech_Growth_Factor
  - Automation_Probability_2030
  - Education_Level (one-hot encoding)
  - Skill_1 to Skill_10
- **Split**: 80% train / 20% test

### 5. Assumption Validation
- **Linearity**: Residuals vs fitted values
- **Normality**: QQ-plot of residuals
- **Independence**: Durbin-Watson test
- **Homoscedasticity**: Breusch-Pagan test
- **Multicollinearity**: VIF (Variance Inflation Factor)

### 6. Model Evaluation
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² (Coefficient of Determination)
- Evaluation in log space and original salary

## 📊 Results

### Correlation Analysis

**Salary vs Automation Probability:**
- **Pearson r**: -0.013 (p = 0.464)
- **Spearman rho**: -0.012 (p = 0.506)

**Interpretation**: No statistical evidence of correlation between salary and automation probability in this dataset.

### OLS Regression Model

**Training Set Performance:**
- **R²**: 0.007
- **Adjusted R²**: 0.000
- **F-statistic**: 0.9586 (p = 0.503)

**Test Set Performance:**

| Metric | Log-Salary | Original Salary |
|---------|------------|------------------|
| RMSE | 0.4406 | 35,706.40 |
| MAE | 0.3753 | 30,810.11 |
| R² | 0.0043 | -0.0461 |

### Significant Coefficients

Only **Skill_10** showed statistical significance:
- **Coefficient**: 0.0616 (p = 0.048)
- **Interpretation**: 1-unit increase in Skill_10 associated with ~6.2% increase in salary

**Note**: Despite individual significance, the global model has very low explanatory power.

### Assumption Validation

**Durbin-Watson**: 2.055
- Interpretation: No evidence of autocorrelation in residuals

**Breusch-Pagan**: p = 0.346
- Interpretation: No evidence of heteroscedasticity

**VIF**: Values between 1.0 and 1.5
- Interpretation: Low multicollinearity between variables

## 🔍 Main Findings

### 1. Low Predictive Power
The model explains only **0.7%** of salary variance (R² = 0.007), indicating that available variables have little ability to predict salary in this dataset.

### 2. Automation and Salary
No significant relationship was found between automation probability and average salary, both in bivariate analysis and multivariate model.

### 3. Non-Significant Variables
- Years of experience
- Education level
- AI exposure
- Technology growth
- Most skills

None of these variables showed statistically significant association with salary after controlling for others.

### 4. Assumptions Met
Despite low performance, the model meets linear regression assumptions:
- Residuals without systematic patterns
- Approximately normal distribution
- Constant variance
- Low multicollinearity

## 📝 Interpretation and Limitations

### Results Interpretation

The **very low R²** and **non-significant F test** (p = 0.503) suggest that:
- Chosen variables have little relationship with salary in this database
- The dataset may have been generated with weak or nearly random relationships
- Other uncaptured factors may be more important for explaining salaries

### Model Limitations

1. **Limited Explanatory Power**: Model explains less than 1% of variance
2. **Low Predictive Performance**: Negative R² in test indicates performance worse than predicting by mean
3. **Generalization**: Results specific to this dataset may not apply to real contexts

### Educational Value

Despite low performance, the project fulfills educational objectives by demonstrating:
- Complete regression analysis workflow
- Importance of assumption validation
- Critical result interpretation
- Recognition of model limitations

## 🎓 Conclusions

This project demonstrated the complete application of multiple linear regression (OLS), including:
- Data processing and exploratory analysis
- Correlation analysis
- Model fitting and evaluation
- Rigorous statistical assumption validation
- Critical result interpretation

**Main findings**:
- No evidence of relationship between automation probability and salary in this dataset
- Model has very limited predictive power (R² ≈ 0.007)
- Linear regression assumptions were met
- Results highlight the importance of critically evaluating model quality and adequacy

## 👨‍💻 Author

Project developed by Lucas for study and learning purposes.

## 📚 Data Source

- **Kaggle**: [AI Impact on Jobs 2030](https://www.kaggle.com/datasets/khushikyad001/ai-impact-on-jobs-2030)

## 📄 License

This project is open source and available for educational purposes.

---

**Note**: This project demonstrates that statistical models don't always produce results with high predictive power. Critical analysis and recognition of limitations are fundamental parts of the scientific process.
