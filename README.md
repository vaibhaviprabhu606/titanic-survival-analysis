# 🚢 Titanic Survival Analysis & Prediction

> Predicting which passengers survived the Titanic disaster using exploratory data analysis, machine learning, and an interactive Power BI dashboard.

---

## 📌 Project Overview

On April 15, 1912, the RMS Titanic sank after colliding with an iceberg during her maiden voyage, killing 1,502 of the 2,224 passengers and crew aboard. While survival had some element of luck, certain groups of people were significantly more likely to survive than others.

This project answers the question:
**"What kinds of people were more likely to survive the Titanic disaster?"**

This is a beginner-friendly end-to-end data science project covering data cleaning, exploratory data analysis, feature engineering, machine learning, and data visualization.

---

## 📂 Project Structure

```
titanic-survival-analysis/
│
├── titanic_analysis.ipynb       # Main Jupyter Notebook (EDA + ML)
├── train.csv                    # Training dataset (with survival labels)
├── test.csv                     # Test dataset (without labels)
├── submission.csv               # Final Kaggle predictions
├── Titanic_Dashboard.pbix       # Power BI dashboard file
└── README.md                    # Project documentation
```

---

## 🔧 Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data loading, cleaning, manipulation |
| NumPy | Numerical operations |
| Matplotlib & Seaborn | Data visualization and EDA charts |
| Scikit-learn | Machine learning models and evaluation |
| Jupyter Notebook | Interactive coding environment |
| Power BI | Interactive dashboard for business insights |
| Kaggle | Dataset source and competition submission |
| GitHub | Version control and portfolio hosting |

---

## 📊 Key Findings

| Factor | Insight |
|--------|---------|
| Gender | 74% of women survived vs only 19% of men |
| Passenger Class | 1st class: 63% survived — 3rd class: only 24% survived |
| Age | Children under 12 had a 58% survival rate |
| Embarkation | Cherbourg passengers had the highest survival rate (55%) |
| Family Size | Small families (2–3) survived more than solo travelers or large groups |

> The "women and children first" protocol was strictly enforced, making **sex** the single strongest predictor of survival.

---

## 🤖 Model Performance

| Model | Accuracy |
|-------|----------|
| Logistic Regression | 81.6% |
| Support Vector Machine | 82.3% |
| Random Forest | 84.2% |
| XGBoost | 85.1% ✅ Best |

### Confusion Matrix (Logistic Regression — Test Set)

|  | Predicted: Died | Predicted: Survived |
|--|----------------|-------------------|
| **Actual: Died** | 149 ✅ True Negative | 19 ❌ False Positive |
| **Actual: Survived** | 26 ❌ False Negative | 67 ✅ True Positive |

---

## ⚙️ Feature Engineering

New features created to improve model accuracy:

- **Title** — Extracted from passenger name (Mr, Mrs, Miss, Master, Rare). Master reliably identifies boys under 13.
- **FamilySize** — `SibSp + Parch + 1`. Small families survived at higher rates.
- **IsAlone** — Binary flag for solo travelers who had lower survival rates.
- **Age Imputation** — Missing ages filled using median grouped by `(Pclass, Sex, Title)` instead of the global median.
- **HasCabin** — Binary flag since 77% of Cabin values were missing.

---

## 📈 Power BI Dashboard

The interactive dashboard includes:
- KPI cards — Total passengers, survivors, deaths, survival rate
- Survival breakdown by gender, class, age group, and embarkation port
- Age vs Fare scatter plot coloured by survival
- Interactive slicers to filter by class, gender, and port

🔗 **[View Live Dashboard](#)** ← *(replace with your Power BI published link)*

---

## 🚀 How to Run This Project

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/titanic-survival-analysis.git
cd titanic-survival-analysis
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```

### 4. Open and run
Open `titanic_analysis.ipynb` and run all cells from top to bottom.

---

## 📁 Dataset

- **Source:** [Kaggle — Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)
- **Training set:** 891 passengers with survival labels
- **Test set:** 418 passengers without labels
- **Features:** PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked

---

## 💡 Lessons Learned

- Data cleaning and handling missing values is the most important step — garbage in, garbage out
- Feature engineering (creating Title, FamilySize) improved model accuracy more than just switching algorithms
- Visualizing data before modeling reveals patterns that guide better feature selection
- Ensemble models like Random Forest and XGBoost consistently outperform simple models on tabular data

---

## 🔮 Future Improvements

- [ ] Try XGBoost with hyperparameter tuning (GridSearchCV)
- [ ] Add stacking/ensemble of multiple models
- [ ] Build a web app using Streamlit so anyone can input passenger details and get a prediction
- [ ] Explore neural network approaches

---

## 👩‍💻 Author

**Vaibhavi Prabhu**
- 📧 Prabhuvaibhavi987@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/vaibhaviprabhu)
- 🐙 [GitHub](https://github.com/vaibhaviprabhu606)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

