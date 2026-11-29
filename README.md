 # 💄 Beauty & Wellness Customer Retention Analysis

### Customer Repurchase Prediction and Retention Analytics in India's Online Beauty & Skincare Market

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Predictive%20Analytics-orange)
![Status](https://img.shields.io/badge/Status-Project%20Completed-green)
![Domain](https://img.shields.io/badge/Domain-Beauty%20%26%20Wellness-purple)

## 📌 Project Overview

The **Beauty & Wellness Customer Retention Analysis** project focuses on understanding customer purchasing behaviour and predicting repeat purchases in the online beauty and skincare industry.

In the competitive beauty and wellness market, retaining existing customers is important for long-term business growth. This project explores how data analytics and machine learning can help businesses identify customer purchasing patterns, predict repeat purchase behaviour, and develop effective customer retention strategies.

The project follows a complete data science workflow, including problem identification, data understanding, data cleaning, preprocessing, predictive modeling, model evaluation, and business impact analysis.

## 🎯 Project Objectives

- Understand customer purchasing behaviour in the beauty and wellness domain.
- Identify important factors influencing repeat purchases.
- Clean and preprocess transaction data for analysis.
- Develop predictive models to estimate customer repurchase behaviour.
- Compare different machine learning algorithms.
- Evaluate model performance using suitable evaluation metrics.
- Generate meaningful business insights.
- Recommend strategies to improve customer retention and engagement.

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and model development |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Data analysis and experimentation |
| Git & GitHub | Project management and version control |

## 📂 Project Workflow

### Week 1 – Problem Definition and Business Understanding
- Identified the customer retention problem in the beauty and wellness industry.
- Defined the business objectives and analytical goals.
- Identified customer repurchase prediction as the main predictive task.

### Week 2 – Data Understanding and Exploration
- Explored the selected transaction dataset.
- Identified important customer and transaction attributes.
- Studied purchasing patterns and potential relationships between customer behaviour and repeat purchases.

### Week 3 – Data Cleaning and Preprocessing
- Identified and handled missing values.
- Removed duplicate and irrelevant records.
- Addressed invalid quantities and negative prices.
- Prepared data for further analysis.
- Developed a structured preprocessing approach.

### Week 4 – Feature Engineering and Data Preparation
- Identified relevant customer behaviour features.
- Explored recency, frequency, and monetary value.
- Prepared customer-level information for predictive analysis.
- Organized the data for machine learning applications.

### Week 5 – Predictive Modeling and Algorithm Selection
Three machine learning algorithms were selected for the proposed predictive task:

**1. Logistic Regression**
- Used as a baseline classification algorithm.
- Estimates the probability of customer repurchase.
- Provides relatively interpretable results.

**2. Decision Tree Classifier**
- Identifies customer behaviour through decision rules.
- Captures non-linear relationships.
- Helps explain prediction outcomes.

**3. Random Forest Classifier**
- Combines multiple decision trees.
- Captures complex customer behaviour patterns.
- Provides feature importance estimates.

### Week 6 – Model Evaluation and Business Impact
- Designed a model evaluation framework.
- Identified important performance metrics.
- Planned model comparison and validation.
- Prepared confusion matrix and performance visualization layouts.
- Discussed business applications and customer retention strategies.

## 📊 Model Evaluation Metrics

The following metrics are considered for evaluating the predictive models:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness |
| Precision | Measures the correctness of positive predictions |
| Recall | Measures how many actual positive cases are identified |
| F1-Score | Balances precision and recall |
| ROC-AUC | Measures the model's ability to distinguish classes |
| PR-AUC | Evaluates precision-recall performance, especially with imbalanced data |
| Confusion Matrix | Displays correct and incorrect predictions |

*Note: Actual performance scores will be reported after executing the models on the prepared dataset.*

## 📈 Key Business Applications

The proposed predictive analytics approach can help beauty and wellness businesses:

- Identify customers with a higher likelihood of repeat purchases.
- Recognize customer groups that may require retention support.
- Develop personalized marketing campaigns.
- Recommend relevant skincare, haircare, and beauty products.
- Introduce customer loyalty programmes and special offers.
- Improve customer engagement and purchasing experience.
- Make better data-driven marketing decisions.

## 💡 Expected Outcomes

The project aims to demonstrate how machine learning can transform customer transaction data into useful business insights.

Expected outcomes include:

1. Better understanding of customer purchasing patterns.
2. Identification of important repurchase-related features.
3. Comparison of different predictive algorithms.
4. A structured approach to evaluating model reliability.
5. Practical recommendations for improving customer retention.
6. A foundation for future customer behaviour prediction systems.

## ⚙️ Installation and Setup

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd Beauty-Retention-Analysis
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and execute the cells in sequence.

## 📁 Suggested Project Structure

```text
Beauty-Retention-Analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_exploration.ipynb
│   ├── 03_data_cleaning.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_predictive_modeling.ipynb
│   └── 06_model_evaluation.ipynb
│
├── reports/
│   ├── Week_1_Report.docx
│   ├── Week_2_Report.docx
│   ├── Week_3_Report.docx
│   ├── Week_4_Report.docx
│   ├── Week_5_Report.docx
│   └── Week_6_Report.docx
│
├── visualizations/
│
├── requirements.txt
└── README.md
```

*The structure above is a suggested organization. Adjust filenames to match the files actually uploaded to your repository.*

## 🔮 Future Scope

- Develop a fully trained customer repurchase prediction model.
- Integrate real-world Indian beauty and skincare transaction data.
- Build an interactive customer analytics dashboard.
- Implement personalized product recommendation systems.
- Explore advanced algorithms such as XGBoost and Gradient Boosting.
- Deploy the predictive model as a web-based application.
- Monitor customer behaviour and model performance over time.

## ⚠️ Dataset Limitation

The UCI Online Retail II dataset can be used as a transaction-data proxy for demonstrating the analytical workflow. However, it is based on UK online retail transactions and is not a representative dataset of India's beauty and skincare industry. Therefore, industry-specific conclusions require validation using relevant Indian beauty and wellness data.

## 👨‍💻 Author

**Arnav Rawat**

B.Tech – Computer Science Engineering

Interests: Data Science, Artificial Intelligence, Machine Learning, and Data Analytics.

## 📚 References

- [UCI Machine Learning Repository – Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- [Python Documentation](https://docs.python.org/3/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)

---

⭐ **If you find this project interesting, feel free to explore the repository and share your feedback!**

*This project demonstrates the application of data science and machine learning techniques to customer retention challenges in the beauty and wellness industry.*
