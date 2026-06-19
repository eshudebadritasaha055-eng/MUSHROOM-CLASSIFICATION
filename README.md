# Mushroom Classification using Machine Learning

## Overview

This project aims to classify mushrooms as **Edible** or **Poisonous** using machine learning techniques. The dataset contains various physical characteristics of mushrooms, such as cap shape, color, odor, gill size, and habitat.

The objective is to develop a classification model that can accurately determine whether a mushroom is safe to eat based on its observable features.

---

## Problem Statement

Identifying poisonous mushrooms is an important task because consuming toxic mushrooms can cause severe illness or death. Manual identification requires expert knowledge and can be error-prone.

The goal of this project is to build a machine learning model capable of predicting mushroom edibility using the characteristics provided in the dataset.

---

## Dataset Information

### Dataset Source

This dataset was originally contributed to the UCI Machine Learning Repository and contains descriptions of hypothetical samples corresponding to 23 species of gilled mushrooms in the Agaricus and Lepiota family.

The dataset was derived from:

**The Audubon Society Field Guide to North American Mushrooms (1981)**

### Dataset Characteristics

* Total Records: 8,124
* Features: Multiple categorical attributes
* Target Variable: Mushroom Class

### Target Classes

| Class | Description |
| ----- | ----------- |
| 0     | Edible      |
| 1     | Poisonous   |

For safety purposes, mushrooms of unknown edibility were grouped with the poisonous category.

---

## Features Included

The dataset contains several mushroom characteristics, including:

* Cap Shape
* Cap Surface
* Cap Color
* Bruises
* Odor
* Gill Attachment
* Gill Spacing
* Gill Size
* Gill Color
* Stalk Shape
* Stalk Surface
* Stalk Color
* Veil Type
* Veil Color
* Ring Number
* Ring Type
* Spore Print Color
* Population
* Habitat

Most features are categorical and were encoded into numerical values before training.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Project Workflow

### 1. Data Collection

Loaded the mushroom dataset and examined its structure.

### 2. Data Exploration

Performed exploratory data analysis to understand:

* Class distribution
* Feature distributions
* Correlations
* Missing values

### 3. Data Preprocessing

* Checked for missing values
* Encoded categorical features using label encoding
* Prepared training and testing datasets

### 4. Model Training

A classification model was trained using the processed dataset to predict mushroom edibility.

### 5. Model Evaluation

The model was evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Classification Report
* Confusion Matrix

---

## Model Performance

### Classification Report

| Class         | Precision | Recall | F1-Score | Support |
| ------------- | --------- | ------ | -------- | ------- |
| Edible (0)    | 1.00      | 1.00   | 1.00     | 843     |
| Poisonous (1) | 1.00      | 1.00   | 1.00     | 782     |

### Overall Performance

| Metric    | Score   |
| --------- | ------- |
| Accuracy  | 100.00% |
| Precision | 100.00% |
| Recall    | 100.00% |
| F1 Score  | 100.00% |

### Average Scores

| Metric                     | Value |
| -------------------------- | ----- |
| Macro Average Precision    | 1.00  |
| Macro Average Recall       | 1.00  |
| Macro Average F1 Score     | 1.00  |
| Weighted Average Precision | 1.00  |
| Weighted Average Recall    | 1.00  |
| Weighted Average F1 Score  | 1.00  |

---

## Results

The machine learning model achieved perfect classification performance on the test dataset.

* Correctly identified all edible mushrooms.
* Correctly identified all poisonous mushrooms.
* No false positives or false negatives were observed during testing.

This demonstrates that the selected mushroom characteristics provide highly discriminative information for determining edibility.

---

## Key Insights

* Odor is one of the strongest indicators of mushroom toxicity.
* Gill size and gill color contribute significantly to classification.
* Several physical characteristics show strong relationships with mushroom edibility.
* Machine learning can effectively assist in mushroom identification tasks.

---

## Applications

This project can be useful in:

* Educational mushroom identification systems
* Biological research
* Food safety analysis
* Machine learning classification studies
* Pattern recognition applications

---

## Conclusion

This project successfully developed a machine learning model capable of classifying mushrooms as edible or poisonous with 100% accuracy on the test dataset.

The results indicate that mushroom characteristics contain sufficient information for highly accurate classification. The project demonstrates the effectiveness of machine learning algorithms in solving real-world biological classification problems.

---

## Future Improvements

* Test multiple machine learning algorithms for comparison
* Perform feature importance analysis
* Apply cross-validation for robustness
* Develop a web-based mushroom identification application
* Explore deep learning approaches for image-based mushroom classification

---

## Author

Machine Learning Internship Project

Mushroom Classification using Python and Machine Learning.
# MUSHROOM-CLASSIFICATION
