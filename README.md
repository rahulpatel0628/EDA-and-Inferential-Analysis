# 📘 Cancer Severity Analysis (2015–2024)

## 🌍 Project Vision
This project leverages **advanced analytics** and **global cancer patient data** to uncover actionable insights into cancer care, outcomes, risk factors, and disparities.

Using a dataset of **50,000+ patient records (2015–2024)** from multiple countries, we analyze how demographics, genetics, lifestyle factors, environmental exposure, and treatment types influence **cancer severity** and **survival outcomes**.

---

## 📂 What the Dataset Covers
Our dataset provides a 360° view of cancer patient profiles, including:

- **Demographics**: Age, gender, country, year of diagnosis  
- **Genetic & Lifestyle Risks**: Predisposition, smoking, alcohol use, obesity  
- **Environmental Exposure**: Air pollution  
- **Clinical & Economic Variables**: Cancer type, stage, treatment type, treatment cost  
- **Patient Outcomes**: Survival years, severity scores  

---

## 📊 Dataset Columns (Detailed Explanation)

| Column Name | Description |
|------------|-------------|
| `Patient_ID` | Unique ID for each patient |
| `Age` | Age at the time of diagnosis |
| `Gender` | Male / Female / Other |
| `Country` | Patient’s country of residence |
| `Year_of_Diagnosis` | Year of diagnosis (2015–2024) |
| `Genetic_Predisposition` | Hereditary cancer risk score (0–10) |
| `Smoking_Status` | Smoker / Non-Smoker / Former |
| `Alcohol_Use` | Alcohol consumption indicator |
| `Obesity` | 1 = Obese, 0 = Not obese |
| `Air_Pollution_Index` | Environmental exposure score |
| `Cancer_Type` | Type of cancer |
| `Cancer_Stage` | Stage 1–4 |
| `Treatment_Type` | Surgery, Chemotherapy, Radiation, Immunotherapy |
| `Treatment_Cost` | Total treatment cost in USD |
| `Survival_Years` | Survival years after diagnosis |
| `Severity_Score` | Target variable representing severity |

---

## 🧪 Exploratory Data Analysis (EDA)

### 🔍 EDA Steps Performed
- Dataset shape, info, summary statistics  
- Null value detection and handling  
- Outlier detection (Boxplots, Z-score)  
- Categorical and numerical variable analysis  
- Distribution of cancer types and stages  
- Treatment cost and survival year comparison  
- Correlation heatmap  
- Country-wise disparity visualization  


---

## 🔬 Inferential & Predictive Analysis

### ✔ Statistical Techniques Used
- **ANOVA** — Compare severity across cancer stages  
- **Chi-square Test** — Relationship between categorical variables  
- **Pearson Correlation** — Numeric variable relationships  
- **Regression Analysis** — Predicting severity score  
- **Survival Analysis** — Evaluating treatment outcomes  
- **Hypothesis Testing** — p-value based decisions  

### ✔ Questions Answered
- Does smoking increase cancer severity?  
- Does genetic predisposition significantly affect severity?  
- Are higher cancer stages more costly to treat?  
- Which countries achieve better survival outcomes?  
- Does air pollution increase severity?

---

## 🧠 Key Insights
- Patients with **smoking + high genetic predisposition** tend to have the highest severity scores.  
- **Stage 4** patients have the lowest survival years globally.  
- **Treatment cost increases sharply** from Stage 1 → Stage 4.  
- Countries with **better healthcare infrastructure** show better survival outcomes.  
- **Genetic predisposition** has more impact on severity than lifestyle factors.

---
# 🛠️ Technologies Used

- Python

- Pandas

- NumPy

- Matplotlib

- Seaborn

- SciPy

- Scikit-Learn

- Jupyter Notebook

# 📌 Future Improvements

- Build ML model to predict survival years

- Deploy a Streamlit/Flask web application

- Add an interactive dashboard using Power BI or Tableau

- Perform advanced statistical modeling

# 🙌 Acknowledgments

- The dataset was created for analytical and educational purposes to explore global cancer severity and risk factors.



