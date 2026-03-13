# 🌸 Iris Flower Classification Project

A complete **machine learning workflow** for classifying Iris flowers into three species:

- **Setosa**
- **Versicolor**
- **Virginica**

Using the classic **Iris dataset** and a carefully tuned **Logistic Regression model**, the system achieves a classification accuracy of **97.37%** on the test set.

This repository demonstrates the **full ML pipeline**, from exploratory data analysis to model evaluation and error analysis.

---

# 📚 Project Overview

The goal of this project is to build a model that can correctly classify Iris flowers based on four physical measurements:

| Feature | Description |
|------|------|
| Sepal Length | Length of the sepal (cm) |
| Sepal Width | Width of the sepal (cm) |
| Petal Length | Length of the petal (cm) |
| Petal Width | Width of the petal (cm) |

These measurements are used to predict the species of an Iris flower.

This is a **multiclass classification problem**, where the model must distinguish between three possible categories.

---

# 🧠 Machine Learning Workflow

This project follows a structured machine learning pipeline:

```
Data Loading
     ↓
Exploratory Data Analysis (EDA)
     ↓
Feature Visualization
     ↓
Train/Test Split
     ↓
Baseline Model
     ↓
Manual Rule-Based Model
     ↓
Logistic Regression Model
     ↓
Cross-Validation
     ↓
Error Analysis
```

This approach ensures the model is **interpretable, reliable, and properly evaluated**.

---

# 🛠️ Tech Stack

The project uses a professional **Python data science stack**.

### 🐍 Python
The main programming language used for:

- Data analysis
- Model training
- Visualization
- Experimentation in Jupyter notebooks

---

### 🐼 Pandas
Used to structure the dataset into **DataFrames**, making analysis easier.

Key tasks:

- Creating structured datasets
- Calculating descriptive statistics
- Feature inspection
- Data exploration

---

### 🔢 NumPy
Provides fast numerical computation and array manipulation.

Used for:

- Model input arrays
- Vectorized numerical operations
- Efficient matrix operations

---

### 🤖 Scikit-Learn

The core machine learning framework used in the project.

**Dataset Loading**
```python
from sklearn.datasets import load_iris
```

**Model Used**

```python
from sklearn.linear_model import LogisticRegression
```

**Model Configuration**

```python
LogisticRegression(
    solver='lbfgs',
    C=12,
    max_iter=200
)
```

These parameters help:

- Improve convergence
- Control model regularization
- Prevent overfitting

---

### 📊 Matplotlib

Used for plotting and visualizing model results, including:

- Scatter plots
- Feature distributions
- Classification comparisons

---

### 🌊 Seaborn

Used for higher-level statistical visualizations such as:

- Pair plots
- Feature relationships
- Class separation visualizations

---

# 🔍 Exploratory Data Analysis (EDA)

Before training models, the dataset was explored visually and statistically.

### Key steps included:

✔ Inspecting feature distributions  
✔ Checking class balance  
✔ Understanding relationships between variables  

### Important insight

Petal measurements (**petal length and petal width**) are the most powerful features for separating species.

This becomes clearly visible in **pairplots and scatter visualizations**.

---

# 📊 Feature Visualization

The project visualizes how features relate to each species using:

- Scatter plots
- Pair plots
- Distribution plots

These plots reveal:

- **Setosa** is easily separable
- **Versicolor and Virginica** overlap slightly
- Petal measurements provide strong separation

---

# 🔧 Data Preparation

Before training models, the dataset is prepared through several steps.

### Train-Test Split

The dataset is divided into:

- **Training Set** → Used to train the model
- **Test Set** → Used to evaluate final performance

This ensures the model is tested on **unseen data**.

---

# 📉 Baseline Model

Before building complex models, a **baseline performance level** must be established.

Since there are **three classes**, random guessing would achieve:

```
33% accuracy
```

Therefore, any useful model must **significantly exceed this baseline**.

---

# ⚙️ Manual Rule-Based Model

A simple manual classification model was created by examining the dataset and choosing **cutoff thresholds** based on observed patterns.

This step helps:

- Build intuition about the data
- Understand feature importance
- Compare ML models against human-designed rules

---

# 🤖 Logistic Regression Model

The main model used in the project is **Logistic Regression**, a powerful and interpretable linear classifier.

Advantages:

✔ Works well on structured datasets  
✔ Efficient and fast to train  
✔ Highly interpretable  
✔ Performs well on linearly separable classes  

---

# 🔁 Cross-Validation

To ensure the model generalizes well, **cross-validation** was used.

Cross-validation helps:

- Evaluate model stability
- Reduce bias from a single train/test split
- Confirm consistent performance

---

# 📉 Error Analysis

A custom visualization function:

```python
plot_incorrect_predictions()
```

was implemented to identify **where the model makes mistakes**.

This allows:

- Visual inspection of misclassified samples
- Identification of edge cases
- Understanding overlap between species

Most errors occur between:

```
Versicolor ↔ Virginica
```

because their features partially overlap.

---

# 🎯 Final Performance

The tuned logistic regression model achieved:

```
Accuracy: 97.37%
```

This demonstrates strong predictive performance on unseen test data.

---

# 🧪 Reproducible Notebook Environment

The notebook includes useful Jupyter utilities:

```python
%autoreload 2
%matplotlib inline
```

These enable:

- Automatic module reloading
- Inline visualization
- Interactive development workflow

---

# 📂 Project Structure

```
ifcp_jupyter/
│
├── The Classic Iris Dataset.ipynb
├── README.md
└── LICENSE
```

---

# 🚀 How to Run the Project

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/iris-classification.git
```

### 2️⃣ Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and run the cells to reproduce the full analysis.

---

# 🌱 Key Takeaways

This project demonstrates several important machine learning concepts:

- The value of **exploratory data analysis**
- How to establish **baseline models**
- Interpreting **feature relationships**
- Training **linear classifiers**
- Evaluating models with **cross-validation**
- Using **visual error analysis**

Despite its simplicity, the Iris dataset remains one of the best examples for understanding the **fundamentals of supervised learning**.

---

✅ **Final Accuracy:** 97.37%  
🌸 **Classes:** Setosa, Versicolor, Virginica  
🧠 **Model:** Logistic Regression
