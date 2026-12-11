# Machine Learning — Complete Beginner's Guide for GATE DA

> **Syllabus Scope:** This chapter covers the complete **Machine Learning** section of the official GATE Data Science and Artificial Intelligence (DA) syllabus, built from first principles for absolute beginners. Every concept is motivated before it is formalized, every formula is explained symbol-by-symbol, and every algorithm is accompanied by geometric intuition, worked numerical examples, and GATE-oriented traps.

---

## Table of Contents

1. [Machine Learning Fundamentals](#1-machine-learning-fundamentals)
2. [Supervised Learning](#2-supervised-learning)
3. [Linear Regression](#3-linear-regression)
4. [Ridge Regression](#4-ridge-regression)
5. [Logistic Regression](#5-logistic-regression)
6. [K-Nearest Neighbours (KNN)](#6-k-nearest-neighbours-knn)
7. [Naive Bayes Classifier](#7-naive-bayes-classifier)
8. [Linear Discriminant Analysis (LDA)](#8-linear-discriminant-analysis-lda)
9. [Support Vector Machines (SVM)](#9-support-vector-machines-svm)
10. [Decision Trees](#10-decision-trees)
11. [Bias-Variance Trade-off](#11-bias-variance-trade-off)
12. [Cross-Validation](#12-cross-validation)
13. [Multi-Layer Perceptron and Feed-Forward Neural Networks](#13-multi-layer-perceptron-and-feed-forward-neural-networks)
14. [Unsupervised Learning](#14-unsupervised-learning)
15. [K-Means and K-Medoids Clustering](#15-k-means-and-k-medoids-clustering)
16. [Hierarchical Clustering](#16-hierarchical-clustering)
17. [Dimensionality Reduction and Principal Component Analysis (PCA)](#17-dimensionality-reduction-and-principal-component-analysis-pca)
18. [Supervised vs. Unsupervised Learning Comparison](#18-supervised-vs-unsupervised-learning-comparison)
19. [Master Algorithm Comparison Table](#19-master-algorithm-comparison-table)
20. [Mathematical Formula Reference Sheet](#20-mathematical-formula-reference-sheet)
21. [Model Selection Guide](#21-model-selection-guide)
22. [Evaluation Metrics Reference Sheet](#22-evaluation-metrics-reference-sheet)
23. [Practice Questions (85 Original GATE-Style Problems)](#23-practice-questions-85-original-gate-style-problems)
24. [Detailed Answer Key and Solutions](#24-detailed-answer-key-and-solutions)
25. [References](#25-references)

---

## 1. Machine Learning Fundamentals

### A. Introduction

**What is Machine Learning?**
Machine Learning (ML) is a subfield of Artificial Intelligence in which computers learn patterns directly from data and use those learned patterns to make predictions or decisions on new, unseen data — without being explicitly programmed with step-by-step rules for every possible scenario.

**Why do we need Machine Learning?**
Consider writing a program to detect whether an email is **spam** or **not spam** (ham), or to recognize handwritten digits (`0` through `9`) from an image.
- If you try to write explicit `if-else` rules (for example, `if email contains "FREE MONEY": spam`), spammers will simply change the wording to `"FR33 M0NEY"`. Maintaining thousands of brittle rules becomes impossible.
- For handwritten digits, there are millions of ways a human can write the digit `7` with different slants, thicknesses, and pixel intensities. No human can write exact pixel-by-pixel rules to cover all variations.

Machine Learning solves this problem by **learning the rules automatically from examples**.

### B. Traditional Programming vs. Machine Learning

```
TRADITIONAL PROGRAMMING:
  [ Data ]  +  [ Explicit Rules (written by human) ]  --->  [ Computer ]  --->  [ Answers / Output ]

MACHINE LEARNING:
  [ Data ]  +  [ Answers / Labels (historical) ]      --->  [ ML Algorithm ] --->  [ Learned Rules (Model) ]
  
  Then, for new data:
  [ New Data ]  +  [ Learned Model ]                  --->  [ Predicted Answers ]
```

| Aspect | Traditional Programming | Machine Learning |
| :--- | :--- | :--- |
| **Input to computer** | Data + Hand-crafted rules | Data + Desired outputs (for supervised ML) |
| **Output of development** | Answers | A trained **Model** (learned rules) |
| **Who finds the logic?** | Human programmer | Learning algorithm |
| **Adaptability** | Must rewrite code when patterns change | Retrain on new data |
| **Best suited for** | Deterministic tasks (sorting, payroll, tax rules) | Pattern-heavy, noisy, high-dimensional tasks (vision, spam, pricing) |

### C. Core Terminology: Building Blocks of a Dataset

Suppose we want to predict the **selling price of a house** based on its characteristics. We collect records of 4 houses that were recently sold:

| House ID | Area (sq ft) $x_1$ | Bedrooms $x_2$ | Age (years) $x_3$ | Has Garden? $x_4$ | **Price (Lakhs)** $y$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1200 | 2 | 5 | Yes | 60 |
| 2 | 1500 | 3 | 2 | Yes | 85 |
| 3 | 900 | 2 | 15 | No | 42 |
| 4 | 2000 | 4 | 1 | Yes | 120 |

Let us define every term precisely:

1. **Dataset ($\mathcal{D}$):** The entire collection of examples (rows) and attributes (columns). Here, $\mathcal{D}$ has $n = 4$ examples.
2. **Sample / Instance / Data Point ($\mathbf{x}^{(i)}$):** A single row in the dataset. For example, House 1 is $\mathbf{x}^{(1)} = (1200, 2, 5, \text{Yes})$.
3. **Features / Input Variables / Predictors ($x_1, x_2, \dots, x_d$):** The measurable input properties used to make a prediction. Here there are $d = 4$ features. Mathematically, one sample is a vector $\mathbf{x} \in \mathbb{R}^d$, and all $n$ samples form a **feature matrix** $\mathbf{X} \in \mathbb{R}^{n \times d}$.
4. **Label / Target Variable ($y$):** The output value we want to predict. Here, $y$ is the house price. All $n$ labels form a **target vector** $\mathbf{y} \in \mathbb{R}^n$.
5. **Feature Space:** The $d$-dimensional geometric space in which each data point $\mathbf{x}^{(i)}$ is a point.

### D. Splitting the Dataset: Training, Validation, and Testing Data

A fundamental mistake in ML is testing a model on the exact same data it studied from. That is like giving a student the exact exam questions to memorize beforehand and then claiming they "understand" the subject when they score 100%.

To measure true understanding, we split our dataset into three disjoint subsets:

```
|<-------------------------- Full Dataset (100%) -------------------------->|
|                                                                           |
|  Training Set (60% - 70%)    |  Validation Set (15% - 20%) | Test Set     |
|  Used to learn parameters    |  Used to tune               | (15% - 20%)  |
|  (weights, coefficients)     |  hyperparameters & pick     | Held out     |
|                              |  best model                 | until final  |
|                              |                             | evaluation   |
```

- **Training Data ($\mathcal{D}_{\text{train}}$):** Used by the learning algorithm to adjust the model's internal **parameters**.
- **Validation Data ($\mathcal{D}_{\text{val}}$):** Used during development to compare different models and tune **hyperparameters** (such as $K$ in KNN, or $\lambda$ in Ridge Regression).
- **Testing Data ($\mathcal{D}_{\text{test}}$):** Kept in a "vault" and touched **only once** at the very end to estimate how well the final chosen model will perform on completely unseen real-world data.

### E. Model, Parameters, and Hyperparameters

- **Model ($f$ or $\hat{f}$):** A mathematical function (or structure like a decision tree) that maps input features $\mathbf{x}$ to an output prediction $\hat{y} = f(\mathbf{x})$. (The hat symbol $\hat{y}$ always denotes a *predicted* value, whereas $y$ denotes the *true* value.)
- **Parameters ($\boldsymbol{\theta}$ or $\mathbf{w}, b$):** Internal variables of the model whose values are **learned automatically from the training data** during training.
  - *Examples:* Slope $w$ and intercept $b$ in linear regression ($y = wx + b$); weights and biases in a neural network; split thresholds in a decision tree.
- **Hyperparameters:** Configuration settings chosen **by the human practitioner before training begins**. They control *how* the model learns or its capacity/complexity.
  - *Examples:* Number of neighbours $K$ in KNN; regularization strength $\lambda$ in Ridge regression; learning rate $\eta$ in gradient descent; maximum depth of a decision tree.

> [!IMPORTANT]
> **GATE Exam Distinction:** Parameters are learned from $\mathcal{D}_{\text{train}}$; Hyperparameters are tuned using $\mathcal{D}_{\text{val}}$ (or cross-validation) and cannot be learned directly by minimizing training loss alone (because minimizing training loss would always pick maximum complexity, e.g., $K=1$ in KNN or infinite tree depth).

### F. Training, Prediction, and Generalization

- **Training (Fitting):** The process of searching for the optimal parameter values $\boldsymbol{\theta}^*$ that minimize a **loss function** (error measure) on the training data.
- **Prediction (Inference):** Feeding a new input $\mathbf{x}_{\text{new}}$ into the trained model $\hat{f}(\mathbf{x}_{\text{new}})$ to obtain $\hat{y}$.
- **Generalization:** The ability of a trained model to perform accurately on **new, previously unseen data** drawn from the same underlying probability distribution as the training data. **Generalization is the ultimate goal of Machine Learning.**

### G. Underfitting vs. Overfitting

```
    UNDERFITTING (Too Simple)       GOOD FIT (Just Right)         OVERFITTING (Too Complex)
    High Train & High Test Error    Low Train & Low Test Error    ~0 Train Error, High Test Error
    
    y |   *   *                     y |   *   *                     y |   *   *
      | *   *   /                     | *   *  /---                   | *---*  /\
      |   /   *   *                   |   /---*   *                   |  / \--*  *
      | /   *                         | /   *                         | /   *
      +-------------- x               +-------------- x               +-------------- x
```

1. **Underfitting:** The model is too simple to capture the underlying pattern in the data (e.g., fitting a straight line to curved data).
   - *Symptoms:* **High training error** AND **high validation/test error**.
   - *Cause:* High **bias** (strong, overly simplistic assumptions).
   - *Fix:* Use a more flexible model, add relevant features, reduce regularization.
2. **Overfitting:** The model is too complex and memorizes random noise and quirks specific to the training set rather than the true signal.
   - *Symptoms:* **Very low training error**, but **high validation/test error** (a large gap between train and test error).
   - *Cause:* High **variance** (excessive sensitivity to small fluctuations in the training set).
   - *Fix:* Get more training data, reduce model complexity, apply regularization, prune trees, or use cross-validation.

### H. Data Leakage

**Data Leakage** occurs when information from outside the training dataset (especially from the validation or test set, or from future timestamps) accidentally leaks into the training process. This gives artificially inflated performance during evaluation, which collapses in real-world deployment.

**Classic Examples of Data Leakage:**
1. **Scaling/Normalizing before splitting:** Computing the mean $\mu$ and standard deviation $\sigma$ on the *entire* dataset before splitting into train and test. Test-set statistics leaked into training!
   - *Correct rule:* Always split first. Fit the scaler ($\mu_{\text{train}}, \sigma_{\text{train}}$) **only** on $\mathcal{D}_{\text{train}}$, and then use those exact $\mu_{\text{train}}, \sigma_{\text{train}}$ to transform $\mathcal{D}_{\text{val}}$ and $\mathcal{D}_{\text{test}}$.
2. **Target Leakage:** Including a feature that is only known *after* the target event happens (e.g., using `total_hospital_bill` to predict `will_patient_be_admitted` at admission time).
3. **Duplicate / Group Leakage:** Having near-duplicate rows or multiple records of the same patient/user split across both train and test sets.

### I. Basic Data Preprocessing

Real-world data is messy. Before feeding data into ML algorithms, we apply preprocessing:

1. **Handling Missing Values:**
   - Drop rows/columns (only if very few or mostly missing).
   - **Imputation:** Replace missing numerical values with the **mean** or **median** (median is robust to outliers) computed from $\mathcal{D}_{\text{train}}$, or categorical values with the **mode**.
2. **Feature Scaling:** Many algorithms (KNN, SVM, PCA, Gradient Descent, Ridge, MLP) are sensitive to feature scales. Suppose $x_1 \in [500, 3000]$ (area) and $x_2 \in [1, 5]$ (bedrooms). Without scaling, $x_1$ dominates distance calculations.
   - **Standardization (Z-score normalization):** Centers data at mean $0$ and standard deviation $1$:
     $$x_{\text{std}} = \frac{x - \mu}{\sigma}$$
   - **Min-Max Scaling (Normalization):** Rescales data to a fixed range $[0, 1]$:
     $$x_{\text{norm}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$
3. **Encoding Categorical Variables:** ML equations require numbers.
   - **Ordinal Encoding:** For ordered categories (e.g., `Low = 0, Medium = 1, High = 2`).
   - **One-Hot Encoding:** For unordered categories (e.g., `Red, Green, Blue` $\to$ three binary columns `[1,0,0]`, `[0,1,0]`, `[0,0,1]`). Avoids imposing a false numerical order like `Blue > Green > Red`.

#### Worked Example 1.1: Preprocessing Without Leakage
Suppose our training set has feature values $x_{\text{train}} = [10, 20, 30]$ and test set has $x_{\text{test}} = [40]$.
- Step 1: Compute statistics **only on training data**:
  $$\mu_{\text{train}} = \frac{10 + 20 + 30}{3} = 20, \quad \sigma_{\text{train}} = \sqrt{\frac{(10-20)^2 + (20-20)^2 + (30-20)^2}{3}} = \sqrt{\frac{200}{3}} \approx 8.165$$
- Step 2: Transform training data:
  $$x_{\text{train, std}} = \left[\frac{10-20}{8.165}, \frac{20-20}{8.165}, \frac{30-20}{8.165}\right] \approx [-1.225, 0, 1.225]$$
- Step 3: Transform test data using $\mu_{\text{train}}$ and $\sigma_{\text{train}}$ (NOT $\mu_{\text{test}}$!):
  $$x_{\text{test, std}} = \frac{40 - 20}{8.165} \approx 2.449$$

---
## 2. Supervised Learning

### A. What is Supervised Learning?

**Supervised Learning** is the branch of Machine Learning where the training dataset consists of **input-output pairs** $\{(\mathbf{x}^{(1)}, y^{(1)}), (\mathbf{x}^{(2)}, y^{(2)}), \dots, (\mathbf{x}^{(n)}, y^{(n)})\}$.
Each input vector $\mathbf{x}^{(i)}$ is paired with a known ground-truth label $y^{(i)}$ (acting as a "teacher" or "supervisor"). The goal is to learn a mapping function $\hat{f}: \mathcal{X} \to \mathcal{Y}$ that accurately predicts $y$ for new, unseen $\mathbf{x}$.

### B. Regression vs. Classification

Supervised learning tasks are divided into two main categories based on the **type of target variable $y$**:

| Property | Regression | Classification |
| :--- | :--- | :--- |
| **Target variable $y$** | **Continuous** numerical value ($y \in \mathbb{R}$) | **Discrete** category/class label ($y \in \{0, 1\}$ or $\{C_1, \dots, C_K\}$) |
| **Output meaning** | "How much?" / "How many?" | "Which category?" |
| **Examples** | Predicting house price, temperature, stock return, exam score | Email spam vs. ham, tumor malignant vs. benign, digit recognition (`0`-`9`) |
| **Geometric goal** | Fit a curve or surface *close to* the data points | Find a *decision boundary* that *separates* classes |
| **Typical Loss Functions** | MSE, MAE, Huber Loss | Cross-Entropy (Log Loss), Hinge Loss, 0-1 Loss |
| **Example Algorithms** | Linear Regression, Ridge Regression, Regression Trees, KNN Regressor | Logistic Regression, Naive Bayes, LDA, SVM, Decision Trees, KNN Classifier |

- **Binary Classification:** Exactly 2 classes, typically coded as $y \in \{0, 1\}$ or $y \in \{-1, +1\}$.
- **Multi-class Classification:** $K \ge 3$ mutually exclusive classes (e.g., classifying an iris flower into Setosa, Versicolor, or Virginica).

### C. Loss Functions, Training, and Prediction

How does a supervised learning algorithm know whether its parameters $\boldsymbol{\theta}$ are good or bad? Through a **Loss Function** (also called a **Cost Function** or **Objective Function**).

- **Loss Function $L(y^{(i)}, \hat{y}^{(i)})$:** Measures the penalty for predicting $\hat{y}^{(i)}$ when the true label is $y^{(i)}$ on a single training example.
  - For regression, a common loss is **Squared Error**: $L(y, \hat{y}) = (y - \hat{y})^2$.
  - For classification, a common loss is **0-1 Loss**: $L(y, \hat{y}) = \mathbb{I}(y \ne \hat{y})$ (which is $1$ if wrong, $0$ if right), or smooth surrogates like **Log Loss** and **Hinge Loss**.
- **Empirical Risk / Cost Function $J(\boldsymbol{\theta})$:** The average loss across the entire training set of $n$ examples:
  $$J(\boldsymbol{\theta}) = \frac{1}{n} \sum_{i=1}^{n} L\big(y^{(i)}, f(\mathbf{x}^{(i)}; \boldsymbol{\theta})\big)$$

**Training Loop (Conceptual):**
1. Initialize parameters $\boldsymbol{\theta}$ (e.g., to zero or small random numbers).
2. Compute predictions $\hat{y}^{(i)} = f(\mathbf{x}^{(i)}; \boldsymbol{\theta})$ on $\mathcal{D}_{\text{train}}$.
3. Compute the total cost $J(\boldsymbol{\theta})$.
4. Update $\boldsymbol{\theta}$ to reduce $J(\boldsymbol{\theta})$ (either via an exact closed-form formula like in Linear Regression, or iteratively via **Gradient Descent**).
5. Repeat until convergence. Once trained, freeze $\boldsymbol{\theta}^*$ and use $\hat{y} = f(\mathbf{x}_{\text{new}}; \boldsymbol{\theta}^*)$ for **prediction**.

---

## 3. Linear Regression

### A. Introduction

- **What problem does it solve?** Linear Regression predicts a continuous target variable $y$ as a **linear combination** of the input features $x_1, x_2, \dots, x_d$.
- **Why do we need it?** It is the simplest, most interpretable regression model, forms the foundation for Ridge Regression, Logistic Regression, and Neural Networks, and often serves as a strong baseline.

### B. Simple Linear Regression

When there is only **one** input feature $x \in \mathbb{R}$, the model fits a straight line:
$$\hat{y} = \beta_0 + \beta_1 x$$

- $\beta_0$ (or $b$): **Intercept** (the predicted value of $y$ when $x = 0$).
- $\beta_1$ (or $w$): **Slope / Coefficient** (how much $\hat{y}$ changes for a 1-unit increase in $x$).
- **Residual ($e_i$):** The vertical error between the true value $y_i$ and the predicted value $\hat{y}_i$ for data point $i$:
  $$e_i = y_i - \hat{y}_i = y_i - (\beta_0 + \beta_1 x_i)$$

```
   y ^
     |          * (x_3, y_3)
     |          |  <- Residual e_3 = y_3 - y_hat_3 (> 0)
     |        / |
     |      /---+ (x_3, y_hat_3)
     |    /
     |  /   * (x_2, y_2)   (e_2 < 0, below the line)
     | /
   b0+---------------------> x
```

### C. Multiple Linear Regression

When there are $d$ input features $x_1, x_2, \dots, x_d$, the model fits a $(d)$-dimensional **hyperplane**:
$$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_d x_d$$

To write this compactly in matrix form, we prepend a constant $1$ to every feature vector so $\mathbf{x}^{(i)} = [1, x_{i1}, x_{i2}, \dots, x_{id}]^T \in \mathbb{R}^{d+1}$ and $\boldsymbol{\beta} = [\beta_0, \beta_1, \dots, \beta_d]^T \in \mathbb{R}^{d+1}$. Stacking all $n$ rows into the **design matrix** $\mathbf{X} \in \mathbb{R}^{n \times (d+1)}$:
$$\hat{\mathbf{y}} = \mathbf{X}\boldsymbol{\beta}$$

### D. Assumptions of Linear Regression (LINE)

Classical Linear Regression assumes the data-generating process is $y_i = \beta_0 + \sum_{j=1}^d \beta_j x_{ij} + \varepsilon_i$, where $\varepsilon_i$ is random noise:
1. **L — Linearity:** The true relationship between $\mathbf{x}$ and the mean of $y$ is linear.
2. **I — Independence:** The error terms $\varepsilon_1, \dots, \varepsilon_n$ are statistically independent of each other.
3. **N — Normality of Errors:** For statistical inference (confidence intervals, $p$-values), $\varepsilon_i \sim \mathcal{N}(0, \sigma^2)$.
4. **E — Equal Variance (Homoscedasticity):** The variance of the errors $\text{Var}(\varepsilon_i) = \sigma^2$ is constant across all values of $\mathbf{x}$ (not fanning out).
5. *(For Multiple Linear Regression)* **No Perfect Multicollinearity:** No feature is an exact linear combination of other features (otherwise $\mathbf{X}^T\mathbf{X}$ is singular and not invertible).

### E. Parameter Estimation: Ordinary Least Squares (OLS) and Derivation

**Why Least Squares?**
If we just summed the residuals $\sum e_i$, positive and negative errors would cancel out. Instead, **Ordinary Least Squares (OLS)** minimizes the **Sum of Squared Errors (SSE)** (also called Residual Sum of Squares, RSS):
$$S(\beta_0, \beta_1) = \sum_{i=1}^{n} e_i^2 = \sum_{i=1}^{n} (y_i - \beta_0 - \beta_1 x_i)^2$$

#### Step-by-Step Derivation for Simple Linear Regression
To find $(\hat{\beta}_0, \hat{\beta}_1)$ that minimize $S(\beta_0, \beta_1)$, we take partial derivatives with respect to $\beta_0$ and $\beta_1$ and set them to $0$:

**Step 1: Differentiate with respect to $\beta_0$:**
$$\frac{\partial S}{\partial \beta_0} = \sum_{i=1}^{n} 2(y_i - \beta_0 - \beta_1 x_i)(-1) = 0$$
Divide by $-2$:
$$\sum_{i=1}^{n} y_i - n\beta_0 - \beta_1 \sum_{i=1}^{n} x_i = 0$$
Divide the entire equation by $n$ (noting $\bar{y} = \frac{1}{n}\sum y_i$ and $\bar{x} = \frac{1}{n}\sum x_i$):
$$\bar{y} - \hat{\beta}_0 - \hat{\beta}_1 \bar{x} = 0 \implies \boxed{\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}}$$
Notice a key property: **the OLS regression line always passes through the centroid $(\bar{x}, \bar{y})$!**

**Step 2: Differentiate with respect to $\beta_1$:**
$$\frac{\partial S}{\partial \beta_1} = \sum_{i=1}^{n} 2(y_i - \beta_0 - \beta_1 x_i)(-x_i) = 0$$
Divide by $-2$ and substitute $\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}$:
$$\sum_{i=1}^{n} x_i\big(y_i - (\bar{y} - \hat{\beta}_1 \bar{x}) - \hat{\beta}_1 x_i\big) = 0$$
Group terms with and without $\hat{\beta}_1$:
$$\sum_{i=1}^{n} x_i(y_i - \bar{y}) - \hat{\beta}_1 \sum_{i=1}^{n} x_i(x_i - \bar{x}) = 0$$
Since $\sum_{i=1}^n \bar{x}(y_i - \bar{y}) = \bar{x}\sum (y_i - \bar{y}) = 0$ and $\sum_{i=1}^n \bar{x}(x_i - \bar{x}) = 0$, we can subtract those zero terms to make the formula symmetric:
$$\boxed{\hat{\beta}_1 = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n} (x_i - \bar{x})^2} = \frac{\text{Cov}(x, y)}{\text{Var}(x)}}$$

#### Multiple Linear Regression: The Normal Equations
In matrix form, $S(\boldsymbol{\beta}) = \|\mathbf{y} - \mathbf{X}\boldsymbol{\beta}\|_2^2 = (\mathbf{y} - \mathbf{X}\boldsymbol{\beta})^T(\mathbf{y} - \mathbf{X}\boldsymbol{\beta})$.
Expanding and taking the gradient $\nabla_{\boldsymbol{\beta}} S(\boldsymbol{\beta}) = -2\mathbf{X}^T\mathbf{y} + 2\mathbf{X}^T\mathbf{X}\boldsymbol{\beta} = \mathbf{0}$ yields the **Normal Equations**:
$$\mathbf{X}^T\mathbf{X}\hat{\boldsymbol{\beta}} = \mathbf{X}^T\mathbf{y}$$
If $\mathbf{X}^T\mathbf{X}$ is invertible (full column rank), the unique closed-form solution is:
$$\boxed{\hat{\boldsymbol{\beta}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}}$$

**Geometric Intuition:** The vector $\hat{\mathbf{y}} = \mathbf{X}\hat{\boldsymbol{\beta}}$ is the **orthogonal projection** of $\mathbf{y}$ onto the column space of $\mathbf{X}$. That is why the residual vector $\mathbf{e} = \mathbf{y} - \hat{\mathbf{y}}$ is orthogonal to every column of $\mathbf{X}$: $\mathbf{X}^T(\mathbf{y} - \mathbf{X}\hat{\boldsymbol{\beta}}) = \mathbf{0}$.

### F. Evaluation Metrics for Regression

1. **Mean Squared Error (MSE):**
   $$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
   Penalizes large errors heavily (quadratic). Units are squared units of $y$.
2. **Root Mean Squared Error (RMSE):**
   $$\text{RMSE} = \sqrt{\text{MSE}} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$
   Same units as $y$, making it directly interpretable.
3. **Coefficient of Determination ($R^2$):**
   Measures the proportion of variance in $y$ explained by the model compared to a naive baseline that always predicts $\bar{y}$:
   $$R^2 = 1 - \frac{\text{SSE}}{\text{SST}} = 1 - \frac{\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}{\sum_{i=1}^{n}(y_i - \bar{y})^2}$$
   - $R^2 = 1$: Perfect fit ($\text{SSE} = 0$).
   - $R^2 = 0$: Model is no better than predicting the mean $\bar{y}$.
   - $R^2 < 0$: Possible on **test data** (or without an intercept) when predictions are worse than predicting $\bar{y}$.
   - *Note:* Adding any feature (even random noise) never decreases training $R^2$. **Adjusted $R^2$** penalizes unnecessary features: $R^2_{\text{adj}} = 1 - \frac{(1-R^2)(n-1)}{n-d-1}$.

### G. Complexity, Advantages, Limitations, and Exam Traps

- **Computational Complexity:** Closed-form Normal Equations take $O(nd^2 + d^3)$ time (computing $\mathbf{X}^T\mathbf{X}$ takes $O(nd^2)$, inverting a $(d+1)\times(d+1)$ matrix takes $O(d^3)$). When $d$ is very large ($d > 10^4$), we use **Gradient Descent** ($O(nd)$ per iteration) instead.
- **Advantages:** Fast, interpretable coefficients, convex objective (unique global minimum), closed-form solution.
- **Limitations:** Assumes linearity, sensitive to outliers (due to squared errors), fails when features are collinear or $d > n$ without regularization.
- **Common Exam Traps:**
  1. Confusing $\text{SSE}$ with $\text{MSE}$ (forgetting to divide by $n$).
  2. Thinking $R^2$ is always between $0$ and $1$ — on a test set, $R^2$ can be negative!
  3. Assuming a high $R^2$ implies causation or that the model is linear.

#### Worked Example 3.1: Simple Linear Regression (Complete Calculation)
Fit a line $\hat{y} = \beta_0 + \beta_1 x$ to the points $(1, 2), (2, 3), (3, 5), (4, 6)$. Compute MSE, RMSE, and $R^2$.

**Step 1: Compute means $\bar{x}$ and $\bar{y}$.**
$$\bar{x} = \frac{1+2+3+4}{4} = 2.5, \quad \bar{y} = \frac{2+3+5+6}{4} = 4.0$$

**Step 2: Compute $(x_i - \bar{x})(y_i - \bar{y})$ and $(x_i - \bar{x})^2$.**

| $i$ | $x_i$ | $y_i$ | $x_i - \bar{x}$ | $y_i - \bar{y}$ | $(x_i - \bar{x})(y_i - \bar{y})$ | $(x_i - \bar{x})^2$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 2 | $-1.5$ | $-2$ | $+3.0$ | $2.25$ |
| 2 | 2 | 3 | $-0.5$ | $-1$ | $+0.5$ | $0.25$ |
| 3 | 3 | 5 | $+0.5$ | $+1$ | $+0.5$ | $0.25$ |
| 4 | 4 | 6 | $+1.5$ | $+2$ | $+3.0$ | $2.25$ |
| **Sum** | | | $0$ | $0$ | **$7.0$** | **$5.0$** |

**Step 3: Compute $\hat{\beta}_1$ and $\hat{\beta}_0$.**
$$\hat{\beta}_1 = \frac{7.0}{5.0} = 1.4$$
$$\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x} = 4.0 - 1.4(2.5) = 4.0 - 3.5 = 0.5$$
So the fitted model is:
$$\hat{y} = 0.5 + 1.4x$$

**Step 4: Compute predictions, residuals, MSE, RMSE, and $R^2$.**
- $\hat{y}_1 = 0.5 + 1.4(1) = 1.9 \implies e_1 = 2 - 1.9 = 0.1 \implies e_1^2 = 0.01$
- $\hat{y}_2 = 0.5 + 1.4(2) = 3.3 \implies e_2 = 3 - 3.3 = -0.3 \implies e_2^2 = 0.09$
- $\hat{y}_3 = 0.5 + 1.4(3) = 4.7 \implies e_3 = 5 - 4.7 = 0.3 \implies e_3^2 = 0.09$
- $\hat{y}_4 = 0.5 + 1.4(4) = 6.1 \implies e_4 = 6 - 6.1 = -0.1 \implies e_4^2 = 0.01$

$$\text{SSE} = 0.01 + 0.09 + 0.09 + 0.01 = 0.20$$
$$\text{MSE} = \frac{0.20}{4} = 0.05, \quad \text{RMSE} = \sqrt{0.05} \approx 0.2236$$
$$\text{SST} = \sum (y_i - \bar{y})^2 = (-2)^2 + (-1)^2 + 1^2 + 2^2 = 10$$
$$R^2 = 1 - \frac{\text{SSE}}{\text{SST}} = 1 - \frac{0.20}{10} = 1 - 0.02 = 0.98$$
The line explains $98\%$ of the variance in $y$!

---
## 4. Ridge Regression

### A. Introduction: Why Regularization is Needed

Suppose you fit a high-degree polynomial (or a model with many correlated features) using Ordinary Least Squares (OLS). To wiggle through every noisy training point, the model often chooses **huge positive and negative coefficients** (e.g., $\beta_1 = +5000, \beta_2 = -4998$) that cancel each other out on the training set. When a new test point arrives with slightly different feature values, those huge weights explode the prediction error!

Furthermore, if $d > n$ (more features than samples) or if two features are perfectly collinear (e.g., $x_2 = 2x_1$), the matrix $\mathbf{X}^T\mathbf{X}$ is **singular** (non-invertible), so OLS has infinitely many solutions.

**Regularization** solves both problems by adding a **penalty on the size of the coefficients** to the loss function. This discourages overly complex models with giant weights and stabilizes matrix inversion.

### B. L1 vs. L2 Regularization (Conceptual Comparison)

There are two famous ways to penalize the weight vector $\mathbf{w} = [\beta_1, \dots, \beta_d]^T$:

| Property | **L2 Regularization (Ridge)** | **L1 Regularization (Lasso)** |
| :--- | :--- | :--- |
| **Penalty term** | $\lambda \sum_{j=1}^d \beta_j^2 = \lambda \|\mathbf{w}\|_2^2$ | $\lambda \sum_{j=1}^d |\beta_j| = \lambda \|\mathbf{w}\|_1$ |
| **Constraint geometry (2D)** | Circle: $\beta_1^2 + \beta_2^2 \le t$ | Diamond: $|\beta_1| + |\beta_2| \le t$ |
| **Effect on weights** | Shrinks all weights smoothly **toward zero**, but rarely sets them to *exact* zero | Shrinks weights and forces many irrelevant weights to **exact zero** |
| **Feature selection?** | No (keeps all features with small weights) | **Yes** (produces sparse models) |
| **Correlated features** | Shares weight evenly among correlated features | Tends to pick one and zero out the others |
| **Closed-form solution?** | **Yes** | No (requires iterative optimization) |

```
   L2 (Ridge): Circle Constraint          L1 (Lasso): Diamond Constraint
   Contour hits smooth circle             Contour hits sharp corner on axis
   (both b1 != 0 and b2 != 0)             (b1 = 0 -> sparse solution!)
          b2                                     b2
          ^                                      ^
        .-+-.   (MSE contours)                 /   \
       /  |  \  /  \                          /     \   /  \
      |   +---+-----* (OLS)                  +-------+--* (OLS)
       \  |  /                                \     /
        '-+-'-----> b1                         \   /------> b1
```

### C. Mathematical Formulation of Ridge Regression

Ridge Regression minimizes the **penalized residual sum of squares**:
$$J_{\text{ridge}}(\beta_0, \mathbf{w}) = \sum_{i=1}^{n} \left(y_i - \beta_0 - \sum_{j=1}^{d} \beta_j x_{ij}\right)^2 + \lambda \sum_{j=1}^{d} \beta_j^2$$

> [!NOTE]
> **Why is the intercept $\beta_0$ NOT penalized?**
> Penalizing $\beta_0$ would make predictions depend on the arbitrary origin of $y$ (e.g., measuring temperature in Kelvin vs. Celsius). Only the slope coefficients $\beta_1, \dots, \beta_d$ are penalized. In practice, we center $\mathbf{y}$ and standardize $\mathbf{X}$ first.

**Regularization Parameter ($\lambda \ge 0$):**
$\lambda$ is a **hyperparameter** controlling the trade-off between fitting the training data well and keeping weights small:
- **$\lambda = 0$:** Penalty vanishes $\implies$ reduces to **Ordinary Least Squares (OLS)**.
- **$\lambda \to \infty$:** Penalty dominates $\implies$ all slopes $\beta_1, \dots, \beta_d \to 0$, and the model simply predicts the constant mean $\hat{y} = \bar{y}$ (extreme underfitting).
- **Moderate $\lambda > 0$:** Reduces **variance** significantly at the cost of a small increase in **bias**, improving test generalization.

#### Closed-Form Solution
Assuming features are centered (or using a penalty matrix $\mathbf{I}_0$ with $0$ in the top-left entry for $\beta_0$ and $1$s elsewhere), taking the gradient with respect to $\boldsymbol{\beta}$ and setting it to $\mathbf{0}$ gives:
$$-2\mathbf{X}^T(\mathbf{y} - \mathbf{X}\boldsymbol{\beta}) + 2\lambda \mathbf{I}\boldsymbol{\beta} = \mathbf{0} \implies (\mathbf{X}^T\mathbf{X} + \lambda \mathbf{I})\hat{\boldsymbol{\beta}}_{\text{ridge}} = \mathbf{X}^T\mathbf{y}$$
$$\boxed{\hat{\boldsymbol{\beta}}_{\text{ridge}} = (\mathbf{X}^T\mathbf{X} + \lambda \mathbf{I})^{-1}\mathbf{X}^T\mathbf{y}}$$

**Why is $(\mathbf{X}^T\mathbf{X} + \lambda \mathbf{I})$ ALWAYS invertible for $\lambda > 0$?**
Because $\mathbf{X}^T\mathbf{X}$ is positive semi-definite (eigenvalues $\mu_j \ge 0$). Adding $\lambda \mathbf{I}$ shifts every eigenvalue to $\mu_j + \lambda > 0$. Since all eigenvalues are strictly positive, the matrix is strictly positive definite and **always invertible** — even when $d > n$ or features are collinear!

### D. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** $O(nd^2 + d^3)$ for closed-form; $O(nd)$ per iteration for gradient descent.
- **Advantages:** Prevents overfitting, handles multicollinearity and $d > n$, unique closed-form solution.
- **Limitations:** Does not perform feature selection (all coefficients remain non-zero); **requires feature scaling** before fitting (otherwise features with smaller numerical units get penalized more heavily!).
- **Common Exam Traps:**
  1. Forgetting to standardize features before applying Ridge Regression.
  2. Thinking $\lambda$ is a learned parameter (it is a hyperparameter tuned via validation).
  3. Penalizing the intercept $\beta_0$.

#### Worked Example 4.1: Numerical Ridge Regression (1D Centered Data)
Suppose centered data has $(x_1, y_1) = (-1, -2)$ and $(x_2, y_2) = (1, 2)$ (so $\beta_0 = 0$). Compute the slope $\hat{\beta}_1$ for OLS ($\lambda = 0$) and for Ridge Regression with $\lambda = 2$.
- Here $\mathbf{X} = \begin{bmatrix} -1 \\ 1 \end{bmatrix}$ and $\mathbf{y} = \begin{bmatrix} -2 \\ 2 \end{bmatrix}$.
- $\mathbf{X}^T\mathbf{X} = (-1)^2 + 1^2 = 2$, and $\mathbf{X}^T\mathbf{y} = (-1)(-2) + (1)(2) = 4$.
- **OLS ($\lambda = 0$):** $\hat{\beta}_{\text{OLS}} = \frac{4}{2} = 2.0$.
- **Ridge ($\lambda = 2$):** $\hat{\beta}_{\text{ridge}} = \frac{\mathbf{X}^T\mathbf{y}}{\mathbf{X}^T\mathbf{X} + \lambda} = \frac{4}{2 + 2} = \frac{4}{4} = 1.0$.
Notice how $\lambda = 2$ shrunk the slope from $2.0$ down to $1.0$!

---

## 5. Logistic Regression

### A. Introduction: Why Not Use Linear Regression for Classification?

Suppose we want to predict whether a tumor is **Malignant ($y = 1$)** or **Benign ($y = 0$)** based on tumor size $x$.
If we try to use Linear Regression ($\hat{y} = \beta_0 + \beta_1 x$):
1. Linear regression can output $\hat{y} = 1.7$ or $\hat{y} = -0.4$, which are meaningless as probabilities (probabilities must lie in $[0, 1]$).
2. A single extreme outlier (a very large malignant tumor) tilts the regression line heavily to the right, shifting the $0.5$ cutoff and misclassifying many borderline tumors!

**Logistic Regression** solves this by passing the linear score $z = \mathbf{w}^T\mathbf{x} + b$ through a squashing function called the **Sigmoid function**, turning any real number into a valid probability in $(0, 1)$.

> [!WARNING]
> **Name Trap:** Despite having "Regression" in its name, **Logistic Regression is a CLASSIFICATION algorithm**, not a regression algorithm! It is called "regression" because it models the continuous log-odds via a linear regression equation.

### B. The Sigmoid Function, Log-Odds, and Probability Interpretation

Let the linear combination (called the **logit** or **score**) be:
$$z = \mathbf{w}^T\mathbf{x} + b = w_1 x_1 + w_2 x_2 + \dots + w_d x_d + b$$

The **Sigmoid (Logistic) Function** $\sigma(z)$ maps $z \in (-\infty, +\infty)$ to $\hat{p} \in (0, 1)$:
$$\hat{p} = P(y = 1 \mid \mathbf{x}) = \sigma(z) = \frac{1}{1 + e^{-z}} = \frac{e^z}{1 + e^z}$$

```
  sigma(z)
   1.0 |               .---""""""
       |            .-'
   0.5 |-----------*-------------  (Threshold = 0.5 at z = 0)
       |        .-'
   0.0 |""""""-'
       +-----------+------------> z
                   0
```

**Key Properties of $\sigma(z)$:**
1. $\sigma(0) = \frac{1}{1 + e^0} = 0.5$.
2. As $z \to +\infty$, $\sigma(z) \to 1$. As $z \to -\infty$, $\sigma(z) \to 0$.
3. Symmetry: $\sigma(-z) = 1 - \sigma(z)$.
4. Clean derivative (crucial for gradient descent):
   $$\sigma'(z) = \sigma(z)\big(1 - \sigma(z)\big)$$

#### Log-Odds (Logit) Derivation
Notice that if $\hat{p} = \frac{1}{1 + e^{-z}}$, then $1 - \hat{p} = \frac{e^{-z}}{1 + e^{-z}}$. Dividing $\hat{p}$ by $1 - \hat{p}$ gives the **Odds** of class $1$:
$$\text{Odds} = \frac{\hat{p}}{1 - \hat{p}} = e^z$$
Taking the natural logarithm ($\ln$) of both sides gives the **Log-Odds (Logit)**:
$$\ln\left(\frac{\hat{p}}{1 - \hat{p}}\right) = z = \mathbf{w}^T\mathbf{x} + b$$
**Interpretation:** Logistic Regression assumes that the **log-odds** of $y=1$ is a linear function of the features $\mathbf{x}$. Increasing $x_j$ by $1$ unit increases the log-odds by $w_j$, which multiplies the odds by $e^{w_j}$.

### C. Linear Decision Boundary and Decision Threshold

To turn the predicted probability $\hat{p} = P(y=1 \mid \mathbf{x})$ into a discrete class prediction $\hat{y} \in \{0, 1\}$, we choose a **decision threshold** $\tau$ (default $\tau = 0.5$):
$$\hat{y} = \begin{cases} 1 & \text{if } \hat{p} \ge \tau \\ 0 & \text{if } \hat{p} < \tau \end{cases}$$

When $\tau = 0.5$, the condition $\sigma(z) \ge 0.5$ is mathematically identical to $z \ge 0$, i.e.:
$$\mathbf{w}^T\mathbf{x} + b = 0$$
This equation defines a **hyperplane** in $\mathbb{R}^d$ (a line in 2D, a plane in 3D). Thus, Logistic Regression is a **linear classifier** with a **linear decision boundary**!
*(Note: In medical diagnosis or fraud detection, we might lower $\tau$ to $0.2$ to catch more positive cases at the cost of more false positives.)*

### D. Logistic Loss (Binary Cross-Entropy) and Parameter Estimation

**Why not use MSE loss $\frac{1}{n}\sum (y_i - \sigma(z_i))^2$?**
Because $\sigma(z)$ is non-linear, plugging it into MSE creates a **non-convex** surface with many flat regions and local minima, making optimization difficult.

Instead, we maximize the **Likelihood** of the observed labels (Maximum Likelihood Estimation, MLE), which is equivalent to minimizing the **Negative Log-Likelihood**, known as **Logistic Loss** or **Binary Cross-Entropy (BCE)**:
$$L(y_i, \hat{p}_i) = -\Big[ y_i \ln(\hat{p}_i) + (1 - y_i) \ln(1 - \hat{p}_i) \Big]$$

Look at how intuitive this single formula is:
- If $y_i = 1$: $L = -\ln(\hat{p}_i)$. If $\hat{p}_i \to 1$, loss $\to 0$. If $\hat{p}_i \to 0$, loss $\to +\infty$ (massive penalty for being confidently wrong!).
- If $y_i = 0$: $L = -\ln(1 - \hat{p}_i)$. If $\hat{p}_i \to 0$, loss $\to 0$. If $\hat{p}_i \to 1$, loss $\to +\infty$.

The total cost function across $n$ samples is **convex** (has a single global minimum!):
$$J(\mathbf{w}, b) = -\frac{1}{n} \sum_{i=1}^{n} \Big[ y_i \ln(\hat{p}_i) + (1 - y_i) \ln(1 - \hat{p}_i) \Big]$$

Unlike Linear Regression, Logistic Regression has **no closed-form solution**. We find $(\mathbf{w}, b)$ iteratively using **Gradient Descent**:
$$\frac{\partial J}{\partial w_j} = \frac{1}{n} \sum_{i=1}^{n} (\hat{p}_i - y_i) x_{ij}, \qquad \frac{\partial J}{\partial b} = \frac{1}{n} \sum_{i=1}^{n} (\hat{p}_i - y_i)$$
$$w_j \leftarrow w_j - \eta \frac{\partial J}{\partial w_j}, \qquad b \leftarrow b - \eta \frac{\partial J}{\partial b}$$
where $\eta > 0$ is the **learning rate**.

### E. Linear Regression vs. Logistic Regression

| Feature | Linear Regression | Logistic Regression |
| :--- | :--- | :--- |
| **Task** | Regression ($y \in \mathbb{R}$) | Classification ($y \in \{0, 1\}$) |
| **Output** | Unbounded real number $\hat{y} = \mathbf{w}^T\mathbf{x} + b$ | Probability $\hat{p} = \sigma(\mathbf{w}^T\mathbf{x} + b) \in (0, 1)$ |
| **Loss Function** | Mean Squared Error (MSE) | Binary Cross-Entropy (Log Loss) |
| **Closed-form solution?** | Yes ($\hat{\boldsymbol{\beta}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$) | No (uses Gradient Descent / Newton's method) |
| **Sensitivity to outliers** | High | Moderate (bounded influence via sigmoid) |

### F. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** $O(nd)$ per gradient descent iteration; prediction is $O(d)$.
- **Advantages:** Outputs calibrated probabilities, fast, interpretable weights (via log-odds), convex loss, works well for linearly separable data.
- **Limitations:** Cannot learn non-linear decision boundaries without manual feature engineering (e.g., polynomial features); if data is *perfectly* linearly separable without regularization, weights $\mathbf{w}$ grow toward $\pm \infty$ to push $\sigma(z) \to 1$ or $0$.
- **Common Exam Traps:**
  1. Thinking Logistic Regression is a regression model.
  2. Forgetting that $\sigma(z) = 0.5$ corresponds to $z = 0$ (not $z = 0.5$).
  3. Computing $\text{Odds}$ instead of $\text{Probability}$ (if $\text{Odds} = 3$, then $\hat{p} = \frac{3}{1+3} = 0.75$, NOT $3$).

#### Worked Example 5.1: Logistic Regression Prediction & Loss
A trained logistic regression model for predicting exam pass ($y=1$) vs. fail ($y=0$) from hours studied ($x_1$) and mock test score ($x_2$) has $w_1 = 0.8$, $w_2 = 0.05$, and $b = -5$.
For a student with $x_1 = 5$ hours and $x_2 = 60$, whose true label is $y = 1$:
1. **Linear score $z$:**
   $$z = 0.8(5) + 0.05(60) - 5 = 4.0 + 3.0 - 5.0 = 2.0$$
2. **Predicted probability $\hat{p}$:**
   $$\hat{p} = \sigma(2.0) = \frac{1}{1 + e^{-2}} \approx \frac{1}{1 + 0.1353} = \frac{1}{1.1353} \approx 0.8808$$
3. **Classification (with $\tau = 0.5$):** Since $0.8808 \ge 0.5$ (equivalently $z = 2.0 \ge 0$), predict $\hat{y} = 1$ (Pass).
4. **Log-Odds:** $\ln\left(\frac{0.8808}{1 - 0.8808}\right) = z = 2.0$.
5. **Logistic Loss:** Since $y = 1$,
   $$L = -\ln(0.8808) \approx 0.1269$$

---
## 6. K-Nearest Neighbours (KNN)

### A. Introduction: Instance-Based (Lazy) Learning

- **What problem does it solve?** KNN can perform both **classification** and **regression** without assuming any parametric formula (like a line or hyperplane) for the data.
- **Intuition:** *"Tell me who your neighbours are, and I will tell you who you are."* If a new house is located next to 3 luxury villas, it is probably also a luxury villa.
- **Instance-Based / Lazy Learning:** Unlike Linear or Logistic Regression (which learn parameters $\mathbf{w}$ during training and then discard the training data), KNN does **no real work during training**. It simply stores the entire training dataset in memory ($O(1)$ training time). All computation happens at **prediction time** ($O(nd)$), which is why it is called a **lazy learner** and a **non-parametric** algorithm.

### B. Distance Measures

To find the "nearest" neighbours between a query point $\mathbf{q} = (q_1, \dots, q_d)$ and a training point $\mathbf{x} = (x_1, \dots, x_d)$, we need a distance metric:

1. **Euclidean Distance ($L_2$ norm):** The straight-line ("as the crow flies") distance:
   $$d_{\text{Euclidean}}(\mathbf{q}, \mathbf{x}) = \sqrt{\sum_{j=1}^{d} (q_j - x_j)^2}$$
2. **Manhattan Distance ($L_1$ norm / City-Block distance):** The sum of absolute coordinate differences (moving only along grid axes):
   $$d_{\text{Manhattan}}(\mathbf{q}, \mathbf{x}) = \sum_{j=1}^{d} |q_j - x_j|$$
3. **Minkowski Distance ($L_p$ norm):** Generalizes both ($p=2$ is Euclidean, $p=1$ is Manhattan):
   $$d_{\text{Minkowski}}(\mathbf{q}, \mathbf{x}) = \left(\sum_{j=1}^{d} |q_j - x_j|^p\right)^{1/p}$$

### C. How KNN Works (Classification and Regression)

Given a hyperparameter $K \in \{1, 2, \dots, n\}$ and a query point $\mathbf{q}$:
1. Compute the distance from $\mathbf{q}$ to every point in $\mathcal{D}_{\text{train}}$.
2. Pick the $K$ training points with the **smallest distances** (the $K$ nearest neighbours, denoted $\mathcal{N}_K(\mathbf{q})$).
3. **For Classification:** Predict the **majority class** among the $K$ neighbours (mode):
   $$\hat{y} = \arg\max_{c} \sum_{i \in \mathcal{N}_K(\mathbf{q})} \mathbb{I}(y^{(i)} = c)$$
   *(Distance-weighted KNN gives closer neighbours a larger vote, e.g., weight $1/d_i$.)*
4. **For Regression:** Predict the **average (mean)** target value of the $K$ neighbours:
   $$\hat{y} = \frac{1}{K} \sum_{i \in \mathcal{N}_K(\mathbf{q})} y^{(i)}$$

### D. Choosing $K$ and Decision Boundaries

- **Small $K$ (e.g., $K = 1$):**
  - The decision boundary is jagged and follows **Voronoi cells** around every training point.
  - Training error for $K=1$ is **always $0\%$** (because every training point's nearest neighbour is itself!).
  - **Low bias, high variance $\implies$ Overfitting** (very sensitive to noisy outliers).
- **Large $K$ (e.g., $K = n$):**
  - The decision boundary becomes very smooth.
  - When $K = n$, KNN always predicts the global majority class (classification) or global mean $\bar{y}$ (regression) regardless of $\mathbf{q}$!
  - **High bias, low variance $\implies$ Underfitting**.
- **Choosing $K$:** Use **Cross-Validation** on the validation set. For binary classification, **choose an odd $K$** (e.g., $3, 5, 7$) to avoid ties in majority voting.

### E. Importance of Feature Scaling

Suppose Feature 1 is `Salary` (range $20{,}000$ to $200{,}000$) and Feature 2 is `Age` (range $20$ to $60$). A difference of $30$ years in Age contributes $30^2 = 900$ to squared Euclidean distance, whereas a tiny difference of $1000$ in Salary contributes $1{,}000{,}000$! `Salary` completely drowns out `Age`.
**Rule:** Always **standardize** or **min-max scale** features before using KNN!

### F. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** Training: $O(1)$. Prediction for 1 query point (brute force): $O(nd)$ to compute $n$ distances in $d$ dimensions, plus $O(n \log K)$ or $O(n)$ selection. Space complexity: $O(nd)$ to store the dataset.
- **Advantages:** Simple, no training phase, naturally handles multi-class classification and non-linear decision boundaries.
- **Limitations:** Slow at prediction time for large $n$, high memory usage, **curse of dimensionality** (in high $d$, all points become roughly equidistant), requires feature scaling, sensitive to imbalanced classes (large $K$ favours the majority class).
- **Common Exam Traps:**
  1. Thinking $K=1$ is the best because training accuracy is $100\%$.
  2. Forgetting that increasing $K$ *decreases* variance and *increases* bias (opposite of tree depth or polynomial degree!).
  3. Computing distances without scaling when features have vastly different ranges.

#### Worked Example 6.1: KNN Classification and Regression
Training data (2D):
- $A = (1, 1)$, Class = `+`, $y_{\text{reg}} = 10$
- $B = (2, 2)$, Class = `+`, $y_{\text{reg}} = 14$
- $C = (4, 3)$, Class = `-`, $y_{\text{reg}} = 20$
- $D = (5, 5)$, Class = `-`, $y_{\text{reg}} = 30$

Query point: $\mathbf{q} = (3, 2)$. Predict for **$K = 3$** using **Euclidean distance** and **Manhattan distance**.

1. **Compute distances from $\mathbf{q} = (3, 2)$:**
   - To $A(1, 1)$: $d_{\text{Euc}} = \sqrt{(3-1)^2 + (2-1)^2} = \sqrt{4 + 1} = \sqrt{5} \approx 2.236$; $\quad d_{\text{Man}} = |3-1| + |2-1| = 3$.
   - To $B(2, 2)$: $d_{\text{Euc}} = \sqrt{(3-2)^2 + (2-2)^2} = \sqrt{1} = 1.0$; $\quad d_{\text{Man}} = |3-2| + |2-2| = 1$.
   - To $C(4, 3)$: $d_{\text{Euc}} = \sqrt{(3-4)^2 + (2-3)^2} = \sqrt{1 + 1} = \sqrt{2} \approx 1.414$; $\quad d_{\text{Man}} = |3-4| + |2-3| = 2$.
   - To $D(5, 5)$: $d_{\text{Euc}} = \sqrt{(3-5)^2 + (2-5)^2} = \sqrt{4 + 9} = \sqrt{13} \approx 3.606$; $\quad d_{\text{Man}} = |3-5| + |2-5| = 5$.

2. **Sort and pick $K = 3$ nearest neighbours:**
   Both Euclidean and Manhattan give the same top 3 neighbours: **$B$ ($1.0$), $C$ ($1.414$), and $A$ ($2.236$)**.
   - **Classification ($K=3$):** Neighbours are $B(+), C(-), A(+)$. Vote: two `+` vs. one `-`. Prediction: **`+`**.
   - **Regression ($K=3$):** Average of $y_{\text{reg}}$ for $B, C, A$:
     $$\hat{y} = \frac{14 + 20 + 10}{3} = \frac{44}{3} \approx 14.67$$

---

## 7. Naive Bayes Classifier

### A. Introduction: Probabilistic Classification via Bayes' Theorem

- **What problem does it solve?** Naive Bayes is a fast, probabilistic **classification** algorithm that predicts the probability of each class $C_k$ given input features $\mathbf{x} = (x_1, x_2, \dots, x_d)$, and picks the most probable class.
- **Bayes' Theorem:**
  $$P(C_k \mid \mathbf{x}) = \frac{P(\mathbf{x} \mid C_k) \, P(C_k)}{P(\mathbf{x})}$$
  - **Posterior Probability $P(C_k \mid \mathbf{x})$:** Probability of class $C_k$ *after* seeing features $\mathbf{x}$.
  - **Prior Probability $P(C_k)$:** Overall frequency of class $C_k$ in the training data *before* seeing $\mathbf{x}$.
  - **Likelihood $P(\mathbf{x} \mid C_k)$:** Probability of observing feature combination $\mathbf{x}$ given that the sample belongs to class $C_k$.
  - **Evidence $P(\mathbf{x})$:** Marginal probability of $\mathbf{x}$. Since $P(\mathbf{x})$ is **identical for all classes $C_k$**, we can ignore the denominator when comparing classes!

### B. The "Naive" Conditional Independence Assumption

Estimating the joint likelihood $P(x_1, x_2, \dots, x_d \mid C_k)$ directly is impossible when $d$ is large (e.g., for $d=100$ binary features, there are $2^{100}$ combinations!).

Naive Bayes makes one bold, simplifying (**"naive"**) assumption:
> **All features $x_1, x_2, \dots, x_d$ are conditionally independent of each other given the class label $C_k$.**

Mathematically, this factors the joint likelihood into a simple product of 1D likelihoods:
$$P(x_1, x_2, \dots, x_d \mid C_k) = \prod_{j=1}^{d} P(x_j \mid C_k)$$

**Maximum A Posteriori (MAP) Decision Rule:**
$$\hat{y} = \arg\max_{C_k} \, P(C_k) \prod_{j=1}^{d} P(x_j \mid C_k)$$

*(In practice, multiplying many small probabilities causes floating-point underflow, so computers maximize the sum of logarithms instead: $\hat{y} = \arg\max_{C_k} \left[ \ln P(C_k) + \sum_{j=1}^d \ln P(x_j \mid C_k) \right]$.)*

### C. Variants of Naive Bayes

Depending on the data type of features $x_j$, we use different likelihood models:

1. **Multinomial Naive Bayes (Discrete Counts / Text Classification):**
   Used when features represent word counts or frequencies in a document (e.g., spam filtering).
   $$P(w_j \mid C_k) = \frac{\text{count}(w_j, C_k)}{\sum_{w \in V} \text{count}(w, C_k)}$$
   where $V$ is the vocabulary of size $|V|$.
2. **Gaussian Naive Bayes (Continuous Features):**
   Assumes each continuous feature $x_j$ within class $C_k$ follows a Normal (Gaussian) distribution $\mathcal{N}(\mu_{j,k}, \sigma_{j,k}^2)$:
   $$P(x_j \mid C_k) = \frac{1}{\sqrt{2\pi \sigma_{j,k}^2}} \exp\left( -\frac{(x_j - \mu_{j,k})^2}{2\sigma_{j,k}^2} \right)$$
   During training, we simply compute the sample mean $\mu_{j,k}$ and variance $\sigma_{j,k}^2$ of feature $j$ for each class $k$.

### D. The Zero-Frequency Problem and Laplace Smoothing

**Problem:** Suppose the word `"lottery"` never appeared in any `Not-Spam` training email, so $P(\text{"lottery"} \mid \text{Not-Spam}) = 0$. Because Naive Bayes *multiplies* probabilities, the entire posterior becomes $P(\text{Not-Spam} \mid \mathbf{x}) = P(\text{Not-Spam}) \times \dots \times 0 \times \dots = 0$, completely wiping out all other evidence!

**Solution — Laplace (Additive) Smoothing:**
Add a small pseudocount $\alpha > 0$ (usually $\alpha = 1$) to every numerator, and adjust the denominator so probabilities still sum to $1$:
- **For categorical feature $x_j$ with $v_j$ possible values:**
  $$P(x_j = a \mid C_k) = \frac{\text{count}(x_j = a, C_k) + \alpha}{N_k + \alpha \cdot v_j}$$
- **For Multinomial NB (vocabulary size $|V|$):**
  $$P(w_j \mid C_k) = \frac{\text{count}(w_j, C_k) + \alpha}{\text{Total words in } C_k + \alpha |V|}$$

### E. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** Training is extremely fast: $O(nd)$ (just counting frequencies or computing means/variances). Prediction: $O(Cd)$ where $C$ is the number of classes.
- **Advantages:** Blazing fast, works well with small training sets and very high dimensions (text/NLP), handles missing values easily, naturally multi-class.
- **Limitations:** Conditional independence is rarely true in reality; **predicted probabilities are often poorly calibrated** (pushed toward $0$ or $1$), even though the *predicted class* (ranking) is often accurate!
- **Common Exam Traps:**
  1. Forgetting the $|V|$ (or number of feature values $v_j$) in the denominator of Laplace smoothing!
  2. Multiplying probabilities without noticing a $0$ likelihood when Laplace smoothing is NOT used.
  3. Confusing $P(\mathbf{x} \mid C_k)$ (likelihood) with $P(C_k \mid \mathbf{x})$ (posterior).

#### Worked Example 7.1: Discrete Naive Bayes with Laplace Smoothing
We have 5 emails (Vocabulary size $|V| = 4$: `offer, free, meeting, project`):
- **Spam (2 emails):** E1: `"offer free"`, E2: `"free"` $\implies$ Total words in Spam = $3$.
- **Ham (3 emails):** E3: `"meeting project"`, E4: `"project"`, E5: `"meeting"` $\implies$ Total words in Ham = $4$.

Classify a new email: **`"free meeting"`** using Multinomial Naive Bayes with **Laplace smoothing ($\alpha = 1$)**.

1. **Prior Probabilities:**
   $$P(\text{Spam}) = \frac{2}{5} = 0.4, \qquad P(\text{Ham}) = \frac{3}{5} = 0.6$$

2. **Word Likelihoods with $\alpha = 1, |V| = 4$:**
   - Denominator for Spam: $3 + 1 \times 4 = 7$.
     - $P(\text{"free"} \mid \text{Spam}) = \frac{2 + 1}{7} = \frac{3}{7}$
     - $P(\text{"meeting"} \mid \text{Spam}) = \frac{0 + 1}{7} = \frac{1}{7}$
   - Denominator for Ham: $4 + 1 \times 4 = 8$.
     - $P(\text{"free"} \mid \text{Ham}) = \frac{0 + 1}{8} = \frac{1}{8}$
     - $P(\text{"meeting"} \mid \text{Ham}) = \frac{2 + 1}{8} = \frac{3}{8}$

3. **Unnormalized Posteriors (Numerator of Bayes' Theorem):**
   - $\text{Score}(\text{Spam}) = P(\text{Spam}) \cdot P(\text{"free"} \mid \text{Spam}) \cdot P(\text{"meeting"} \mid \text{Spam}) = \frac{2}{5} \cdot \frac{3}{7} \cdot \frac{1}{7} = \frac{6}{245} \approx 0.02449$
   - $\text{Score}(\text{Ham}) = P(\text{Ham}) \cdot P(\text{"free"} \mid \text{Ham}) \cdot P(\text{"meeting"} \mid \text{Ham}) = \frac{3}{5} \cdot \frac{1}{8} \cdot \frac{3}{8} = \frac{9}{320} \approx 0.02813$

4. **Normalized Posterior Probabilities:**
   $$P(\text{Ham} \mid \text{"free meeting"}) = \frac{0.02813}{0.02449 + 0.02813} \approx 0.5346 \quad (> 0.4654)$$
   **Prediction:** **`Ham`**.

---
## 8. Linear Discriminant Analysis (LDA)

### A. Introduction

- **What problem does it solve?** Linear Discriminant Analysis (LDA) is a **supervised** algorithm used for both **classification** and **supervised dimensionality reduction**.
- **Intuition:** Suppose you have 2D data points belonging to two classes (`+` and `-`), and you want to project them onto a single 1D line $\mathbf{w}$. If you project onto a bad direction, the two classes overlap completely. LDA finds the direction $\mathbf{w}$ that **pushes the class means as far apart as possible** while **keeping each class as tight (compact) as possible**.

```
   Bad Projection (Classes Overlap)          Good LDA Projection (Classes Separated)
          x2 ^                                      x2 ^
             |   + +                                   |   + +
             |  + +   - -                              |  + +   - -
             |       - -                               |       - -
             +-------------> x1 (w)                    +-------------> x1
             [++++----]  (Overlap!)                      \   \   \   (Project onto w)
                                                          [+++]   [---] (Separated!)
```

### B. Mathematical Formulation: Fisher's LDA (Two Classes)

Suppose we have $n$ samples in $\mathbb{R}^d$ belonging to two classes $C_1$ (with $n_1$ samples, mean $\boldsymbol{\mu}_1$) and $C_2$ (with $n_2$ samples, mean $\boldsymbol{\mu}_2$). We want to find a unit vector $\mathbf{w} \in \mathbb{R}^d$ to project every point $\mathbf{x}_i$ onto a 1D scalar $z_i = \mathbf{w}^T\mathbf{x}_i$.

1. **Between-Class Scatter Matrix ($\mathbf{S}_B$):** Measures how far apart the class means are:
   $$\mathbf{S}_B = (\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)^T$$
   When projected onto $\mathbf{w}$, the squared distance between projected means is $(\tilde{\mu}_1 - \tilde{\mu}_2)^2 = \mathbf{w}^T \mathbf{S}_B \mathbf{w}$. We want this to be **LARGE**.

2. **Within-Class Scatter Matrix ($\mathbf{S}_W$):** Measures how spread out the points are *inside* each class:
   $$\mathbf{S}_W = \sum_{\mathbf{x} \in C_1} (\mathbf{x} - \boldsymbol{\mu}_1)(\mathbf{x} - \boldsymbol{\mu}_1)^T + \sum_{\mathbf{x} \in C_2} (\mathbf{x} - \boldsymbol{\mu}_2)(\mathbf{x} - \boldsymbol{\mu}_2)^T$$
   When projected onto $\mathbf{w}$, the total within-class variance is $\mathbf{w}^T \mathbf{S}_W \mathbf{w}$. We want this to be **SMALL**.

3. **Fisher's Criterion $J(\mathbf{w})$:** Maximize the ratio of between-class scatter to within-class scatter:
   $$J(\mathbf{w}) = \frac{\mathbf{w}^T \mathbf{S}_B \mathbf{w}}{\mathbf{w}^T \mathbf{S}_W \mathbf{w}}$$
   Taking the derivative with respect to $\mathbf{w}$ and setting it to $\mathbf{0}$ leads to the generalized eigenvalue problem $\mathbf{S}_B \mathbf{w} = \lambda \mathbf{S}_W \mathbf{w}$. For two classes, $\mathbf{S}_B \mathbf{w}$ always points in the direction of $(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)$, giving the exact closed-form discriminant direction:
   $$\boxed{\mathbf{w}^* \propto \mathbf{S}_W^{-1}(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)}$$

### C. Probabilistic LDA: Assumptions and Decision Boundary

From a probabilistic viewpoint (Gaussian Generative Model), LDA assumes:
1. Features within each class $C_k$ follow a multivariate Gaussian distribution: $\mathbf{x} \mid (y = k) \sim \mathcal{N}(\boldsymbol{\mu}_k, \mathbf{\Sigma})$.
2. **Equal Covariance Assumption:** All classes share the **exact same covariance matrix $\mathbf{\Sigma}$** (if each class has its own $\mathbf{\Sigma}_k$, the boundary becomes curved/quadratic, giving **Quadratic Discriminant Analysis, QDA**).

Under this assumption, comparing $\ln P(y=1 \mid \mathbf{x}) \ge \ln P(y=0 \mid \mathbf{x})$ cancels out the quadratic $\mathbf{x}^T\mathbf{\Sigma}^{-1}\mathbf{x}$ term, leaving a **linear decision boundary**:
$$\mathbf{w}^T\mathbf{x} + b = 0, \quad \text{where } \mathbf{w} = \mathbf{\Sigma}^{-1}(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_0)$$

### D. LDA as Dimensionality Reduction & LDA vs. PCA

For $C$ classes, the between-class scatter matrix $\mathbf{S}_B = \sum_{k=1}^C n_k (\boldsymbol{\mu}_k - \boldsymbol{\mu})(\boldsymbol{\mu}_k - \boldsymbol{\mu})^T$ has rank at most $C - 1$ (because $C$ class means lie in at most a $(C-1)$-dimensional affine subspace). Therefore, **LDA can reduce data to at most $C - 1$ dimensions** (e.g., at most $1$ dimension for $2$ classes, at most $2$ dimensions for $3$ classes).

| Aspect | **LDA** | **PCA** |
| :--- | :--- | :--- |
| **Learning Type** | **Supervised** (uses class labels $y$) | **Unsupervised** (ignores class labels) |
| **Objective** | Maximize **class separability** ($\mathbf{S}_B / \mathbf{S}_W$) | Maximize **total variance** of data |
| **Matrix Eigendecomposed** | $\mathbf{S}_W^{-1}\mathbf{S}_B$ | Covariance matrix $\mathbf{\Sigma}$ |
| **Max output dimensions** | $\min(d, C - 1)$ | $\min(d, n - 1)$ (up to $d$) |

### E. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** $O(nd^2 + d^3)$ to compute scatter matrices and invert $\mathbf{S}_W$ (or solve eigendecomposition).
- **Advantages:** Closed-form solution, works for both classification and dimensionality reduction, produces linear boundaries, performs well when Gaussian + equal-covariance assumptions hold.
- **Limitations:** Fails if class means are identical ($\boldsymbol{\mu}_1 = \boldsymbol{\mu}_2$, e.g., concentric circles); sensitive to outliers; $\mathbf{S}_W$ becomes singular when $d > n$.
- **Common Exam Traps:**
  1. Thinking LDA can reduce 10-class data to 10 dimensions (max is $C - 1 = 9$!).
  2. Confusing LDA (maximizes class separation) with PCA (maximizes total variance).

#### Worked Example 8.1: 2D Fisher's LDA Direction
Class $C_1$: $(1, 2), (2, 3) \implies \boldsymbol{\mu}_1 = \begin{bmatrix} 1.5 \\ 2.5 \end{bmatrix}$.
Class $C_2$: $(4, 1), (5, 2) \implies \boldsymbol{\mu}_2 = \begin{bmatrix} 4.5 \\ 1.5 \end{bmatrix}$.
- Mean difference: $\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2 = \begin{bmatrix} -3 \\ 1 \end{bmatrix}$.
- Centered points in $C_1$: $(-0.5, -0.5)$ and $(0.5, 0.5)$.
  $\mathbf{S}_{W,1} = \begin{bmatrix} 0.25 & 0.25 \\ 0.25 & 0.25 \end{bmatrix} + \begin{bmatrix} 0.25 & 0.25 \\ 0.25 & 0.25 \end{bmatrix} = \begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}$.
- Centered points in $C_2$: $(-0.5, -0.5)$ and $(0.5, 0.5) \implies \mathbf{S}_{W,2} = \begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}$.
- Total $\mathbf{S}_W = \mathbf{S}_{W,1} + \mathbf{S}_{W,2} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$. *(Note: Here $\mathbf{S}_W$ is singular because all points lie on 45-degree lines; in practice we add tiny regularization $\mathbf{S}_W + \epsilon \mathbf{I}$, e.g., $\epsilon = 1 \implies \mathbf{S}_W = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$, $\mathbf{S}_W^{-1} = \frac{1}{3}\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}$, giving $\mathbf{w}^* \propto \frac{1}{3}\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}\begin{bmatrix} -3 \\ 1 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} -7 \\ 5 \end{bmatrix}$.)*

---

## 9. Support Vector Machines (SVM)

### A. Geometric Intuition: Separating Hyperplanes and Margins

Suppose two classes ($y_i = +1$ and $y_i = -1$) are **linearly separable** (we can draw a straight line or hyperplane that separates them cleanly). There are *infinitely many* separating lines! Which one is best?

If a line passes very close to a training point, a tiny bit of noise in a test point could push it across the boundary and cause a misclassification. **SVM chooses the hyperplane that maximizes the "street width" (margin) between the two classes.**

```
        x2 ^        +  +
           |      +   +        /   <- Positive Margin: w^T x + b = +1
           |    [+]          /
           |        \      /   <- Decision Hyperplane: w^T x + b = 0
           |     Margin  /
           |        \  /   [-] <- Negative Margin: w^T x + b = -1
           |         /   -   -
           |       /   -  -
           +--------------------> x1
           
    [+] and [-] are SUPPORT VECTORS (the closest points to the hyperplane).
```

- **Decision Hyperplane:** $\mathbf{w}^T\mathbf{x} + b = 0$, where $\mathbf{w}$ is the normal vector perpendicular to the hyperplane.
- **Canonical Margin Hyperplanes:** We scale $\mathbf{w}$ and $b$ so that the closest points of class $+1$ lie on $\mathbf{w}^T\mathbf{x} + b = +1$ and the closest points of class $-1$ lie on $\mathbf{w}^T\mathbf{x} + b = -1$.
- **Support Vectors:** The training points that lie *directly on* the margin hyperplanes (or inside the margin / misclassified in soft-margin SVM). **If you delete all other non-support-vector points, the SVM boundary does NOT change at all!**

#### Deriving the Margin Width
Pick a point $\mathbf{x}_+$ on $\mathbf{w}^T\mathbf{x}_+ + b = +1$ and $\mathbf{x}_-$ on $\mathbf{w}^T\mathbf{x}_- + b = -1$.
Subtracting the two equations gives:
$$\mathbf{w}^T(\mathbf{x}_+ - \mathbf{x}_-) = 2$$
Projecting $(\mathbf{x}_+ - \mathbf{x}_-)$ onto the unit normal vector $\frac{\mathbf{w}}{\|\mathbf{w}\|_2}$ gives the perpendicular distance between the two margin hyperplanes (the **total margin width**):
$$\text{Margin} = \frac{\mathbf{w}^T(\mathbf{x}_+ - \mathbf{x}_-)}{\|\mathbf{w}\|_2} = \boxed{\frac{2}{\|\mathbf{w}\|_2}}$$
*(The distance from the center hyperplane to either margin is $\frac{1}{\|\mathbf{w}\|_2}$.)*

### B. Hard-Margin SVM (Linearly Separable Data)

To **maximize** the margin $\frac{2}{\|\mathbf{w}\|_2}$, we equivalently **minimize** $\frac{1}{2}\|\mathbf{w}\|_2^2$ (for mathematical convenience, as $\frac{1}{2}\|\mathbf{w}\|^2$ is smooth and convex) subject to every point being on the correct side of the margin:
$$\min_{\mathbf{w}, b} \frac{1}{2}\|\mathbf{w}\|_2^2 \quad \text{subject to} \quad y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1, \quad \forall i = 1, \dots, n$$

**Limitations of Hard-Margin SVM:**
1. If the data is **not** linearly separable (even by 1 noisy outlier), Hard-Margin SVM has **no solution**!
2. Even if separable, a single outlier forces a tiny margin (overfitting).

### C. Soft-Margin SVM, Slack Variables, and Hinge Loss

To allow some points to violate the margin (or even be misclassified), **Soft-Margin SVM** introduces non-negative **slack variables** $\xi_i \ge 0$ for each training point:
$$y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1 - \xi_i, \quad \xi_i \ge 0$$
- $\xi_i = 0$: Point is on or outside the correct margin.
- $0 < \xi_i < 1$: Point is inside the margin, but still on the **correct** side of the decision hyperplane.
- $\xi_i = 1$: Point lies right on the decision hyperplane.
- $\xi_i > 1$: Point is **misclassified** (on the wrong side).

The Soft-Margin SVM optimization problem is:
$$\min_{\mathbf{w}, b, \boldsymbol{\xi}} \frac{1}{2}\|\mathbf{w}\|_2^2 + C \sum_{i=1}^{n} \xi_i \quad \text{s.t.} \quad y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1 - \xi_i, \; \xi_i \ge 0$$

**Role of Regularization Parameter $C > 0$ (Hyperparameter):**
- **Large $C$:** Heavy penalty for margin violations $\implies$ **narrower margin**, fewer training errors $\implies$ **low bias, high variance (risk of overfitting)**. (As $C \to \infty$, approaches Hard-Margin SVM.)
- **Small $C$:** Tolerates more violations $\implies$ **wider margin**, simpler boundary $\implies$ **higher bias, lower variance (risk of underfitting)**.

#### Equivalence to Hinge Loss
Notice that the smallest $\xi_i \ge 0$ satisfying $\xi_i \ge 1 - y_i(\mathbf{w}^T\mathbf{x}_i + b)$ is $\xi_i = \max\big(0, 1 - y_i(\mathbf{w}^T\mathbf{x}_i + b)\big)$. This is the **Hinge Loss**:
$$L_{\text{hinge}}(y_i, z_i) = \max(0, 1 - y_i z_i), \quad \text{where } z_i = \mathbf{w}^T\mathbf{x}_i + b$$
So Soft-Margin SVM is equivalent to minimizing:
$$\min_{\mathbf{w}, b} \frac{1}{2}\|\mathbf{w}\|_2^2 + C \sum_{i=1}^{n} \max\big(0, 1 - y_i(\mathbf{w}^T\mathbf{x}_i + b)\big)$$

### D. Nonlinear Separation and the Kernel Trick

What if data is not linearly separable in the original space (e.g., class `+` inside a circle, class `-` outside)?
**Idea:** Map the data $\mathbf{x} \in \mathbb{R}^d$ into a higher-dimensional feature space $\phi(\mathbf{x}) \in \mathbb{R}^D$ ($D > d$) where it *becomes* linearly separable! (For example, mapping $(x_1, x_2) \to (x_1, x_2, x_1^2 + x_2^2)$ turns a circle into a flat plane.)

**The Kernel Trick:**
In the dual formulation of SVM, the data points $\mathbf{x}_i$ and $\mathbf{x}_j$ appear **only inside dot products** $\phi(\mathbf{x}_i)^T \phi(\mathbf{x}_j)$. Instead of explicitly computing the expensive high-dimensional vector $\phi(\mathbf{x})$, a **Kernel Function** $K(\mathbf{x}_i, \mathbf{x}_j) = \phi(\mathbf{x}_i)^T \phi(\mathbf{x}_j)$ computes that dot product directly in the original low-dimensional space!

**Common Kernels:**
1. **Linear Kernel:** $K(\mathbf{x}_i, \mathbf{x}_j) = \mathbf{x}_i^T \mathbf{x}_j$ (standard linear SVM).
2. **Polynomial Kernel:** $K(\mathbf{x}_i, \mathbf{x}_j) = (\gamma \mathbf{x}_i^T \mathbf{x}_j + r)^p$ (degree-$p$ curved boundaries).
3. **RBF (Gaussian) Kernel:** $K(\mathbf{x}_i, \mathbf{x}_j) = \exp\big(-\gamma \|\mathbf{x}_i - \mathbf{x}_j\|_2^2\big)$ (maps to infinite dimensions! $\gamma > 0$ controls influence radius: large $\gamma \implies$ tight, wiggly boundaries $\implies$ overfitting; small $\gamma \implies$ smooth boundaries).

### E. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** Training scales roughly between $O(n^2 d)$ and $O(n^3 d)$ for kernel SVMs (quadratic programming). Prediction: $O(n_{\text{SV}} \cdot d)$ where $n_{\text{SV}}$ is the number of support vectors.
- **Advantages:** Effective in high-dimensional spaces (even $d > n$), memory efficient (only stores support vectors), convex optimization (global optimum), versatile via kernels.
- **Limitations:** **Requires feature scaling**; slow on very large datasets ($n > 100{,}000$); does not directly output calibrated probabilities; sensitive to choice of $C$ and kernel hyperparameters ($\gamma$).
- **Common Exam Traps:**
  1. Confusing total margin width $\frac{2}{\|\mathbf{w}\|}$ with half-margin $\frac{1}{\|\mathbf{w}\|}$.
  2. Thinking $C$ in SVM behaves like $\lambda$ in Ridge — **opposite!** Large $C$ = *less* regularization (overfitting); large $\lambda$ = *more* regularization (underfitting). ($C \propto 1/\lambda$).
  3. Forgetting that SVM labels must be $y_i \in \{-1, +1\}$ (not $\{0, 1\}$) in the hinge loss formula $\max(0, 1 - y_i z_i)$.

#### Worked Example 9.1: Margin, Support Vectors, and Hinge Loss
Suppose a linear SVM has $\mathbf{w} = [3, 4]^T$ and $b = -5$.
1. **Margin width:**
   $$\|\mathbf{w}\|_2 = \sqrt{3^2 + 4^2} = \sqrt{25} = 5 \implies \text{Total Margin} = \frac{2}{\|\mathbf{w}\|_2} = \frac{2}{5} = 0.4$$
2. **Check a point $\mathbf{x}_1 = (2, 0)$ with $y_1 = +1$:**
   $$z_1 = 3(2) + 4(0) - 5 = 1 \implies y_1 z_1 = (+1)(1) = 1$$
   Since $y_1 z_1 = 1$, $\mathbf{x}_1$ lies **exactly on the positive margin** — it is a **support vector** with Hinge Loss $\max(0, 1 - 1) = 0$.
3. **Check a point $\mathbf{x}_2 = (1, 0)$ with $y_2 = +1$:**
   $$z_2 = 3(1) + 4(0) - 5 = -2 \implies y_2 z_2 = (+1)(-2) = -2$$
   Hinge loss $= \max(0, 1 - (-2)) = 3$ (and slack $\xi_2 = 3 > 1$, so $\mathbf{x}_2$ is **misclassified**).

---
## 10. Decision Trees

### A. Introduction and Structure

- **What problem does it solve?** Decision Trees perform both **classification** and **regression** by learning a flowchart-like hierarchy of `if-else` questions on the features.
- **Structure of a Tree:**
  - **Root Node:** The topmost node representing the entire dataset, where the first split occurs.
  - **Internal (Decision) Nodes:** Nodes that test a condition on a single feature (e.g., `Age <= 30?`) and branch to child nodes.
  - **Branches:** Outcomes of the test (`True` / `False`, or categorical values).
  - **Leaf (Terminal) Nodes:** Final nodes with no children; they output the predicted class (majority vote) or regression value (mean).
- **Geometric Intuition (Axis-Aligned Decision Boundaries):** Each split $x_j \le t$ cuts the feature space with a hyperplane **parallel to the coordinate axes** (horizontal or vertical lines in 2D), partitioning the space into rectangular boxes!

```
   Tree Structure:                     2D Feature Space (Axis-Aligned Boxes):
       [x1 <= 5]                       x2 ^
        /     \                           |       |
     Yes       No                         |  +    |   -
     /           \                     3 -+-------+---------
  [x2 <= 3]    Leaf: (-)                  |  -    |   -
   /     \                                +-------+---------> x1
 Yes      No                                      5
 /          \
Leaf: (-)  Leaf: (+)
```

### B. Impurity Measures: Entropy and Gini Impurity

How does a Decision Tree decide *which* feature and *which* threshold to split on? It wants each child node to be as **pure** as possible (ideally containing only one class).

Let a node $S$ contain samples from $C$ classes, and let $p_k$ be the proportion of samples in $S$ belonging to class $k$ ($\sum_{k=1}^C p_k = 1$).

1. **Entropy $H(S)$** (from Information Theory, measured in bits using $\log_2$; convention $0 \log_2 0 = 0$):
   $$H(S) = -\sum_{k=1}^{C} p_k \log_2(p_k)$$
   - **Pure node** (all samples in one class, e.g., $p_1 = 1, p_2 = 0$): $H(S) = 0$ (minimum impurity).
   - **Maximum impurity** (50-50 binary split, $p_1 = 0.5, p_2 = 0.5$): $H(S) = -0.5(-1) - 0.5(-1) = 1.0$.

2. **Information Gain $IG(S, A)$** (used in ID3 / C4.5):
   Measures the **reduction in entropy** after splitting node $S$ on attribute $A$ into subsets $S_1, S_2, \dots, S_m$:
   $$IG(S, A) = H(S) - \sum_{v=1}^{m} \frac{|S_v|}{|S|} H(S_v)$$
   The tree greedily picks the split with the **highest Information Gain**.

3. **Gini Impurity $G(S)$** (used in CART):
   Measures the probability of misclassifying a randomly chosen element if it were randomly labeled according to the node's class distribution:
   $$G(S) = 1 - \sum_{k=1}^{C} p_k^2$$
   - **Pure node** ($p_1 = 1, p_2 = 0$): $G(S) = 1 - 1^2 = 0$.
   - **Maximum impurity** (50-50 binary split): $G(S) = 1 - (0.5^2 + 0.5^2) = 0.5$.
   - Gini is faster to compute than Entropy (no logarithms) and usually yields very similar trees.

### C. Tree Construction, Overfitting, and Pruning

- **Greedy Top-Down Construction:** Start at the root with all data $\to$ evaluate every possible feature & split threshold $\to$ pick the split maximizing Information Gain (or Gini Gain) $\to$ recurse on child nodes until a stopping criterion is met (pure node, max depth, or minimum samples).
- **Overfitting in Decision Trees:** If grown without limits, a tree can keep splitting until every single leaf has 1 training point ($0\%$ training error!), memorizing noise and creating tiny, fragmented boxes.
- **Pruning (Controlling Overfitting):**
  - **Pre-pruning (Early Stopping):** Stop growing the tree early using hyperparameters like `max_depth`, `min_samples_split`, `min_samples_leaf`, or requiring a minimum impurity decrease.
  - **Post-pruning (Cost-Complexity Pruning):** Grow a full tree first, then collapse branches from the bottom up if removing them improves validation accuracy (or minimizes $\text{Error}(T) + \alpha |T|$, where $|T|$ is the number of leaves).

### D. Regression Trees

When the target $y$ is continuous:
- **Leaf Prediction:** The **mean** $\bar{y}_S$ of all training samples falling into that leaf.
- **Splitting Criterion:** Instead of Entropy or Gini, we minimize the **weighted Mean Squared Error (Variance)** of the child nodes:
  $$\text{MSE}(S) = \frac{1}{|S|} \sum_{i \in S} (y_i - \bar{y}_S)^2$$
  Pick the split $(j, t)$ that maximizes the **Variance Reduction**: $\text{MSE}(S) - \left(\frac{|S_L|}{|S|}\text{MSE}(S_L) + \frac{|S_R|}{|S|}\text{MSE}(S_R)\right)$.

### E. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** Training (CART): $O(n d \log n)$ on average (sorting continuous features at splits) up to $O(n^2 d)$ worst-case. Prediction: $O(\text{depth})$, typically $O(\log n)$ for balanced trees.
- **Advantages:** **No feature scaling required** (splits are invariant to monotonic transformations!); handles both numerical and categorical features; highly interpretable; captures non-linear interactions.
- **Limitations:** High variance (small changes in data can produce a completely different tree); axis-aligned boundaries struggle with diagonal linear boundaries (e.g., $x_1 + x_2 > 5$ requires a staircase approximation); greedy splitting does not guarantee the globally optimal tree.
- **Common Exam Traps:**
  1. Thinking Gini Impurity ranges from $0$ to $1$ for binary classification — its maximum for 2 classes is **$0.5$** (for $C$ classes, max is $1 - 1/C$).
  2. Thinking Decision Trees require standardization/normalization — they do **not**!
  3. Computing unweighted average of child entropies instead of **weighted** average $\sum \frac{|S_v|}{|S|} H(S_v)$.

#### Worked Example 10.1: Step-by-Step Tree Construction
Dataset of 6 students predicting `Pass` (`+` or `-`) from `Studied` (`Yes`/`No`) and `Attendance` (`High`/`Low`):
- S1: (Yes, High) $\to +$
- S2: (Yes, Low) $\to +$
- S3: (Yes, High) $\to +$
- S4: (No, High) $\to +$
- S5: (No, Low) $\to -$
- S6: (No, Low) $\to -$

Total: $4 (+)$ and $2 (-)$.
1. **Root Entropy $H(S)$:**
   $$H(S) = -\frac{4}{6}\log_2\left(\frac{4}{6}\right) - \frac{2}{6}\log_2\left(\frac{2}{6}\right) = -\frac{2}{3}(-0.585) - \frac{1}{3}(-1.585) \approx 0.390 + 0.528 = 0.918 \text{ bits}$$
2. **Test Split 1: `Studied`**
   - `Yes` (3 samples: $3+, 0-$): Pure! $H(S_{\text{Yes}}) = 0$.
   - `No` (3 samples: $1+, 2-$): $H(S_{\text{No}}) = -\frac{1}{3}\log_2\frac{1}{3} - \frac{2}{3}\log_2\frac{2}{3} = 0.918$.
   - Weighted Entropy $= \frac{3}{6}(0) + \frac{3}{6}(0.918) = 0.459$.
   - $IG(S, \text{Studied}) = 0.918 - 0.459 = \mathbf{0.459}$.
3. **Test Split 2: `Attendance`**
   - `High` (3 samples: $3+, 0-$): $H(S_{\text{High}}) = 0$.
   - `Low` (3 samples: $1+, 2-$): $H(S_{\text{Low}}) = 0.918$.
   - $IG(S, \text{Attendance}) = 0.918 - 0.459 = \mathbf{0.459}$ (tie; suppose we pick `Studied`).
4. **Recurse on `Studied = No` (S4, S5, S6):**
   Split on `Attendance`: `High` has S4 ($1+, 0-$ $\implies$ Leaf `+`); `Low` has S5, S6 ($0+, 2-$ $\implies$ Leaf `-`).
   Tree is now $100\%$ pure with 3 leaves!

---

## 11. Bias-Variance Trade-off

### A. Decomposition of Expected Prediction Error

Suppose the true relationship in nature is $y = f(\mathbf{x}) + \varepsilon$, where $\varepsilon$ is random noise with $\mathbb{E}[\varepsilon] = 0$ and $\text{Var}(\varepsilon) = \sigma^2$. We train a model $\hat{f}(\mathbf{x})$ on a random training set $\mathcal{D}$ and test it at a fixed point $\mathbf{x}_0$.

The expected squared prediction error at $\mathbf{x}_0$ (averaged over all possible training sets $\mathcal{D}$) decomposes cleanly into **three terms**:
$$\mathbb{E}\Big[\big(y - \hat{f}(\mathbf{x}_0)\big)^2\Big] = \underbrace{\Big(\mathbb{E}[\hat{f}(\mathbf{x}_0)] - f(\mathbf{x}_0)\Big)^2}_{\text{Bias}^2} + \underbrace{\mathbb{E}\Big[\big(\hat{f}(\mathbf{x}_0) - \mathbb{E}[\hat{f}(\mathbf{x}_0)]\big)^2\Big]}_{\text{Variance}} + \underbrace{\sigma^2}_{\text{Irreducible Error}}$$

1. **Bias ($\mathbb{E}[\hat{f}(\mathbf{x}_0)] - f(\mathbf{x}_0)$):** Error from **erroneous, overly simplistic assumptions** in the learning algorithm. High bias means the model consistently misses the true target even if averaged over infinitely many datasets (**Underfitting**).
2. **Variance ($\text{Var}(\hat{f}(\mathbf{x}_0))$):** Error from **sensitivity to small fluctuations** in the training set. High variance means training on a slightly different sample produces a wildly different model (**Overfitting**).
3. **Irreducible Error ($\sigma^2$):** Inherent noise in the data (e.g., measurement error, unmeasured variables). **No model can reduce error below $\sigma^2$!**

### B. Dartboard Analogy & Complexity Curve

```
   Low Bias, Low Variance     High Bias, Low Variance     Low Bias, High Variance
     (Ideal Model)               (Underfitting)              (Overfitting)
       .---.                       .---.                       .---.
      / .*. \                     /     \   *                 / *   \ *
     |  ***  |                   |   +   | **                |   + * |
      \  *  /                     \     /                     \  *  /
       '---'                       '---'                       '---'
    Hits bullseye              Tightly clustered,          Scattered widely
    consistently               but off-center              around bullseye
```

```
   Error ^
         |  \                                   /  Test Error (U-shaped!)
         |   \                                /
         |    \     Variance                /
         |     \    (rises)               /
         |      \                       /
         |       '---.._         _..---'
         |              '-------'  <-- Optimal Complexity (Sweet Spot)
         |   Bias^2  --.._
         |   (falls)      ''--.._   Training Error (keeps falling!)
         |                       ''--..___
         +-----------------------------------------> Model Complexity
          (Simple: High Bias)       (Complex: High Variance)
```

| Model Complexity | Bias | Variance | Training Error | Test Error | Diagnosis |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Too Low** (e.g., Linear fit to curve, large $K$ in KNN, shallow tree) | **High** | **Low** | High | High | **Underfitting** |
| **Optimal** | Low | Low | Low | Minimum | **Good Generalization** |
| **Too High** (e.g., Degree-15 polynomial, $K=1$ in KNN, unpruned tree) | **Low** | **High** | Very Low ($\approx 0$) | High | **Overfitting** |

---

## 12. Cross-Validation

### A. Why Validation is Needed

If we tune hyperparameters (like $K$ in KNN or $\lambda$ in Ridge) directly on the **test set**, we leak test information into model selection and obtain an overly optimistic estimate. If we use a single small validation split, our estimate might be noisy depending on which points happened to land in validation. **Cross-Validation (CV)** solves this by systematically rotating which subset of the training data acts as the validation set.

### B. Validation Strategies

1. **Holdout Validation:**
   Split data once into Train (e.g., $70\%$) and Validation ($30\%$).
   - *Pros:* Very fast (trains only once).
   - *Cons:* High variance in validation score; wastes $30\%$ of data from training.

2. **$K$-Fold Cross-Validation:**
   Shuffle and split the training data into $K$ equal-sized **folds** (commonly $K = 5$ or $K = 10$).
   - Repeat $K$ times: train on $K-1$ folds, evaluate on the remaining $1$ fold.
   - Average the $K$ validation scores: $\text{CV}_{(K)} = \frac{1}{K} \sum_{j=1}^K E_j$.
   - *Pros:* Every data point is used for both training ($K-1$ times) and validation ($1$ time); much lower variance estimate.
   - *Cons:* Takes $K\times$ longer to train.

3. **Leave-One-Out Cross-Validation (LOOCV):**
   Extreme case of $K$-fold CV where **$K = n$** (number of training samples). Each fold has size $1$: train on $n-1$ points, test on $1$ point, repeat $n$ times.
   - *Pros:* Nearly unbiased error estimate; deterministic (no random split).
   - *Cons:* Very expensive ($n$ model trainings); surprisingly **high variance** in the error estimate because the $n$ training sets overlap by $n-2$ points and are highly correlated.

4. **Stratified $K$-Fold Cross-Validation:**
   For **classification** (especially imbalanced classes, e.g., $90\%$ Negative, $10\%$ Positive), standard random splitting might produce a fold with $0$ positive samples! **Stratified $K$-fold** ensures every fold preserves the **exact same class proportions** as the full dataset ($90\%$ Negative, $10\%$ Positive in every fold).

### C. Strict Train-Validation-Test Separation (Preventing Leakage in CV)

> [!CAUTION]
> **Golden Rule of Cross-Validation:** Any data-dependent preprocessing (imputation, standardization, PCA, feature selection) **MUST be fitted inside each fold** using ONLY the $K-1$ training folds, and then applied to the $1$ held-out validation fold. Never standardize the entire dataset before running $K$-fold CV!

#### Worked Example 12.1: 5-Fold Cross-Validation Split & Error Calculation
Suppose we have $n = 100$ training samples ($80$ Class 0, $20$ Class 1) and run **Stratified 5-Fold CV**:
- Each fold has $\frac{100}{5} = 20$ samples: specifically $\frac{80}{5} = 16$ Class 0 and $\frac{20}{5} = 4$ Class 1.
- In each of the 5 iterations, we train on **80 samples** and validate on **20 samples**.
- Suppose the 5 fold accuracies are: $85\%, 90\%, 80\%, 85\%, 90\%$.
- **CV Accuracy** $= \frac{85 + 90 + 80 + 85 + 90}{5} = \frac{430}{5} = 86\%$.
Once we select the best hyperparameters using this $86\%$ CV score, we retrain the final model on all $100$ training samples and evaluate it **once** on the untouched Test Set.

---
## 13. Multi-Layer Perceptron and Feed-Forward Neural Networks

### A. Biological Neuron Analogy (and Its Limitations)

An artificial neural network is loosely inspired by the human brain:
- **Dendrites** $\leftrightarrow$ **Inputs ($x_1, \dots, x_d$)** with **synaptic strengths** $\leftrightarrow$ **Weights ($w_1, \dots, w_d$)**.
- **Cell Body (Soma)** $\leftrightarrow$ **Weighted sum + Bias ($z = \sum w_j x_j + b$)**.
- **Axon Firing** $\leftrightarrow$ **Activation Function ($a = g(z)$)** deciding whether and how strongly to fire.

**Important Limitations of the Analogy:** Real biological neurons communicate via discrete timed electrical spikes (spiking dynamics), complex chemical neurotransmitters, and asynchronous feedback loops — far richer than simple floating-point matrix multiplications and backpropagation. Treat the biological analogy only as intuition, not literal neuroscience.

### B. The Artificial Neuron and Activation Functions

A single artificial neuron computes a linear combination of its inputs plus a bias $b$, and then passes the result through a **non-linear activation function** $g(\cdot)$:
$$z = \sum_{j=1}^{d} w_j x_j + b = \mathbf{w}^T\mathbf{x} + b, \qquad a = g(z)$$

**Why do we NEED non-linear activation functions?**
If every neuron used a linear activation $g(z) = z$, then stacking 100 layers would collapse mathematically into a single linear transformation ($\mathbf{W}_2(\mathbf{W}_1 \mathbf{x}) = (\mathbf{W}_2\mathbf{W}_1)\mathbf{x}$). **Without non-linearity, a deep neural network is no more powerful than simple Linear/Logistic Regression!** Non-linear activations allow MLPs to approximate any continuous function (Universal Approximation Theorem) and learn curved, complex boundaries (like XOR).

#### Common Activation Functions

| Activation | Formula $g(z)$ | Output Range | Derivative $g'(z)$ | Key Properties & Issues |
| :--- | :--- | :--- | :--- | :--- |
| **Sigmoid** | $\frac{1}{1 + e^{-z}}$ | $(0, 1)$ | $g(z)(1 - g(z))$ | Smooth probability output; suffers from **vanishing gradients** for large $|z|$ (max derivative is $0.25$); not zero-centered. |
| **Tanh** | $\frac{e^z - e^{-z}}{e^z + e^{-z}}$ | $(-1, 1)$ | $1 - g(z)^2$ | **Zero-centered** (often trains faster than Sigmoid in hidden layers); still suffers from vanishing gradients for large $|z|$. |
| **ReLU** | $\max(0, z)$ | $[0, \infty)$ | $\begin{cases} 1 & z > 0 \\ 0 & z < 0 \end{cases}$ | **Default for hidden layers!** No vanishing gradient for $z > 0$; very fast to compute; can suffer from **"Dying ReLU"** (if $z < 0$ always, gradient is $0$ forever). |

### C. Feed-Forward Networks and Multi-Layer Perceptron (MLP)

A **Feed-Forward Neural Network** (specifically a **Multi-Layer Perceptron, MLP**) organizes neurons into layers where information flows strictly forward (no cycles):

```
  Input Layer (d=2)        Hidden Layer (3 neurons)      Output Layer (1 neuron)
     (x1)  ----------------->  [h1] \
             \   weights  /          \
              \    W^(1) /            ---> [ y_hat ]
               \        /            /     weights W^(2)
     (x2)  ----------------->  [h2] /
                        \
                         --->  [h3] /
```

1. **Input Layer:** Receives raw features $\mathbf{x} \in \mathbb{R}^d$ (no computation or activation here).
2. **Hidden Layer(s):** One or more intermediate layers of neurons that extract progressively higher-level features. An MLP has **at least one hidden layer** and is typically **fully connected** (every neuron in layer $l-1$ connects to every neuron in layer $l$).
3. **Output Layer:** Produces the final prediction:
   - Regression: 1 linear neuron ($\hat{y} = z$).
   - Binary Classification: 1 Sigmoid neuron ($\hat{p} = \sigma(z)$).
   - Multi-class ($C$ classes): $C$ neurons with **Softmax** activation: $\text{Softmax}(z_k) = \frac{e^{z_k}}{\sum_{j=1}^C e^{z_j}}$.

**Parameter Count Formula:** Between a layer of size $n_{\text{in}}$ and a layer of size $n_{\text{out}}$, there are $n_{\text{in}} \times n_{\text{out}}$ weights plus $n_{\text{out}}$ biases $= (n_{\text{in}} + 1) \times n_{\text{out}}$ parameters.

### D. Forward Propagation, Loss, Gradient Descent, and Backpropagation

1. **Forward Propagation:**
   For each layer $l = 1, \dots, L$ (starting with $\mathbf{a}^{(0)} = \mathbf{x}$):
   $$\mathbf{z}^{(l)} = \mathbf{W}^{(l)} \mathbf{a}^{(l-1)} + \mathbf{b}^{(l)}, \qquad \mathbf{a}^{(l)} = g^{(l)}\big(\mathbf{z}^{(l)}\big)$$
   At the final layer $L$, $\hat{y} = \mathbf{a}^{(L)}$.

2. **Loss Function:**
   Compare $\hat{y}$ with true $y$ using MSE (regression) or Cross-Entropy (classification).

3. **Backpropagation (Backward Pass) and Gradient Descent:**
   To update every weight $w_{ij}^{(l)}$ using Gradient Descent:
   $$w_{ij}^{(l)} \leftarrow w_{ij}^{(l)} - \eta \frac{\partial L}{\partial w_{ij}^{(l)}}$$
   How do we compute $\frac{\partial L}{\partial w_{ij}^{(l)}}$ for deep hidden layers? **Backpropagation** applies the **Chain Rule of Calculus** backward from the output layer to the input layer!
   - Define the **error signal** at neuron $j$ in layer $l$ as $\delta_j^{(l)} = \frac{\partial L}{\partial z_j^{(l)}}$.
   - **Output layer:** $\delta_j^{(L)} = \frac{\partial L}{\partial a_j^{(L)}} \cdot g'^{(L)}(z_j^{(L)})$.
   - **Hidden layer $l$** (propagating error backward from layer $l+1$):
     $$\delta_j^{(l)} = \left(\sum_k w_{kj}^{(l+1)} \delta_k^{(l+1)}\right) \cdot g'^{(l)}(z_j^{(l)})$$
   - **Weight & bias gradients:**
     $$\frac{\partial L}{\partial w_{ji}^{(l)}} = \delta_j^{(l)} a_i^{(l-1)}, \qquad \frac{\partial L}{\partial b_j^{(l)}} = \delta_j^{(l)}$$

### E. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** Forward/backward pass for 1 sample is $O(P)$ where $P$ is the total number of weights in the network.
- **Advantages:** Universal function approximator; learns hierarchical features automatically; handles regression, binary, and multi-class tasks.
- **Limitations:** **Non-convex loss surface** (many local minima/saddle points, sensitive to weight initialization); requires **feature scaling**; needs large datasets; prone to overfitting; "black-box" interpretability.
- **Common Exam Traps:**
  1. Forgetting to include **biases** when counting total trainable parameters in an MLP!
  2. Thinking all weights in an MLP can be initialized to $0$ — **symmetry breaking problem!** If all weights are $0$, every hidden neuron computes the exact same value and receives the exact same gradient forever. Weights must be initialized randomly (small values), while biases can be $0$.

#### Worked Example 13.1: Complete Forward Pass & Parameter Update
Consider an MLP with **2 inputs** $(x_1 = 1, x_2 = 2)$, **1 hidden layer with 2 ReLU neurons** ($h_1, h_2$), and **1 linear output neuron** ($\hat{y}$), with true target $y = 5$.
- Hidden weights & biases:
  - $h_1$: $w_{11}^{(1)} = 1, w_{12}^{(1)} = -1, b_1^{(1)} = 2$
  - $h_2$: $w_{21}^{(1)} = 0.5, w_{22}^{(1)} = 1, b_2^{(1)} = 0$
- Output weights & bias: $w_1^{(2)} = 2, w_2^{(2)} = 1, b^{(2)} = -1$.

**Step 1: Forward Propagation**
- Hidden neuron 1: $z_1^{(1)} = 1(1) + (-1)(2) + 2 = 1 \implies a_1^{(1)} = \text{ReLU}(1) = \max(0, 1) = 1$.
- Hidden neuron 2: $z_2^{(1)} = 0.5(1) + 1(2) + 0 = 2.5 \implies a_2^{(1)} = \text{ReLU}(2.5) = \max(0, 2.5) = 2.5$.
- Output neuron (linear): $\hat{y} = z^{(2)} = 2(1) + 1(2.5) - 1 = 3.5$.

**Step 2: Loss (Squared Error $L = \frac{1}{2}(\hat{y} - y)^2$)**
$$L = \frac{1}{2}(3.5 - 5)^2 = \frac{1}{2}(-1.5)^2 = 1.125$$

**Step 3: Backpropagation & 1-Step Update ($\eta = 0.1$)**
- Output error signal: $\delta^{(2)} = \frac{\partial L}{\partial z^{(2)}} = (\hat{y} - y) \cdot 1 = 3.5 - 5 = -1.5$.
- Gradient for $w_1^{(2)}$: $\frac{\partial L}{\partial w_1^{(2)}} = \delta^{(2)} \cdot a_1^{(1)} = (-1.5)(1) = -1.5$.
- Updated $w_1^{(2)}$: $w_{1,\text{new}}^{(2)} = 2 - 0.1(-1.5) = \mathbf{2.15}$.
- Hidden error signal $\delta_1^{(1)} = (w_1^{(2)} \delta^{(2)}) \cdot \text{ReLU}'(z_1^{(1)}) = (2 \times -1.5) \cdot 1 = -3.0$.
- Gradient for $w_{11}^{(1)}$: $\frac{\partial L}{\partial w_{11}^{(1)}} = \delta_1^{(1)} x_1 = (-3.0)(1) = -3.0$.
- Updated $w_{11}^{(1)}$: $w_{11,\text{new}}^{(1)} = 1 - 0.1(-3.0) = \mathbf{1.3}$.

*(Also notice total parameter count: $(2+1)\times 2 + (2+1)\times 1 = 6 + 3 = 9$ parameters.)*

---
## 14. Unsupervised Learning

### A. What is Unsupervised Learning?

In **Unsupervised Learning**, the dataset consists **only of input features** $\{\mathbf{x}^{(1)}, \mathbf{x}^{(2)}, \dots, \mathbf{x}^{(n)}\}$ — there are **no target labels $y^{(i)}$**!
Without a "teacher" telling the algorithm the right answers, the goal is to discover **hidden structure, groupings, or compact representations** directly from the data distribution.

### B. Supervised vs. Unsupervised Learning (Overview)

| Aspect | Supervised Learning | Unsupervised Learning |
| :--- | :--- | :--- |
| **Data** | Labeled: $\{(\mathbf{x}^{(i)}, y^{(i)})\}$ | Unlabeled: $\{\mathbf{x}^{(i)}\}$ |
| **Goal** | Predict $y$ from $\mathbf{x}$ | Discover hidden structure or patterns in $\mathbf{x}$ |
| **Feedback** | Direct error signal ($y - \hat{y}$) | No ground-truth labels; uses internal criteria (inertia, variance) |
| **Main Tasks** | Regression, Classification | **Clustering**, **Dimensionality Reduction** |

### C. Core Unsupervised Tasks

1. **Clustering:** Partitioning data points into groups (**clusters**) such that points within the same cluster are very similar to each other, and points in different clusters are dissimilar (e.g., customer segmentation, image compression, document grouping).
2. **Dimensionality Reduction:** Compressing high-dimensional data ($d$ features) into a much smaller number of dimensions ($k \ll d$) while preserving as much meaningful information (variance/structure) as possible (e.g., visualization in 2D, noise removal, speeding up downstream ML).

---

## 15. K-Means and K-Medoids Clustering

### A. Clustering Intuition: Centroids vs. Medoids

Given unlabeled data and a desired number of clusters $K$, we want to group the points into $K$ clusters $S_1, S_2, \dots, S_K$. Each cluster has a representative "center":
- **Centroid (used in K-Means):** The **arithmetic mean** of all points in the cluster: $\boldsymbol{\mu}_k = \frac{1}{|S_k|}\sum_{\mathbf{x}_i \in S_k} \mathbf{x}_i$. A centroid is a *virtual point* — it usually does **not** coincide with any actual data point in the dataset!
- **Medoid (used in K-Medoids):** An **actual data point** inside the cluster that minimizes the sum of distances to all other points in that cluster. Because it uses medians/actual points rather than means, **K-Medoids is much more robust to outliers** than K-Means!

### B. K-Means Algorithm (Lloyd's Algorithm)

**Objective Function (Within-Cluster Sum of Squares / Inertia):**
K-Means minimizes the sum of squared Euclidean distances from each point to its assigned cluster centroid:
$$J = \sum_{k=1}^{K} \sum_{\mathbf{x}_i \in S_k} \|\mathbf{x}_i - \boldsymbol{\mu}_k\|_2^2$$

**Algorithm Steps:**
1. **Initialization:** Choose $K$ initial centroids $\boldsymbol{\mu}_1, \dots, \boldsymbol{\mu}_K$ (randomly, or smarter via **K-Means++**, which spreads initial centroids far apart).
2. **Assignment Step:** Assign each data point $\mathbf{x}_i$ to the nearest centroid (using Euclidean distance):
   $$c_i = \arg\min_{k \in \{1, \dots, K\}} \|\mathbf{x}_i - \boldsymbol{\mu}_k\|_2^2$$
3. **Update Step:** Recompute each centroid as the mean of all points assigned to it:
   $$\boldsymbol{\mu}_k = \frac{1}{|S_k|} \sum_{\mathbf{x}_i \in S_k} \mathbf{x}_i$$
4. **Convergence:** Repeat Steps 2 and 3 until cluster assignments no longer change (or centroids stop moving).

**Why does K-Means always converge?**
Both the Assignment step and the Update step (the mean minimizes sum of squared deviations) **monotonically decrease (or keep equal)** the objective $J \ge 0$. Since there are only finitely many partitions of $n$ points into $K$ clusters, it must converge in finite steps. However, because $J$ is **non-convex**, it only guarantees a **local minimum**, not the global minimum!

### C. K-Medoids Algorithm (PAM — Partitioning Around Medoids)

**Objective Function (Total Dissimilarity / Cost):**
$$J_{\text{medoid}} = \sum_{k=1}^{K} \sum_{\mathbf{x}_i \in S_k} d(\mathbf{x}_i, \mathbf{m}_k)$$
where $\mathbf{m}_k \in S_k$ is the medoid of cluster $k$, and $d(\cdot, \cdot)$ can be **any** distance metric (Manhattan, Euclidean, Cosine, etc.).

**Algorithm Steps:**
1. **Initialization:** Randomly select $K$ actual data points as initial medoids $\mathbf{m}_1, \dots, \mathbf{m}_K$.
2. **Assignment Step:** Assign each point to its closest medoid; compute total cost $J_{\text{medoid}}$.
3. **Update (Swap) Step:** For each cluster $k$, test swapping $\mathbf{m}_k$ with a non-medoid point $\mathbf{o} \in S_k$ (or any non-medoid), recompute the total cost, and keep the swap if it strictly reduces $J_{\text{medoid}}$.
4. **Convergence:** Repeat until no swap decreases the total cost.

### D. Limitations, Sensitivities, and Exam Traps

- **Sensitivity to Initialization:** Bad random initial centroids can trap K-Means in a poor local minimum (fix: run multiple random restarts or use **K-Means++**).
- **Sensitivity to Outliers:** A single extreme outlier pulls the K-Means centroid far away, distorting the cluster. K-Medoids resists this.
- **Geometric Assumptions:** K-Means assumes clusters are **spherical (isotropic), roughly equal-sized, and convex**; it fails on crescent/moon shapes or elongated clusters.
- **Choosing $K$:** Use the **Elbow Method** (plot Inertia $J$ vs. $K$ and look for the "bend") or **Silhouette Score**.
- **Complexity:** K-Means is fast: $O(t \cdot K \cdot n \cdot d)$ for $t$ iterations. K-Medoids (PAM) is much slower: $O(t \cdot K(n-K)^2 d)$ per iteration.
- **Exam Traps:**
  1. Thinking K-Means guarantees the *global* minimum (it only guarantees a *local* minimum).
  2. Forgetting that K-Means requires **feature scaling** (distance-based) and **cannot** easily use arbitrary non-Euclidean distances in its mean update step.

#### Worked Example 15.1: Complete K-Means Iterations (1D & 2D)
Cluster the 4 points $A=(1, 1), B=(2, 1), C=(4, 3), D=(5, 4)$ into **$K = 2$** clusters.
Initialize centroids at $\boldsymbol{\mu}_1 = A = (1, 1)$ and $\boldsymbol{\mu}_2 = C = (4, 3)$.

**Iteration 1:**
- **Assignment Step** (using squared Euclidean distance $d^2$):
  - $A(1,1)$: $d^2(\boldsymbol{\mu}_1) = 0$, $d^2(\boldsymbol{\mu}_2) = (1-4)^2+(1-3)^2 = 13 \implies$ Cluster **1**.
  - $B(2,1)$: $d^2(\boldsymbol{\mu}_1) = 1^2+0^2 = 1$, $d^2(\boldsymbol{\mu}_2) = 2^2+2^2 = 8 \implies$ Cluster **1**.
  - $C(4,3)$: $d^2(\boldsymbol{\mu}_1) = 13$, $d^2(\boldsymbol{\mu}_2) = 0 \implies$ Cluster **2**.
  - $D(5,4)$: $d^2(\boldsymbol{\mu}_1) = 4^2+3^2 = 25$, $d^2(\boldsymbol{\mu}_2) = 1^2+1^2 = 2 \implies$ Cluster **2**.
  Clusters: $S_1 = \{A, B\}$, $S_2 = \{C, D\}$.
- **Update Step:**
  - $\boldsymbol{\mu}_1 = \left(\frac{1+2}{2}, \frac{1+1}{2}\right) = (1.5, 1.0)$
  - $\boldsymbol{\mu}_2 = \left(\frac{4+5}{2}, \frac{3+4}{2}\right) = (4.5, 3.5)$

**Iteration 2:**
- **Assignment Step:**
  - $A(1,1)$: $d^2(\boldsymbol{\mu}_1) = 0.25$, $d^2(\boldsymbol{\mu}_2) = 3.5^2+2.5^2 = 18.5 \implies$ Cluster **1**.
  - $B(2,1)$: $d^2(\boldsymbol{\mu}_1) = 0.25$, $d^2(\boldsymbol{\mu}_2) = 2.5^2+2.5^2 = 12.5 \implies$ Cluster **1**.
  - $C(4,3)$: $d^2(\boldsymbol{\mu}_1) = 2.5^2+2^2 = 10.25$, $d^2(\boldsymbol{\mu}_2) = 0.25+0.25 = 0.5 \implies$ Cluster **2**.
  - $D(5,4)$: $d^2(\boldsymbol{\mu}_1) = 3.5^2+3^2 = 21.25$, $d^2(\boldsymbol{\mu}_2) = 0.25+0.25 = 0.5 \implies$ Cluster **2**.
  Assignments did not change! **Converged.** Final Inertia $J = 0.25 + 0.25 + 0.5 + 0.5 = \mathbf{1.5}$.

#### Worked Example 15.2: K-Medoids (1D with Manhattan Distance)
Data: $\{2, 3, 4, 10, 12\}$ with $K = 2$. Suppose initial medoids are $m_1 = 2$ and $m_2 = 10$.
- **Assign:** $\{2, 3, 4\}$ go to $m_1=2$ (distances $0, 1, 2$; sum $= 3$); $\{10, 12\}$ go to $m_2=10$ (distances $0, 2$; sum $= 2$). Total cost $= 3 + 2 = 5$.
- **Swap Check:** What if we swap $m_1 = 2$ with $m_1' = 3$?
  Distances in $\{2, 3, 4\}$ to $3$: $|2-3| + |3-3| + |4-3| = 1 + 0 + 1 = 2 < 3$!
  New total cost $= 2 + 2 = 4$ (improved!). So $m_1 = 3$ becomes the new medoid.

---

## 16. Hierarchical Clustering

### A. Agglomerative vs. Divisive Clustering

Unlike K-Means, **Hierarchical Clustering** does **not** require you to specify $K$ in advance! Instead, it builds a nested tree of clusters called a **Dendrogram**.

1. **Agglomerative Clustering (Bottom-Up):**
   - Start with $n$ clusters (every data point is its own singleton cluster).
   - At each step, **merge the two closest clusters** until only $1$ giant cluster remains.
   - *(Most common in practice; $O(n^3)$ naive or $O(n^2 \log n)$ with priority queues.)*
2. **Divisive Clustering (Top-Down):**
   - Start with all $n$ points in $1$ cluster.
   - Recursively split clusters until every point is its own cluster.

### B. Linkage Criteria (Distance Between Two Clusters)

When merging two clusters $A$ and $B$, how do we measure the distance $D(A, B)$ between sets of points?
1. **Single Linkage (Minimum Distance):**
   $$D_{\text{single}}(A, B) = \min_{\mathbf{a} \in A, \, \mathbf{b} \in B} d(\mathbf{a}, \mathbf{b})$$
   - *Pros:* Can find non-spherical, elongated shapes.
   - *Cons:* Suffers from the **"chaining effect"** (a single bridge of noisy points merges two separate clusters).
2. **Complete Linkage (Maximum Distance):**
   $$D_{\text{complete}}(A, B) = \max_{\mathbf{a} \in A, \, \mathbf{b} \in B} d(\mathbf{a}, \mathbf{b})$$
   - *Pros:* Produces compact, tight, roughly equal-diameter clusters; avoids chaining.
   - *Cons:* Sensitive to outliers.
3. **Average Linkage:**
   $$D_{\text{average}}(A, B) = \frac{1}{|A|\cdot|B|} \sum_{\mathbf{a} \in A} \sum_{\mathbf{b} \in B} d(\mathbf{a}, \mathbf{b})$$
   - Compromises between Single and Complete linkage.

### C. Interpreting Dendrograms

A **Dendrogram** is a tree diagram where the horizontal axis lists the data points and the vertical axis shows the **merge distance (height)** at which clusters combine.
- **How to get $K$ clusters:** Draw a horizontal cut line across the dendrogram. The number of vertical lines intersected by your cut equals the number of clusters!
- **Best place to cut:** Across the longest vertical gap (largest jump in merge height), indicating well-separated clusters.

```
   Height
     6 |         +-----------+
     5 |         |           |
     4 |    +----+----+      |        <-- Cut at height 3.5 gives 3 clusters:
     3 |....|.........|......|.......     {P1, P2}, {P3}, {P4, P5}
     2 |  +-+-+       |    +-+-+
     1 |  |   |       |    |   |
       +--+---+-------+----+---+----> Points
         P1  P2      P3   P4  P5
```

#### Worked Example 16.1: Step-by-Step Agglomerative Clustering (Single vs. Complete Linkage)
Given 4 points $A, B, C, D$ with distance matrix:

| | $A$ | $B$ | $C$ | $D$ |
| :--- | :--- | :--- | :--- | :--- |
| **$A$** | 0 | 2 | 6 | 10 |
| **$B$** | 2 | 0 | 5 | 9 |
| **$C$** | 6 | 5 | 0 | 3 |
| **$D$** | 10 | 9 | 3 | 0 |

1. **Step 1:** Smallest distance is $d(A, B) = 2$. Merge $\{A, B\}$ at height **2**.
   Remaining clusters: $\{A, B\}, \{C\}, \{D\}$.
   - **Under Single Linkage:**
     $D(\{A,B\}, C) = \min(d(A,C), d(B,C)) = \min(6, 5) = \mathbf{5}$.
     $D(\{A,B\}, D) = \min(10, 9) = \mathbf{9}$.
   - **Under Complete Linkage:**
     $D(\{A,B\}, C) = \max(6, 5) = \mathbf{6}$.
     $D(\{A,B\}, D) = \max(10, 9) = \mathbf{10}$.
2. **Step 2:** Next smallest distance in both cases is $d(C, D) = 3$. Merge $\{C, D\}$ at height **3**.
   Remaining clusters: $\{A, B\}, \{C, D\}$.
3. **Step 3 (Final Merge):**
   - **Single Linkage:** $D(\{A,B\}, \{C,D\}) = \min(6, 10, 5, 9) = \mathbf{5}$ (merge at height 5).
   - **Complete Linkage:** $D(\{A,B\}, \{C,D\}) = \max(6, 10, 5, 9) = \mathbf{10}$ (merge at height 10).

---

## 17. Dimensionality Reduction and Principal Component Analysis (PCA)

### A. Dimensionality and the Curse of Dimensionality

- **Dimensionality ($d$):** The number of features (columns) in a dataset.
- **The Curse of Dimensionality:** As $d$ grows very large (e.g., $d = 10{,}000$ pixels or words):
  1. **Volume explodes exponentially:** To cover a hypercube with the same density of points, the required sample size $n$ grows exponentially with $d$. Data becomes extremely **sparse**.
  2. **Distance concentration:** In very high dimensions, the distance to the nearest neighbour and the farthest neighbour become almost identical, breaking distance-based algorithms like KNN and K-Means!
  3. **Overfitting & Computation:** More parameters to learn, slower training, and redundant correlated features.

**Why Dimensionality Reduction?** To project data from $\mathbb{R}^d$ onto a lower-dimensional subspace $\mathbb{R}^k$ ($k \ll d$) while retaining maximum information, removing noise/redundancy, and enabling 2D/3D visualization.

### B. Principal Component Analysis (PCA): Intuition and Mathematics

**Intuition:** Imagine taking a photograph of a 3D teapot. From directly above, it looks like a flat circle (bad angle — loses the handle and spout). From the side, you see the widest, most informative view! **PCA finds the orthogonal "camera angles" (directions) along which the data has the MAXIMUM VARIANCE.**

#### Mathematical Formulation
Let $\mathbf{X} \in \mathbb{R}^{n \times d}$ be the data matrix.
1. **Standardize / Center the Data:**
   Subtract the mean of each feature (and divide by its standard deviation if features have different units/scales, e.g., meters vs. kilograms!).
   **Why standardize before PCA?** Because PCA maximizes *variance*. If Feature 1 is measured in millimeters (variance $= 10^6$) and Feature 2 in meters (variance $= 1$), PCA will blindly align PC1 with Feature 1 just because of its units!
2. **Compute the Covariance Matrix ($\mathbf{\Sigma} \in \mathbb{R}^{d \times d}$):**
   $$\mathbf{\Sigma} = \frac{1}{n-1}\mathbf{X}_{\text{std}}^T \mathbf{X}_{\text{std}} \quad \left(\text{or } \frac{1}{n}\mathbf{X}_{\text{std}}^T \mathbf{X}_{\text{std}}\right)$$
   $\mathbf{\Sigma}$ is symmetric and positive semi-definite. Its diagonal entries $\Sigma_{jj}$ are feature variances, and off-diagonal entries $\Sigma_{ij}$ are covariances.
3. **Eigendecomposition of $\mathbf{\Sigma}$ (Relationship between PCA and Eigenvectors):**
   If we project centered data onto a unit vector $\mathbf{u}$ ($\|\mathbf{u}\|_2 = 1$), the variance of the projected data is $\mathbf{u}^T \mathbf{\Sigma} \mathbf{u}$. Maximizing $\mathbf{u}^T \mathbf{\Sigma} \mathbf{u}$ subject to $\mathbf{u}^T\mathbf{u} = 1$ using Lagrange multipliers yields:
   $$\boxed{\mathbf{\Sigma} \mathbf{u} = \lambda \mathbf{u}}$$
   - **Eigenvectors ($\mathbf{u}_1, \mathbf{u}_2, \dots, \mathbf{u}_d$)** of $\mathbf{\Sigma}$ are the **Principal Components (PCs)** — mutually **orthogonal** directions of maximum variance!
   - **Eigenvalues ($\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_d \ge 0$)** equal the **exact variance** of the data along each corresponding Principal Component!
4. **Explained Variance Ratio:**
   The fraction of total variance captured by the $j$-th principal component is:
   $$\text{Explained Variance Ratio}_j = \frac{\lambda_j}{\sum_{i=1}^{d} \lambda_i}$$
   We pick the top $k$ eigenvectors (e.g., enough to capture $\ge 95\%$ of total variance) to form the projection matrix $\mathbf{W}_k = [\mathbf{u}_1, \dots, \mathbf{u}_k] \in \mathbb{R}^{d \times k}$.
5. **Projection (Dimensionality Reduction):**
   $$\mathbf{Z} = \mathbf{X}_{\text{std}} \mathbf{W}_k \in \mathbb{R}^{n \times k}$$

### C. Complexity, Advantages, Limitations, and Exam Traps

- **Complexity:** $O(nd^2 + d^3)$ via covariance matrix eigendecomposition (or $O(\min(n^2 d, n d^2))$ via SVD).
- **Advantages:** Removes multicollinearity (PCs are uncorrelated/orthogonal), reduces noise and storage, speeds up downstream ML.
- **Limitations:** **Unsupervised** (ignores class labels — high-variance direction is not always the best class-separating direction!); only captures **linear** correlations; transformed PCs are linear combinations of all features, losing interpretability; **sensitive to feature scaling**.
- **Common Exam Traps:**
  1. Forgetting to **mean-center** (and standardize) before computing PCA.
  2. Thinking PCA always improves classification accuracy — if the class-separating signal has small variance, PCA might discard it!
  3. Confusing the number of principal components ($d$) with the sum of eigenvalues ($\sum \lambda_j = \text{Trace}(\mathbf{\Sigma}) = \text{Total Variance}$).

#### Worked Example 17.1: Step-by-Step Numerical PCA
Given 4 data points in 2D: $(2, 2), (4, 4), (0, 2), (2, 0)$. Reduce to **1D** using PCA (using the $\frac{1}{n}$ covariance convention).

1. **Mean-Center the Data:**
   $$\bar{x}_1 = \frac{2+4+0+2}{4} = 2, \qquad \bar{x}_2 = \frac{2+4+2+0}{4} = 2$$
   Centered matrix $\mathbf{X}_c$:
   $$\mathbf{X}_c = \begin{bmatrix} 0 & 0 \\ 2 & 2 \\ -2 & 0 \\ 0 & -2 \end{bmatrix}$$

2. **Compute Covariance Matrix $\mathbf{\Sigma} = \frac{1}{4}\mathbf{X}_c^T \mathbf{X}_c$:**
   $$\mathbf{\Sigma} = \frac{1}{4} \begin{bmatrix} 0^2+2^2+(-2)^2+0^2 & 0+4+0+0 \\ 0+4+0+0 & 0^2+2^2+0^2+(-2)^2 \end{bmatrix} = \frac{1}{4}\begin{bmatrix} 8 & 4 \\ 4 & 8 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$$

3. **Find Eigenvalues ($\det(\mathbf{\Sigma} - \lambda\mathbf{I}) = 0$):**
   $$(2 - \lambda)^2 - 1 = 0 \implies \lambda^2 - 4\lambda + 3 = 0 \implies (\lambda - 3)(\lambda - 1) = 0$$
   So $\lambda_1 = \mathbf{3}$ and $\lambda_2 = \mathbf{1}$.

4. **Explained Variance Ratio of PC1:**
   $$\frac{\lambda_1}{\lambda_1 + \lambda_2} = \frac{3}{3 + 1} = \frac{3}{4} = \mathbf{75\%}$$

5. **Find Unit Eigenvector $\mathbf{u}_1$ for $\lambda_1 = 3$:**
   $$(\mathbf{\Sigma} - 3\mathbf{I})\mathbf{u}_1 = \begin{bmatrix} -1 & 1 \\ 1 & -1 \end{bmatrix}\begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \mathbf{0} \implies v_1 = v_2$$
   Normalizing to unit length:
   $$\mathbf{u}_1 = \begin{bmatrix} \frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} \end{bmatrix} \approx \begin{bmatrix} 0.7071 \\ 0.7071 \end{bmatrix}$$

6. **Project Centered Data onto PC1 ($\mathbf{z} = \mathbf{X}_c \mathbf{u}_1$):**
   - Point 1 $(0, 0)$: $z_1 = 0$
   - Point 2 $(2, 2)$: $z_2 = \frac{2+2}{\sqrt{2}} = 2\sqrt{2} \approx 2.828$
   - Point 3 $(-2, 0)$: $z_3 = \frac{-2+0}{\sqrt{2}} = -\sqrt{2} \approx -1.414$
   - Point 4 $(0, -2)$: $z_4 = \frac{0-2}{\sqrt{2}} = -\sqrt{2} \approx -1.414$
   *(Check: variance of $\mathbf{z}$ is $\frac{0 + 8 + 2 + 2}{4} = 3 = \lambda_1$!)*

---
## 18. Supervised vs. Unsupervised Learning Comparison

| Dimension | Supervised Learning | Unsupervised Learning |
| :--- | :--- | :--- |
| **Training Input** | $\{(\mathbf{x}^{(i)}, y^{(i)})\}_{i=1}^n$ (features + labels) | $\{\mathbf{x}^{(i)}\}_{i=1}^n$ (features only, no labels) |
| **Primary Objective** | Learn mapping $f: \mathbf{x} \to y$ to predict unseen labels | Discover latent structure, clusters, or low-dim manifolds |
| **Evaluation** | Direct comparison of $\hat{y}$ vs. ground truth $y$ (MSE, Accuracy, F1) | Internal metrics (Inertia, Silhouette, Explained Variance) or downstream utility |
| **Overfitting Check** | Holdout / $K$-Fold Cross-Validation on held-out labels | Reconstruction error, stability, or downstream task validation |
| **Core Tasks** | Regression, Binary/Multi-class Classification | Clustering, Dimensionality Reduction |
| **Algorithms in Syllabus** | Linear/Ridge Regression, Logistic Regression, KNN, Naive Bayes, LDA, SVM, Decision Trees, MLP | K-Means, K-Medoids, Hierarchical Clustering, PCA |

---

## 19. Master Algorithm Comparison Table

| Algorithm | Type | Boundary / Output | Scaling Needed? | Parametric? | Key Hyperparameters | Time Complexity (Train / Predict) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Linear Regression** | Supervised (Reg) | Linear hyperplane | Helpful (for GD) | Yes | None (OLS) | $O(nd^2 + d^3)$ / $O(d)$ |
| **Ridge Regression** | Supervised (Reg) | Linear hyperplane | **Yes** | Yes | $\lambda$ (L2 penalty) | $O(nd^2 + d^3)$ / $O(d)$ |
| **Logistic Regression** | Supervised (Clf) | Linear hyperplane | **Yes** | Yes | $C$ or $\lambda$, threshold $\tau$ | $O(t \cdot nd)$ / $O(d)$ |
| **KNN** | Supervised (Clf/Reg) | Non-linear (Voronoi) | **Yes** | **No** (Lazy) | $K$, distance metric | $O(1)$ / $O(nd)$ |
| **Naive Bayes** | Supervised (Clf) | Linear (in log-odds) or Quadratic (Gaussian) | No | Yes | Smoothing $\alpha$ | $O(nd)$ / $O(Cd)$ |
| **LDA** | Supervised (Clf/DR) | Linear hyperplane | Helpful | Yes | # components ($\le C-1$) | $O(nd^2 + d^3)$ / $O(d)$ |
| **SVM (Linear / Kernel)** | Supervised (Clf) | Linear or Kernelized non-linear | **Yes** | Yes (Dual: $n_{\text{SV}}$) | $C$, kernel, $\gamma$ | $O(n^2 d \text{ to } n^3 d)$ / $O(n_{\text{SV}} d)$ |
| **Decision Tree** | Supervised (Clf/Reg) | Axis-aligned boxes | **No** | **No** | `max_depth`, `min_samples_split` | $O(nd \log n)$ / $O(\text{depth})$ |
| **MLP (Neural Net)** | Supervised (Clf/Reg) | Arbitrary non-linear | **Yes** | Yes | Layers, neurons, $\eta$, activation | $O(t \cdot n \cdot P)$ / $O(P)$ |
| **K-Means** | Unsupervised (Cluster) | Spherical Voronoi cells | **Yes** | Centroids ($K$) | $K$, init method | $O(t K n d)$ / $O(Kd)$ |
| **K-Medoids** | Unsupervised (Cluster) | General distance cells | **Yes** | Medoids ($K$) | $K$, distance metric | $O(t K(n-K)^2 d)$ / $O(Kd)$ |
| **Hierarchical (Agglom.)** | Unsupervised (Cluster) | Dendrogram tree | **Yes** | **No** | Linkage, cut height / $K$ | $O(n^2 \log n \text{ to } n^3)$ |
| **PCA** | Unsupervised (DR) | Orthogonal linear subspace | **Yes** | Top $k$ eigenvectors | $k$ (components) | $O(nd^2 + d^3)$ / $O(dk)$ |

---

## 20. Mathematical Formula Reference Sheet

1. **Standardization & Min-Max:**
   $$x_{\text{std}} = \frac{x - \mu}{\sigma}, \qquad x_{\text{norm}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$
2. **Simple Linear Regression (OLS):**
   $$\hat{\beta}_1 = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}, \qquad \hat{\beta}_0 = \bar{y} - \hat{\beta}_1\bar{x}$$
3. **Multiple Linear & Ridge Regression:**
   $$\hat{\boldsymbol{\beta}}_{\text{OLS}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}, \qquad \hat{\boldsymbol{\beta}}_{\text{ridge}} = (\mathbf{X}^T\mathbf{X} + \lambda \mathbf{I})^{-1}\mathbf{X}^T\mathbf{y}$$
4. **Sigmoid, Log-Odds & Binary Cross-Entropy:**
   $$\sigma(z) = \frac{1}{1+e^{-z}}, \quad \sigma'(z) = \sigma(z)(1-\sigma(z)), \quad \ln\left(\frac{p}{1-p}\right) = \mathbf{w}^T\mathbf{x}+b$$
   $$L_{\text{BCE}} = -\big[y \ln\hat{p} + (1-y)\ln(1-\hat{p})\big]$$
5. **Distances:**
   $$d_2(\mathbf{p}, \mathbf{q}) = \sqrt{\sum_{j=1}^d (p_j - q_j)^2}, \qquad d_1(\mathbf{p}, \mathbf{q}) = \sum_{j=1}^d |p_j - q_j|$$
6. **Naive Bayes & Laplace Smoothing:**
   $$\hat{y} = \arg\max_{C_k} P(C_k) \prod_{j=1}^d P(x_j \mid C_k), \qquad P(w \mid C_k) = \frac{\text{count}(w, C_k) + \alpha}{N_{C_k} + \alpha |V|}$$
7. **Fisher's LDA:**
   $$J(\mathbf{w}) = \frac{\mathbf{w}^T \mathbf{S}_B \mathbf{w}}{\mathbf{w}^T \mathbf{S}_W \mathbf{w}}, \qquad \mathbf{w}^* \propto \mathbf{S}_W^{-1}(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)$$
8. **SVM Margin & Hinge Loss:**
   $$\text{Margin} = \frac{2}{\|\mathbf{w}\|_2}, \qquad L_{\text{hinge}} = \max\big(0, 1 - y_i(\mathbf{w}^T\mathbf{x}_i + b)\big)$$
   $$\text{RBF Kernel: } K(\mathbf{x}_i, \mathbf{x}_j) = \exp\big(-\gamma \|\mathbf{x}_i - \mathbf{x}_j\|_2^2\big)$$
9. **Decision Trees (Entropy, IG, Gini):**
   $$H(S) = -\sum_{k=1}^C p_k \log_2 p_k, \qquad IG(S, A) = H(S) - \sum_v \frac{|S_v|}{|S|} H(S_v), \qquad G(S) = 1 - \sum_{k=1}^C p_k^2$$
10. **Bias-Variance Decomposition:**
    $$\mathbb{E}\big[(y - \hat{f}(x))^2\big] = \text{Bias}(\hat{f}(x))^2 + \text{Var}(\hat{f}(x)) + \sigma^2$$
11. **MLP Activations & Backprop:**
    $$\text{ReLU}(z) = \max(0, z), \qquad \tanh(z) = \frac{e^z - e^{-z}}{e^z + e^{-z}}, \qquad w_{ji}^{(l)} \leftarrow w_{ji}^{(l)} - \eta \, \delta_j^{(l)} a_i^{(l-1)}$$
12. **K-Means & PCA:**
    $$J_{\text{K-Means}} = \sum_{k=1}^K \sum_{\mathbf{x}_i \in S_k} \|\mathbf{x}_i - \boldsymbol{\mu}_k\|_2^2, \qquad \mathbf{\Sigma}\mathbf{u}_j = \lambda_j \mathbf{u}_j, \qquad \text{EVR}_j = \frac{\lambda_j}{\sum_{i=1}^d \lambda_i}$$

---

## 21. Model Selection Guide

```
START: Do you have labeled target y?
  |
  +-- NO (Unsupervised)
  |     +-- Want to group similar points?
  |     |     +-- Know K & want fast spherical clusters? --> K-Means
  |     |     +-- Outliers present or custom distance?    --> K-Medoids
  |     |     +-- Don't know K / want tree hierarchy?   --> Hierarchical (Agglomerative)
  |     +-- Want to compress features / remove correlation? --> PCA (standardize first!)
  |
  +-- YES (Supervised)
        +-- Target y is CONTINUOUS (Regression)
        |     +-- Linear relationship, d < n, interpretable? --> Linear Regression
        |     +-- Correlated features or d > n?              --> Ridge Regression
        |     +-- Non-linear rules, mixed types, no scaling? --> Decision Tree Regressor
        |     +-- Local smoothness, small n?                 --> KNN Regressor
        |     +-- Complex non-linear, large n?               --> MLP Regressor
        |
        +-- Target y is DISCRETE (Classification)
              +-- Need fast baseline + probabilities?
              |     +-- High-dim text / independent features? --> Naive Bayes
              |     +-- Linear boundary + calibrated probs?   --> Logistic Regression
              |     +-- Gaussian classes, shared covariance?  --> LDA
              +-- Need maximum margin / kernel non-linearity (medium n)? --> SVM
              +-- Need interpretable rules, no scaling?      --> Decision Tree Classifier
              +-- Small n, local non-linear boundary?        --> KNN Classifier
              +-- Very large n, complex patterns?            --> MLP (Neural Network)
```

---

## 22. Evaluation Metrics Reference Sheet

### A. Classification Metrics (from the Confusion Matrix)

| | Predicted Positive ($\hat{y} = 1$) | Predicted Negative ($\hat{y} = 0$) |
| :--- | :--- | :--- |
| **Actual Positive ($y = 1$)** | **TP** (True Positive) | **FN** (False Negative — Type II Error) |
| **Actual Negative ($y = 0$)** | **FP** (False Positive — Type I Error) | **TN** (True Negative) |

- **Accuracy:** $\frac{\text{TP} + \text{TN}}{\text{TP} + \text{TN} + \text{FP} + \text{FN}}$ *(Misleading on imbalanced datasets!)*
- **Precision (Positive Predictive Value):** $\frac{\text{TP}}{\text{TP} + \text{FP}}$ *(Of all predicted positives, how many are truly positive? Important when FP is costly, e.g., spam filter.)*
- **Recall (Sensitivity / True Positive Rate, TPR):** $\frac{\text{TP}}{\text{TP} + \text{FN}}$ *(Of all actual positives, how many did we catch? Important when FN is costly, e.g., cancer screening.)*
- **Specificity (True Negative Rate):** $\frac{\text{TN}}{\text{TN} + \text{FP}}$; $\quad \text{FPR} = 1 - \text{Specificity} = \frac{\text{FP}}{\text{TN} + \text{FP}}$.
- **F1-Score (Harmonic Mean of Precision & Recall):**
  $$F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2\text{TP}}{2\text{TP} + \text{FP} + \text{FN}}$$
- **ROC-AUC:** Area under the curve plotting TPR vs. FPR across all thresholds $\tau \in [0, 1]$. $\text{AUC} = 0.5$ is random guessing; $\text{AUC} = 1.0$ is a perfect classifier.

### B. Regression Metrics

- **MAE (Mean Absolute Error):** $\frac{1}{n}\sum_{i=1}^n |y_i - \hat{y}_i|$ *(Robust to outliers).*
- **MSE (Mean Squared Error):** $\frac{1}{n}\sum_{i=1}^n (y_i - \hat{y}_i)^2$ *(Penalizes large errors).*
- **RMSE:** $\sqrt{\text{MSE}}$ *(Same units as $y$).*
- **$R^2$ (Coefficient of Determination):** $1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$.

---
## 23. Practice Questions (85 Original GATE-Style Problems)

> **Note:** All 85 questions below are **original GATE-style practice questions** (including MCQ: single correct, MSQ: one or more correct, and NAT: Numerical Answer Type). Complete step-by-step solutions are in [Section 24](#24-detailed-answer-key-and-solutions).

### Level 1: Basic Understanding (Questions 1–22)

**Q1. [MCQ]** Which of the following best describes the difference between traditional programming and Machine Learning?
(A) Traditional programming uses Python; Machine Learning uses C++.
(B) Traditional programming takes Data + Rules to produce Answers; Machine Learning takes Data + Answers to learn Rules (a Model).
(C) Machine Learning does not require any data.
(D) Traditional programming always generalizes better than Machine Learning.

**Q2. [MCQ]** In a dataset predicting student exam scores from study hours and attendance, `study hours` is a(n) _____, while the `exam score` is the _____.
(A) hyperparameter; parameter
(B) label; feature
(C) feature; label
(D) residual; centroid

**Q3. [MCQ]** Which of the following is a **hyperparameter** rather than a learned parameter?
(A) The slope $\beta_1$ in Linear Regression
(B) The weights $\mathbf{w}$ in Logistic Regression
(C) The number of neighbours $K$ in KNN
(D) The split threshold learned at a Decision Tree node

**Q4. [MCQ]** A model achieves $99.5\%$ accuracy on the training set but only $62\%$ accuracy on the validation set. This is a classic sign of:
(A) Underfitting
(B) High bias
(C) Overfitting
(D) Proper generalization

**Q5. [MCQ]** Which of the following is an example of **Data Leakage**?
(A) Using 5-fold cross-validation on the training set
(B) Computing the mean and standard deviation on the entire dataset before splitting into train and test sets
(C) Holding out $20\%$ of the data as a test set
(D) Using ReLU instead of Sigmoid in a hidden layer

**Q6. [MCQ]** Which task is an example of **Supervised Regression**?
(A) Grouping customers into 4 segments without labels
(B) Classifying an email as Spam or Not Spam
(C) Predicting tomorrow's temperature in degrees Celsius
(D) Reducing 50 features to 2 principal components

**Q7. [MCQ]** In Simple Linear Regression $\hat{y} = \beta_0 + \beta_1 x$, the OLS regression line ALWAYS passes through which point?
(A) $(0, 0)$
(B) $(1, 1)$
(C) $(\bar{x}, \bar{y})$
(D) $(\min x, \min y)$

**Q8. [MCQ]** What happens to Ridge Regression coefficients as the regularization parameter $\lambda \to \infty$?
(A) They approach the OLS estimates
(B) All slope coefficients approach $0$
(C) They grow toward $\pm \infty$
(D) Exactly half of them become zero

**Q9. [MCQ]** Which statement about **Logistic Regression** is TRUE?
(A) It is used for continuous regression problems.
(B) Its output $\sigma(z)$ lies strictly in $(0, 1)$ and represents a probability.
(C) It has a closed-form Normal Equation solution.
(D) It produces axis-aligned rectangular decision boundaries.

**Q10. [MCQ]** In KNN, why is it called a "lazy learner"?
(A) It has low accuracy on all datasets.
(B) It performs no model fitting during training and defers distance computation to prediction time.
(C) It only uses $K = 1$ neighbour.
(D) It ignores all features except the first one.

**Q11. [MCQ]** What is the "naive" assumption in the Naive Bayes classifier?
(A) All classes have equal prior probability.
(B) All features are conditionally independent given the class label.
(C) All features follow a uniform distribution.
(D) The decision boundary is always a circle.

**Q12. [MCQ]** Why is **Laplace smoothing** used in Naive Bayes?
(A) To speed up matrix inversion
(B) To prevent zero probabilities when a feature value never appeared with a class in training
(C) To standardize continuous features
(D) To convert regression into classification

**Q13. [MCQ]** For a $C$-class classification problem in $d$-dimensional space ($d > C$), what is the maximum number of discriminant components Linear Discriminant Analysis (LDA) can produce?
(A) $d$
(B) $C$
(C) $C - 1$
(D) $d - 1$

**Q14. [MCQ]** In a Hard-Margin Support Vector Machine, what are **Support Vectors**?
(A) All training points in the dataset
(B) Only the misclassified points
(C) The training points lying closest to the decision hyperplane (on the margin boundaries)
(D) The centroids of each class

**Q15. [MCQ]** What is the **Gini Impurity** of a perfectly pure node containing $15$ samples of Class A and $0$ samples of Class B?
(A) $0$
(B) $0.25$
(C) $0.5$
(D) $1.0$

**Q16. [MCQ]** In the Bias-Variance decomposition, what is the **irreducible error** $\sigma^2$?
(A) Error caused by using too few training samples
(B) Inherent noise in the data that no model can eliminate
(C) Error caused by high model complexity
(D) Error eliminated by increasing $K$ in $K$-fold CV

**Q17. [MCQ]** In Leave-One-Out Cross-Validation (LOOCV) on a dataset of $n = 50$ samples, how many models are trained?
(A) $1$
(B) $5$
(C) $10$
(D) $50$

**Q18. [MCQ]** What is the output of $\text{ReLU}(z)$ when $z = -4.5$?
(A) $-4.5$
(B) $0$
(C) $1$
(D) $4.5$

**Q19. [MCQ]** Which of the following is an **Unsupervised Learning** algorithm?
(A) Logistic Regression
(B) Linear Discriminant Analysis (LDA)
(C) K-Means Clustering
(D) Decision Tree Classifier

**Q20. [MCQ]** In K-Means clustering, a **centroid** is:
(A) Always an actual data point from the dataset
(B) The arithmetic mean of all points assigned to that cluster
(C) The farthest point from the origin
(D) The median of the entire dataset

**Q21. [MCQ]** A **Dendrogram** is the primary visualization output of which algorithm?
(A) PCA
(B) Hierarchical Clustering
(C) Naive Bayes
(D) Ridge Regression

**Q22. [MCQ]** In Principal Component Analysis (PCA), the Principal Components are the _____ of the covariance matrix.
(A) diagonal entries
(B) eigenvectors
(C) inverse elements
(D) determinants

---

### Level 2: Application (Questions 23–45)

**Q23. [NAT]** Given a training feature vector $x_{\text{train}} = [2, 4, 6, 8]$, compute the Min-Max normalized value of a test point $x_{\text{test}} = 5$ using the training min and max.

**Q24. [NAT]** In Simple Linear Regression, suppose $\bar{x} = 4$, $\bar{y} = 10$, $\sum (x_i - \bar{x})(y_i - \bar{y}) = 24$, and $\sum (x_i - \bar{x})^2 = 8$. What is the predicted value $\hat{y}$ when $x = 6$?

**Q25. [NAT]** A regression model predicts $\hat{\mathbf{y}} = [3, 5, 7, 9]$ for true targets $\mathbf{y} = [2, 5, 9, 8]$. What is the **Mean Squared Error (MSE)**?

**Q26. [NAT]** If $\text{SSE} = 15$ and $\text{SST} = 60$ for a linear regression model on training data, what is $R^2$?

**Q27. [NAT]** For centered 1D data with $\mathbf{X}^T\mathbf{X} = 6$ and $\mathbf{X}^T\mathbf{y} = 18$, what is the Ridge Regression slope $\hat{\beta}_{\text{ridge}}$ when $\lambda = 3$?

**Q28. [NAT]** A Logistic Regression model has weights $\mathbf{w} = [2, -1]^T$ and bias $b = -1$. For input $\mathbf{x} = [1, 1]^T$, what is the predicted probability $\hat{p} = P(y=1 \mid \mathbf{x})$?

**Q29. [NAT]** If the predicted probability of an event in Logistic Regression is $\hat{p} = 0.8$, what are the **log-odds** $\ln\left(\frac{\hat{p}}{1-\hat{p}}\right)$? (Round to 2 decimal places; use $\ln(4) \approx 1.3863$.)

**Q30. [NAT]** Compute the **Manhattan distance** between $\mathbf{p} = (2, -3, 5)$ and $\mathbf{q} = (-1, 1, 2)$.

**Q31. [MCQ]** Given 1D training points $(1, +), (2, +), (4, -), (6, -), (7, +)$, what does a **3-Nearest Neighbour** classifier predict for query $q = 3.5$?
(A) `+`
(B) `-`
(C) Tie
(D) Cannot be determined

**Q32. [NAT]** In a spam filter, out of $100$ emails, $30$ are Spam. The word `"prize"` appears in $15$ of $500$ total words in Spam, and in $5$ of $1000$ total words in Ham. With vocabulary size $|V| = 100$ and Laplace smoothing $\alpha = 1$, what is $P(\text{"prize"} \mid \text{Spam})$? (Round to 4 decimal places.)

**Q33. [NAT]** A linear SVM has weight vector $\mathbf{w} = [6, 8]^T$ and bias $b = -10$. What is the **total margin width** $\frac{2}{\|\mathbf{w}\|_2}$?

**Q34. [NAT]** Using the same SVM ($\mathbf{w} = [6, 8]^T, b = -10$), compute the **Hinge Loss** for a training point $\mathbf{x} = (1, 0)$ with true label $y = +1$.

**Q35. [NAT]** A Decision Tree node has $4$ positive samples and $4$ negative samples. What is its **Entropy** $H(S)$ in bits?

**Q36. [NAT]** A Decision Tree node has $3$ samples of Class A and $1$ sample of Class B. What is its **Gini Impurity**?

**Q37. [NAT]** An MLP has an input layer of $4$ features, one hidden layer of $5$ neurons, and an output layer of $3$ neurons. How many **total trainable parameters** (weights + biases) does this MLP have?

**Q38. [NAT]** A single neuron has weights $\mathbf{w} = [0.5, -1.0]^T$, bias $b = 1.0$, and **ReLU** activation. What is its output for input $\mathbf{x} = [2, 3]^T$?

**Q39. [NAT]** In 1D K-Means clustering, points $\{2, 4, 10, 12\}$ are assigned to two clusters $S_1 = \{2, 4\}$ and $S_2 = \{10, 12\}$. What is the total **Within-Cluster Sum of Squares (Inertia)** $J$?

**Q40. [NAT]** Two clusters are $A = \{1, 3\}$ and $B = \{6, 10\}$ on the 1D number line. What is the **Complete Linkage** distance $D_{\text{complete}}(A, B)$?

**Q41. [NAT]** A PCA on a 3D dataset yields eigenvalues $\lambda_1 = 6$, $\lambda_2 = 3$, $\lambda_3 = 1$. What percentage of total variance is explained by the **first two** principal components combined?

**Q42. [NAT]** A binary classifier has $\text{TP} = 40, \text{FP} = 10, \text{FN} = 20, \text{TN} = 30$. What is its **F1-Score**? (Round to 3 decimal places.)

**Q43. [MSQ]** Which of the following algorithms **require feature scaling** (or are strongly affected by unscaled features)?
(A) K-Nearest Neighbours (KNN)
(B) Decision Tree Classifier
(C) Ridge Regression
(D) Principal Component Analysis (PCA)

**Q44. [MSQ]** Which of the following are valid ways to **reduce overfitting**?
(A) Increase regularization parameter $\lambda$ in Ridge Regression
(B) Decrease $K$ in KNN (e.g., from $K=7$ to $K=1$)
(C) Prune a Decision Tree
(D) Collect more training data

**Q45. [MSQ]** Which statements about **K-Fold Cross-Validation** are TRUE?
(A) Stratified $K$-fold preserves class proportions in every fold.
(B) Standardization parameters ($\mu, \sigma$) should be computed on the full dataset before splitting into $K$ folds.
(C) Increasing $K$ increases the computational cost of cross-validation.
(D) In 10-fold CV on $200$ samples, each validation fold contains $20$ samples.

---

### Level 3: GATE-Level Problems (Questions 46–70)

**Q46. [NAT]** Fit a Simple Linear Regression model $\hat{y} = \beta_0 + \beta_1 x$ to the points $(0, 1), (1, 3), (2, 5)$. What is $\hat{\beta}_0 + \hat{\beta}_1$?

**Q47. [MCQ]** Which of the following statements comparing **L1 (Lasso)** and **L2 (Ridge)** regularization is FALSE?
(A) L1 regularization tends to produce sparse weight vectors with exact zeros.
(B) L2 regularization has a closed-form solution for linear regression.
(C) L1 regularization penalizes the sum of squared weights $\sum w_j^2$.
(D) Both L1 and L2 can reduce model variance.

**Q48. [MCQ]** In Logistic Regression, why is **Binary Cross-Entropy (Log Loss)** preferred over **Mean Squared Error (MSE)**?
(A) MSE cannot be differentiated.
(B) MSE with Sigmoid produces a non-convex cost surface with local minima, whereas Log Loss is convex.
(C) Log Loss always equals $0$ at initialization.
(D) MSE requires knowing the test labels.

**Q49. [NAT]** A Gaussian Naive Bayes classifier has 2 equally likely classes ($P(C_1) = P(C_2) = 0.5$) and 1 feature $x$. For $C_1$: $\mu_1 = 0, \sigma_1^2 = 1$. For $C_2$: $\mu_2 = 4, \sigma_2^2 = 1$. At what exact value of $x$ is $P(C_1 \mid x) = P(C_2 \mid x)$?

**Q50. [MCQ]** Consider two 2D classes with identical covariance matrices $\mathbf{\Sigma}_1 = \mathbf{\Sigma}_2 = \mathbf{I}$, and class means $\boldsymbol{\mu}_1 = (2, 0)^T$ and $\boldsymbol{\mu}_2 = (-2, 0)^T$. What is the direction of Fisher's LDA discriminant vector $\mathbf{w}^*$?
(A) $(0, 1)^T$
(B) $(1, 1)^T$
(C) $(1, 0)^T$ (or $(-1, 0)^T$)
(D) $(1, -1)^T$

**Q51. [MCQ]** In a Soft-Margin SVM, what happens when the hyperparameter $C$ is **decreased** toward $0$?
(A) The margin becomes narrower and training error decreases.
(B) The margin becomes wider, allowing more margin violations, increasing bias and decreasing variance.
(C) All data points become support vectors with zero slack.
(D) The decision boundary becomes identical to Hard-Margin SVM.

**Q52. [NAT]** Consider a binary classification dataset at a root node $S$ with $5$ Positive and $5$ Negative samples. A split divides $S$ into $S_{\text{left}}$ ($4$ Pos, $0$ Neg) and $S_{\text{right}}$ ($1$ Pos, $5$ Neg). Given $\log_2(6) \approx 2.585$ and $\log_2(5) \approx 2.322$, compute the **Information Gain** $IG(S, A)$ in bits. (Round to 3 decimal places.)

**Q53. [MCQ]** Which of the following changes will **increase Bias** and **decrease Variance**?
(A) Increasing `max_depth` of a Decision Tree from $3$ to $20$
(B) Increasing $K$ in KNN from $1$ to $15$
(C) Increasing $C$ in Soft-Margin SVM from $0.1$ to $1000$
(D) Decreasing $\lambda$ in Ridge Regression from $10$ to $0.01$

**Q54. [NAT]** In an MLP, a neuron uses **Sigmoid** activation $g(z) = \sigma(z)$. At a particular input, the neuron's output is $a = \sigma(z) = 0.8$. What is the derivative $g'(z)$ at this input?

**Q55. [NAT]** Consider a 1-hidden-layer MLP with $1$ input $x = 2$, $1$ hidden neuron with ReLU ($w^{(1)} = 1, b^{(1)} = -1$), and $1$ linear output neuron ($w^{(2)} = 3, b^{(2)} = 2$). For true target $y = 8$ and loss $L = \frac{1}{2}(\hat{y} - y)^2$, what is the gradient $\frac{\partial L}{\partial w^{(1)}}$?

**Q56. [MCQ]** Which statement about **K-Means** vs. **K-Medoids** is TRUE?
(A) K-Means is more robust to outliers than K-Medoids.
(B) K-Medoids always chooses cluster centers that are actual data points in the dataset.
(C) K-Means can directly use any arbitrary distance metric (like edit distance) in its update step.
(D) K-Medoids has lower time complexity than K-Means.

**Q57. [MCQ]** In Hierarchical Agglomerative Clustering, which linkage method is most prone to the **"chaining effect"** (merging two distant clusters via a thin bridge of noisy points)?
(A) Complete Linkage
(B) Average Linkage
(C) Single Linkage
(D) Ward's Linkage

**Q58. [NAT]** Given the 2D covariance matrix $\mathbf{\Sigma} = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$, what is the **largest eigenvalue** $\lambda_1$?

**Q59. [NAT]** Using the covariance matrix from Q58 ($\mathbf{\Sigma} = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$), what fraction of total variance is explained by the first principal component? (Express as a decimal rounded to 3 decimal places.)

**Q60. [MCQ]** Suppose you run **PCA** on a dataset with $d = 10$ features and $n = 100$ samples, and then run **LDA** on the same dataset which has $C = 3$ classes. Which statement is guaranteed to be TRUE?
(A) PCA uses the class labels; LDA does not.
(B) PCA can extract at most $2$ components; LDA can extract up to $10$ components.
(C) LDA can extract at most $2$ discriminant components; PCA can extract up to $10$ components.
(D) Both PCA and LDA always produce the exact same projection vectors.

**Q61. [MSQ]** Which of the following statements about **Support Vector Machines (SVM)** are TRUE?
(A) Removing non-support-vector training points does not change the learned decision boundary in Hard-Margin SVM.
(B) The RBF kernel $K(\mathbf{x}_i, \mathbf{x}_j) = \exp(-\gamma \|\mathbf{x}_i - \mathbf{x}_j\|^2)$ always satisfies $0 < K(\mathbf{x}_i, \mathbf{x}_j) \le 1$.
(C) In Soft-Margin SVM, a point with slack $\xi_i = 0.5$ is misclassified.
(D) The optimization problem of linear SVM is convex.

**Q62. [MSQ]** Which of the following are TRUE about **Decision Trees**?
(A) Decision Trees can handle both classification and regression.
(B) Decision Trees naturally produce smooth diagonal linear boundaries.
(C) Unpruned Decision Trees tend to have low bias and high variance.
(D) Monotonic scaling of a single feature (e.g., multiplying `Age` by $12$) does not change the structure of the tree.

**Q63. [MCQ]** A dataset has $990$ Negative samples and $10$ Positive samples. A dummy classifier predicts **Negative for every single sample**. What are its **Accuracy** and **Recall** (for Positive class)?
(A) Accuracy = $99\%$, Recall = $99\%$
(B) Accuracy = $99\%$, Recall = $0\%$
(C) Accuracy = $1\%$, Recall = $100\%$
(D) Accuracy = $50\%$, Recall = $50\%$

**Q64. [MCQ]** In Linear Regression, adding a completely irrelevant random noise feature $x_{\text{noise}}$ to the training data will:
(A) Always decrease training $R^2$
(B) Never decrease training $R^2$ (it stays the same or increases)
(C) Always decrease test MSE
(D) Make $(\mathbf{X}^T\mathbf{X})$ singular

**Q65. [NAT]** A 1D dataset has 6 points: $\{1, 2, 3, 7, 8, 9\}$. Run **1 iteration** of K-Means with initial centroids $\mu_1 = 2$ and $\mu_2 = 4$. What are the updated centroids $(\mu_1', \mu_2')$? Enter $\mu_1' + \mu_2'$.

**Q66. [NAT]** Consider 4 points with pairwise distances: $d(A,B)=1, d(A,C)=4, d(A,D)=6, d(B,C)=3, d(B,D)=5, d(C,D)=2$. Under **Agglomerative Single Linkage**, at what height are clusters $\{A, B\}$ and $\{C, D\}$ merged?

**Q67. [MCQ]** What is the main cause of the **Vanishing Gradient Problem** in deep neural networks using Sigmoid activations?
(A) Sigmoid outputs are always negative.
(B) The maximum derivative of Sigmoid is $0.25$, so multiplying many derivatives $< 0.25$ across layers shrinks gradients exponentially toward $0$.
(C) Sigmoid is non-differentiable at $z = 0$.
(D) Sigmoid has an unbounded output range.

**Q68. [MCQ]** In K-Means, why is **K-Means++** preferred over uniform random initialization?
(A) It guarantees finding the global minimum in 1 iteration.
(B) It spreads initial centroids far apart probabilistically, reducing poor local minima and speeding up convergence.
(C) It automatically selects the optimal value of $K$.
(D) It replaces centroids with medoids.

**Q69. [NAT]** A binary classifier has $\mathbf{w} = [1, 1]^T, b = -2$ in Logistic Regression. If we change the decision threshold from $\tau = 0.5$ to $\tau = \sigma(1) \approx 0.731$, what is the new equation of the decision boundary $x_1 + x_2 = c$? Enter the value of $c$.

**Q70. [MCQ]** When $d > n$ (more features than training samples), why does Ordinary Least Squares fail while Ridge Regression succeeds?
(A) OLS uses L1 penalty; Ridge uses L0 penalty.
(B) In OLS, $\mathbf{X}^T\mathbf{X}$ is singular (not invertible), whereas Ridge adds $\lambda \mathbf{I}$ ($\lambda > 0$), making $(\mathbf{X}^T\mathbf{X} + \lambda\mathbf{I})$ strictly positive definite and invertible.
(C) Ridge drops $d - n$ features randomly.
(D) OLS only works for $d = 1$.

---

### Level 4: Challenging Problems (Questions 71–85)

**Q71. [NAT]** Given 2D centered points $(1, 1), (1, -1), (-1, 1), (-1, -1)$, what is the **largest eigenvalue** of the covariance matrix $\mathbf{\Sigma} = \frac{1}{4}\mathbf{X}^T\mathbf{X}$?

**Q72. [MCQ]** Based on Q71, if you reduce those 4 points from 2D to 1D using PCA, how much variance is lost?
(A) $0\%$
(B) $25\%$
(C) $50\%$
(D) $75\%$

**Q73. [NAT]** In a Soft-Margin SVM with $\mathbf{w} = [1, 2]^T$ and $b = -1$, we have 3 training points:
- $\mathbf{x}_1 = (2, 1), y_1 = +1$
- $\mathbf{x}_2 = (0, 0), y_2 = -1$
- $\mathbf{x}_3 = (1, 0), y_3 = +1$
Compute the **sum of the slack variables** $\xi_1 + \xi_2 + \xi_3$ (using minimal slack $\xi_i = \max(0, 1 - y_i(\mathbf{w}^T\mathbf{x}_i + b))$).

**Q74. [MCQ]** Which of the following statements about **LOOCV vs. 5-Fold CV** is TRUE?
(A) LOOCV always has lower variance in its error estimate than 5-Fold CV.
(B) LOOCV has lower bias in its error estimate (since it trains on $n-1$ samples) but can have higher variance due to high correlation among the $n$ overlapping training sets.
(C) 5-Fold CV trains on fewer samples per fold than LOOCV, so 5-Fold CV has lower bias.
(D) LOOCV is always faster than 5-Fold CV.

**Q75. [NAT]** A Regression Tree node $S$ contains 4 samples with target values $y = \{2, 4, 6, 8\}$. If we split $S$ into $S_L = \{2, 4\}$ and $S_R = \{6, 8\}$, what is the **Variance (MSE) Reduction** achieved by this split?

**Q76. [MCQ]** Suppose you train a 2-layer MLP where **all weights** in all layers are initialized to $0$ (and biases to $0$). What happens during Gradient Descent training?
(A) The network converges rapidly to the global minimum.
(B) All hidden neurons in a layer compute the exact same activation and receive the exact same gradient, failing to break symmetry.
(C) ReLU neurons immediately output $+\infty$.
(D) Backpropagation cannot compute gradients for the output layer.

**Q77. [NAT]** In a Multinomial Naive Bayes model with 2 classes ($C_1, C_2$), $P(C_1) = 0.5, P(C_2) = 0.5$, and vocabulary $V = \{w_1, w_2\}$. Suppose $P(w_1 \mid C_1) = 0.8, P(w_2 \mid C_1) = 0.2$, and $P(w_1 \mid C_2) = 0.3, P(w_2 \mid C_2) = 0.7$. For a document containing `"w1 w1 w2"`, what is the **posterior probability** $P(C_1 \mid \text{doc})$? (Round to 3 decimal places.)

**Q78. [MSQ]** Consider a dataset where Class `+` lies inside a circle $x_1^2 + x_2^2 < 1$ and Class `-` lies on an outer ring $4 < x_1^2 + x_2^2 < 9$, both centered at the origin $(0, 0)$. Which of the following classifiers can separate these two classes **with high accuracy** without manual feature engineering?
(A) Linear Logistic Regression
(B) Linear Discriminant Analysis (LDA)
(C) SVM with RBF Kernel
(D) Decision Tree Classifier (depth $\ge 4$)

**Q79. [NAT]** In a 1D dataset $\{1, 2, 5, 10\}$ with Manhattan distance, we want $K=2$ clusters using **K-Medoids**. If Cluster 1 is $\{1, 2, 5\}$ and Cluster 2 is $\{10\}$, what is the **minimum possible** within-cluster cost $J_{\text{medoid}}$ for this partition?

**Q80. [MCQ]** What happens to the **Training Error** and **Test Error** as we increase the RBF kernel hyperparameter $\gamma$ in an SVM from very small ($\gamma = 0.001$) to very large ($\gamma = 1000$)?
(A) Training error increases; Test error decreases.
(B) Training error decreases (approaches $0$); Test error first decreases then increases (overfitting).
(C) Both Training and Test error remain constant.
(D) Large $\gamma$ causes underfitting.

**Q81. [NAT]** A linear model $\hat{y} = 2x$ is fitted to data generated from $y = 2x + \varepsilon$, where $\varepsilon \sim \mathcal{N}(0, 4)$ (variance $\sigma^2 = 4$). At $x_0 = 3$, assuming $\hat{f}(x_0)$ has Bias $= 0$ and Variance $= 1.5$, what is the **Expected Squared Prediction Error** $\mathbb{E}[(y - \hat{f}(x_0))^2]$?

**Q82. [MCQ]** Suppose you standardize a dataset $\mathbf{X}$ so every feature has mean $0$ and variance $1$, and then apply PCA. What is the **sum of all $d$ eigenvalues** of the correlation/covariance matrix $\mathbf{\Sigma}$ (using $\frac{1}{n}$ or $\frac{1}{n-1}$ matching the standardization)?
(A) $0$
(B) $1$
(C) $d$
(D) $n$

**Q83. [NAT]** In Logistic Regression, the current weights are $w_1 = 0, b = 0$ on a single training sample $(x_1 = 2, y = 1)$. Using Binary Cross-Entropy loss and learning rate $\eta = 0.5$, what is the updated weight $w_1^{\text{new}}$ after **1 step** of Gradient Descent?

**Q84. [MCQ]** Which of the following statements about **LDA vs. Logistic Regression** is TRUE?
(A) Both learn a linear decision boundary in the feature space.
(B) Logistic Regression assumes features are Gaussian with equal covariance matrices; LDA makes no distributional assumption on $\mathbf{x}$.
(C) LDA cannot be used for more than 2 classes.
(D) Logistic Regression maximizes Fisher's ratio $\mathbf{w}^T\mathbf{S}_B\mathbf{w} / \mathbf{w}^T\mathbf{S}_W\mathbf{w}$.

**Q85. [MSQ]** Which of the following statements are **mathematically guaranteed** for Principal Component Analysis (PCA)?
(A) Principal components are mutually orthogonal ($\mathbf{u}_i^T \mathbf{u}_j = 0$ for $i \ne j$).
(B) The projected features $\mathbf{Z}$ are linearly uncorrelated.
(C) The first principal component always aligns with the direction of maximum class separation.
(D) All eigenvalues of the covariance matrix are real and non-negative ($\lambda_j \ge 0$).

---
## 24. Detailed Answer Key and Solutions

### Level 1 Solutions (Q1–Q22)

1. **(B)** Traditional programming applies human-written rules to data to get answers; ML learns the rules (model) from data and historical answers.
2. **(C)** Input attributes are **features**; the target being predicted is the **label**.
3. **(C)** $K$ in KNN is chosen by the practitioner before training (hyperparameter). Slopes, weights, and split thresholds are learned from training data.
4. **(C)** Very high training accuracy coupled with poor validation accuracy is the hallmark of **overfitting** (high variance).
5. **(B)** Computing scaling statistics ($\mu, \sigma$) on the full dataset leaks test distribution information into training. Always split before fitting scalers.
6. **(C)** Temperature is a continuous numerical quantity, making it a supervised regression problem. (A) and (D) are unsupervised; (B) is classification.
7. **(C)** From the OLS normal equation $\hat{\beta}_0 = \bar{y} - \hat{\beta}_1\bar{x}$, setting $x = \bar{x}$ yields $\hat{y} = \bar{y}$.
8. **(B)** As $\lambda \to \infty$, the L2 penalty dominates, shrinking all slope coefficients toward $0$ (leaving only the intercept $\bar{y}$).
9. **(B)** Logistic Regression is a classification model whose sigmoid output $\sigma(z) \in (0, 1)$ represents $P(y=1 \mid \mathbf{x})$.
10. **(B)** KNN does no parameter optimization during training ($O(1)$) and computes distances only when a query arrives.
11. **(B)** Naive Bayes assumes conditional independence among all features given the class label: $P(\mathbf{x} \mid C_k) = \prod_j P(x_j \mid C_k)$.
12. **(B)** Without Laplace smoothing, a single unseen feature value produces a $0$ likelihood, wiping out the entire product of probabilities.
13. **(C)** The between-class scatter matrix $\mathbf{S}_B$ for $C$ classes has rank at most $C - 1$, so LDA yields at most $C - 1$ discriminant directions.
14. **(C)** Support vectors are the critical points on (or inside/violating) the margin boundaries that uniquely determine the hyperplane.
15. **(A)** $G(S) = 1 - (1^2 + 0^2) = 0$.
16. **(B)** Irreducible error $\sigma^2$ is inherent data noise that cannot be reduced by any model.
17. **(D)** LOOCV sets $K = n$, so for $n = 50$ samples, $50$ models are trained (each on $49$ samples).
18. **(B)** $\text{ReLU}(-4.5) = \max(0, -4.5) = 0$.
19. **(C)** K-Means clusters unlabeled data without target labels $y$.
20. **(B)** A centroid is the mean vector of all points in the cluster (not necessarily an actual data point).
21. **(B)** Hierarchical clustering visualizes cluster merges and heights via a dendrogram.
22. **(B)** Principal components are the unit **eigenvectors** of the covariance matrix $\mathbf{\Sigma}$.

### Level 2 Solutions (Q23–Q45)

23. **0.5** — From $x_{\text{train}}$, $x_{\min} = 2, x_{\max} = 8$. $x_{\text{norm}} = \frac{5 - 2}{8 - 2} = \frac{3}{6} = 0.5$.
24. **16** — $\hat{\beta}_1 = \frac{24}{8} = 3$. $\hat{\beta}_0 = 10 - 3(4) = -2$. At $x = 6$, $\hat{y} = -2 + 3(6) = 16$.
25. **1.5** — Errors: $(2-3)=-1, (5-5)=0, (9-7)=2, (8-9)=-1$. Squared errors: $1, 0, 4, 1$. $\text{MSE} = \frac{1+0+4+1}{4} = \frac{6}{4} = 1.5$.
26. **0.75** — $R^2 = 1 - \frac{\text{SSE}}{\text{SST}} = 1 - \frac{15}{60} = 1 - 0.25 = 0.75$.
27. **2** — $\hat{\beta}_{\text{ridge}} = \frac{\mathbf{X}^T\mathbf{y}}{\mathbf{X}^T\mathbf{X} + \lambda} = \frac{18}{6 + 3} = \frac{18}{9} = 2$.
28. **0.5** — $z = 2(1) + (-1)(1) - 1 = 0$. $\hat{p} = \sigma(0) = \frac{1}{1+e^0} = 0.5$.
29. **1.39** (or **1.3863**) — $\ln\left(\frac{0.8}{1 - 0.8}\right) = \ln\left(\frac{0.8}{0.2}\right) = \ln(4) \approx 1.39$.
30. **10** — $d_1(\mathbf{p}, \mathbf{q}) = |2 - (-1)| + |-3 - 1| + |5 - 2| = 3 + 4 + 3 = 10$.
31. **(C)** Distances from $q = 3.5$: to $4(-)$ is $0.5$; to $2(+)$ is $1.5$; to $1(+)$ is $2.5$; to $6(-)$ is $2.5$. Since the 3rd nearest neighbour is tied between $1(+)$ and $6(-)$, the 3-NN vote is a tie!
32. **0.0267** — $P(\text{"prize"} \mid \text{Spam}) = \frac{15 + 1}{500 + 1 \times 100} = \frac{16}{600} \approx 0.0267$.
33. **0.2** — $\|\mathbf{w}\|_2 = \sqrt{6^2 + 8^2} = 10$. Margin $= \frac{2}{10} = 0.2$.
34. **5** — $z = 6(1) + 8(0) - 10 = -4$. Hinge loss $= \max(0, 1 - (+1)(-4)) = \max(0, 5) = 5$.
35. **1** — $p_+ = 0.5, p_- = 0.5 \implies H(S) = -0.5\log_2(0.5) - 0.5\log_2(0.5) = 1$ bit.
36. **0.375** — $p_A = 3/4 = 0.75, p_B = 1/4 = 0.25 \implies G(S) = 1 - (0.75^2 + 0.25^2) = 1 - (0.5625 + 0.0625) = 0.375$.
37. **43** — Layer 1: $(4 + 1) \times 5 = 25$. Layer 2: $(5 + 1) \times 3 = 18$. Total $= 25 + 18 = 43$.
38. **0** — $z = 0.5(2) - 1.0(3) + 1.0 = -1.0 \implies \text{ReLU}(-1.0) = 0$.
39. **4** — Centroids: $\mu_1 = 3, \mu_2 = 11$. Inertia $J = (2-3)^2 + (4-3)^2 + (10-11)^2 + (12-11)^2 = 1 + 1 + 1 + 1 = 4$.
40. **9** — Complete linkage is the maximum pairwise distance: $|1 - 10| = 9$.
41. **90** ($90\%$) — $\frac{\lambda_1 + \lambda_2}{\lambda_1 + \lambda_2 + \lambda_3} = \frac{6 + 3}{6 + 3 + 1} = \frac{9}{10} = 90\%$.
42. **0.727** — $F_1 = \frac{2\text{TP}}{2\text{TP} + \text{FP} + \text{FN}} = \frac{2(40)}{80 + 10 + 20} = \frac{80}{110} \approx 0.727$.
43. **(A, C, D)** KNN (distances), Ridge (penalizes weight magnitudes), and PCA (maximizes variance) all depend on feature scale. Decision trees do not.
44. **(A, C, D)** Increasing $\lambda$, pruning trees, and collecting more data all reduce overfitting. Decreasing $K$ in KNN *increases* overfitting.
45. **(A, C, D)** (B) is false because scaling on the full dataset causes data leakage!

### Level 3 Solutions (Q46–Q70)

46. **3** — All 3 points lie exactly on $y = 1 + 2x$, so $\hat{\beta}_0 = 1, \hat{\beta}_1 = 2 \implies \hat{\beta}_0 + \hat{\beta}_1 = 3$.
47. **(C)** L1 penalizes $\sum |w_j|$ (absolute values), whereas L2 penalizes $\sum w_j^2$.
48. **(B)** Combining Sigmoid with MSE creates a non-convex loss with local minima; Binary Cross-Entropy is convex.
49. **2** — Since priors and variances are equal, $P(C_1 \mid x) = P(C_2 \mid x)$ occurs at the midpoint of the means: $\frac{0 + 4}{2} = 2$.
50. **(C)** $\mathbf{w}^* \propto \mathbf{S}_W^{-1}(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2) \propto \mathbf{I}^{-1}(4, 0)^T = (4, 0)^T \propto (1, 0)^T$.
51. **(B)** Smaller $C$ penalizes slack variables less, widening the margin (higher bias, lower variance).
52. **0.610** — $H(S) = 1.0$. $H(S_{\text{left}}) = 0$. $H(S_{\text{right}}) = -\frac{1}{6}\log_2\frac{1}{6} - \frac{5}{6}\log_2\frac{5}{6} = \frac{2.585}{6} + \frac{5(2.585 - 2.322)}{6} = 0.4308 + 0.2192 = 0.650$. $IG = 1.0 - \big(\frac{4}{10}(0) + \frac{6}{10}(0.650)\big) = 1.0 - 0.390 = 0.610$.
53. **(B)** Increasing $K$ in KNN smooths the boundary, increasing bias and decreasing variance. (A, C, D all increase complexity/variance.)
54. **0.16** — $\sigma'(z) = \sigma(z)(1 - \sigma(z)) = 0.8(1 - 0.8) = 0.16$.
55. **-18** — Forward: $z^{(1)} = 1(2)-1 = 1 \implies a^{(1)} = 1$; $\hat{y} = 3(1)+2 = 5$. Backward: $\delta^{(2)} = 5 - 8 = -3$; $\delta^{(1)} = 3(-3)\cdot 1 = -9$; $\frac{\partial L}{\partial w^{(1)}} = \delta^{(1)} x = -9(2) = -18$.
56. **(B)** K-Medoids restricts cluster centers to actual data points, making it robust to outliers (though slower than K-Means).
57. **(C)** Single linkage merges based on the single closest pair, causing chaining.
58. **6** — $\det(\mathbf{\Sigma} - \lambda\mathbf{I}) = (5-\lambda)(2-\lambda) - 4 = \lambda^2 - 7\lambda + 6 = (\lambda-6)(\lambda-1) = 0 \implies \lambda_1 = 6$.
59. **0.857** — $\frac{\lambda_1}{\lambda_1 + \lambda_2} = \frac{6}{6 + 1} = \frac{6}{7} \approx 0.857$.
60. **(C)** PCA is unsupervised and can extract up to $d = 10$ components; LDA is supervised and extracts at most $C - 1 = 2$ components.
61. **(A, B, D)** (C) is false: a point with $0 < \xi_i < 1$ is inside the margin, not misclassified ($\xi_i > 1$ is misclassified).
62. **(A, C, D)** (B) is false: Decision Trees produce axis-aligned (orthogonal) boundaries, not diagonal ones.
63. **(B)** Accuracy $= \frac{990}{1000} = 99\%$, but $\text{TP} = 0$, so Recall $= \frac{0}{10} = 0\%$.
64. **(B)** Adding any feature gives OLS at least as much flexibility to fit training data (it can always set the new weight to $0$), so training $R^2$ never decreases.
65. **10** — Midpoint between $\mu_1=2$ and $\mu_2=4$ is $3$. Points $\{1, 2, 3\}$ go to $S_1$ ($\mu_1' = 2$); $\{7, 8, 9\}$ go to $S_2$ ($\mu_2' = 8$). $\mu_1' + \mu_2' = 2 + 8 = 10$.
66. **3** — Single linkage distance $= \min(d(A,C)=4, d(A,D)=6, d(B,C)=3, d(B,D)=5) = 3$.
67. **(B)** Because $\max \sigma'(z) = 0.25$, multiplying many gradients $< 0.25$ across deep layers causes gradients to vanish exponentially.
68. **(B)** K-Means++ spreads initial centroids apart probabilistically, avoiding poor local minima.
69. **3** — $\hat{p} \ge \sigma(1) \iff z \ge 1 \iff x_1 + x_2 - 2 = 1 \iff x_1 + x_2 = 3 \implies c = 3$.
70. **(B)** When $d > n$, $\mathbf{X}^T\mathbf{X}$ has rank at most $n < d$ (singular). Adding $\lambda \mathbf{I}$ ($\lambda > 0$) makes all eigenvalues strictly positive.

### Level 4 Solutions (Q71–Q85)

71. **1** — $\mathbf{\Sigma} = \frac{1}{4}\mathbf{X}^T\mathbf{X} = \frac{1}{4}\begin{bmatrix} 4 & 0 \\ 0 & 4 \end{bmatrix} = \mathbf{I}_2$. Both eigenvalues are $1$, so $\lambda_1 = 1$.
72. **(C)** Since $\lambda_1 = \lambda_2 = 1$, keeping 1 PC retains $\frac{1}{1+1} = 50\%$ of variance and loses $50\%$.
73. **1** — $\mathbf{x}_1$: $z_1 = 2+2-1 = 3, y_1 z_1 = 3 \implies \xi_1 = 0$. $\mathbf{x}_2$: $z_2 = -1, y_2 z_2 = (-1)(-1) = 1 \implies \xi_2 = 0$. $\mathbf{x}_3$: $z_3 = 1+0-1 = 0, y_3 z_3 = 0 \implies \xi_3 = \max(0, 1-0) = 1$. Sum $= 1$.
74. **(B)** LOOCV trains on $n-1$ samples (very low bias) but its $n$ training folds overlap by $n-2$ points, causing high correlation and potentially higher variance than 5-fold CV.
75. **4** — $\text{MSE}(S) = \frac{(2-5)^2+(4-5)^2+(6-5)^2+(8-5)^2}{4} = \frac{20}{4} = 5$. $\text{MSE}(S_L) = \frac{1+1}{2} = 1$; $\text{MSE}(S_R) = 1$. Reduction $= 5 - (0.5(1) + 0.5(1)) = 4$.
76. **(B)** Zero initialization fails to break symmetry: all hidden neurons in a layer remain identical forever.
77. **0.670** — $\text{Score}(C_1) = 0.5 \times 0.8^2 \times 0.2 = 0.064$. $\text{Score}(C_2) = 0.5 \times 0.3^2 \times 0.7 = 0.0315$. $P(C_1 \mid \text{doc}) = \frac{0.064}{0.064 + 0.0315} = \frac{0.064}{0.0955} \approx 0.670$.
78. **(C, D)** Linear Logistic Regression and LDA cannot separate concentric circles. RBF SVM maps to higher dimensions radially, and a Decision Tree can box in the inner circle.
79. **4** — In $\{1, 2, 5\}$, choosing medoid $2$ gives $|1-2|+|2-2|+|5-2| = 4$ (medoid $1$ gives $5$; medoid $5$ gives $7$). Cluster $\{10\}$ has cost $0$. Min cost $= 4$.
80. **(B)** Large $\gamma$ makes RBF kernels very narrow, fitting training points tightly (low train error) but overfitting test data.
81. **5.5** — $\mathbb{E}[(y - \hat{f}(x_0))^2] = \text{Bias}^2 + \text{Variance} + \sigma^2 = 0^2 + 1.5 + 4 = 5.5$.
82. **(C)** Sum of eigenvalues equals $\text{Trace}(\mathbf{\Sigma}) = \sum_{j=1}^d \text{Var}(x_j) = \sum_{j=1}^d 1 = d$.
83. **0.5** — $z = 0 \implies \hat{p} = 0.5$. $\frac{\partial L}{\partial w_1} = (\hat{p} - y)x_1 = (0.5 - 1)(2) = -1$. $w_1^{\text{new}} = 0 - 0.5(-1) = 0.5$.
84. **(A)** Both LDA and Logistic Regression learn linear decision boundaries $\mathbf{w}^T\mathbf{x} + b = 0$. (LDA assumes Gaussian classes with equal covariance, not Logistic Regression.)
85. **(A, B, D)** Covariance matrices are symmetric and PSD, so eigenvalues are real/non-negative, eigenvectors are orthogonal, and projected features are uncorrelated. PCA is unsupervised so (C) is false.

---

## 25. References

1. **Official GATE Data Science & Artificial Intelligence (DA) Syllabus** — Indian Institute of Science (IISc) / IITs: [GATE Official Portal](https://gate2025.iitr.ac.in/)
2. **Bishop, C. M. (2006).** *Pattern Recognition and Machine Learning*. Springer. (Linear models, Bayesian methods, PCA, Neural Networks, SVMs).
3. **Hastie, T., Tibshirani, R., & Friedman, J. (2009).** *The Elements of Statistical Learning* (2nd ed.). Springer. [Online PDF](https://hastie.su.domains/ElemStatLearn/)
4. **James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021).** *An Introduction to Statistical Learning* (2nd ed.). Springer. [Online PDF](https://www.statlearning.com/)
5. **Mitchell, T. M. (1997).** *Machine Learning*. McGraw-Hill. (Decision Trees, Naive Bayes, Concept Learning).
6. **Géron, A. (2022).** *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly Media.
7. **Scikit-Learn Official Documentation:** User Guide for Supervised and Unsupervised Learning — [https://scikit-learn.org/stable/user_guide.html](https://scikit-learn.org/stable/user_guide.html)
