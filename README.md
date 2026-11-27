# 🍷 Wine Classification Using Support Vector Machine (SVM)

## 📌 Project Overview

This project focuses on developing a multiclass machine learning model to classify wine cultivars based on their chemical properties using Support Vector Machine (SVM).

The model analyzes 13 chemical attributes to distinguish between three different wine categories.

## 💼 Business Problem

A wine manufacturing company receives wine samples with different chemical compositions. Identifying the correct wine cultivar is important for product classification and quality-control processes.

Traditionally, this identification may require laboratory analysis and expert interpretation, which can be time-consuming.

The company wants to explore a machine learning solution that can automatically classify wine samples based on their chemical properties.

## 🎯 Business Objective

To develop a multiclass classification model using Support Vector Machine (SVM) to predict wine cultivars based on 13 chemical attributes.

## 📊 Dataset Information

- Dataset: Scikit-learn Wine Dataset
- Total observations: 178
- Input features: 13 chemical attributes
- Target variable: 3 wine cultivars
- Missing values: None
- Duplicate records: None

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow

1. Data Loading and Understanding
2. Exploratory Data Analysis (EDA)
3. Statistical Analysis
4. Data Quality Checks
5. Data Visualization
6. Feature and Target Separation
7. Train-Test Split (80:20)
8. Feature Scaling using StandardScaler
9. SVM Model Development
10. Kernel Comparison
11. Model Evaluation
12. Five-Fold Stratified Cross-Validation

## 📈 Exploratory Data Analysis

### Wine Category Distribution

![Wine Category Distribution](wine_category_distribution.png)

### Correlation Heatmap

![Correlation Heatmap](correlation_heatmap.png)

## 🤖 Model Development

Implemented and compared four Support Vector Machine kernels:

- Linear
- Polynomial
- RBF
- Sigmoid

## 📊 Model Performance

### Test Set Accuracy

| SVM Kernel | Accuracy |
|---|---:|
| Linear | 94.44% |
| Polynomial | 94.44% |
| RBF | 97.22% |
| Sigmoid | 100% |

### Five-Fold Cross-Validation Results

| SVM Kernel | Mean Accuracy |
|---|---:|
| Linear | 96.63% |
| Polynomial | 96.06% |
| RBF | **98.33%** |
| Sigmoid | 97.21% |

**Best Performing Model:** RBF Kernel, with 98.33% mean cross-validation accuracy.

### Confusion Matrix

![SVM Confusion Matrix](confusion_matrix.png)

## 💡 Key Business Insights

- Chemical attributes can help distinguish between different wine cultivars.
- Machine learning can support consistent wine classification.
- The RBF kernel demonstrated the highest mean accuracy during cross-validation.
- Cross-validation provided a more reliable comparison of model performance across multiple data splits.

## 📝 Conclusion

Developed a multiclass wine classification model using Support Vector Machine to classify wine cultivars based on their chemical properties.

The RBF kernel achieved 97.22% test accuracy and 98.33% mean accuracy through five-fold stratified cross-validation, outperforming the other kernels in cross-validation.

This project demonstrates how machine learning can support wine classification and quality-control workflows through data-driven predictions.

## ⚠️ Project Scope

This project is a machine learning prototype developed for learning and demonstrating potential business value. It is not a deployed production solution. Laboratory testing and expert validation remain important in real-world wine quality-control processes.

## 👩‍💻 Author

**Souri Sarkar**

GitHub: [Souri-Sarkar](https://github.com/Souri-Sarkar)
