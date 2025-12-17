# 🎵 Predicting Student Focus & Academic Performance using Music Habits

### 📌 Project Overview
This project analyzes the impact of music listening habits (Genre, Volume, Lyrics) on student **Focus Levels** and **Academic Grades (CGPA)**. Using a primary dataset of **500 students**, we performed a comparative analysis of 7 Machine Learning algorithms to identify the best predictors of academic success.

### 📊 Key Features
* **Dataset:** Primary data collected via Google Forms (N=500).
* **Data Processing:** Imputation, One-Hot Encoding, and Feature Engineering.
* **Unsupervised Learning:** K-Means Clustering to profile student habits.
* **Supervised Learning (Regression):** Compared Linear vs. Polynomial Regression.
* **Supervised Learning (Classification):** Compared KNN, SVM, Naive Bayes, and Decision Trees.

### 🛠️ Technologies Used
* **Language:** Python 3.10+
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
* **Tools:** Jupyter Notebook / Google Colab

### 📉 Results Summary
| Task | Best Model | Performance Metric |
| :--- | :--- | :--- |
| **Predicting Focus Score** | Polynomial Regression | **R² Score: 0.77** |
| **Predicting Grades** | Decision Tree Classifier | **Accuracy: 97%** |

### 📷 Visualizations
> *Detailed analysis charts are available in the `plots/` folder.*

**1. Comparison of Model Accuracy**
![Model Comparison](plots/model_comparison.png)
*(Note: Upload your plots to the 'plots' folder for this to show)*

### 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/Music-Focus-Predictor.git](https://github.com/YOUR_USERNAME/Music-Focus-Predictor.git)