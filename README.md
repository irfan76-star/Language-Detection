# Language Detection Using Machine Learning

A Machine Learning classification project that identifies the language of a given text using Natural Language Processing (NLP) techniques and the Multinomial Naive Bayes algorithm.

## Overview

Language detection is an important application of Natural Language Processing that enables systems to automatically recognize the language in which a piece of text is written.

This project implements a supervised machine learning model trained to classify text into 17 different languages. It uses CountVectorizer for text feature extraction and Multinomial Naive Bayes for language classification.

## Project Objectives

- Develop a machine learning model for automatic language identification.
- Explore and analyze a multilingual text dataset.
- Convert textual data into numerical features.
- Train and evaluate a classification model.
- Test the model with new text inputs.

## Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data handling and analysis |
| Scikit-learn | Machine learning implementation |
| CountVectorizer | Text feature extraction |
| Multinomial Naive Bayes | Classification algorithm |
| Jupyter Notebook | Development environment |

## Dataset Information

The dataset contains **10,337 text samples** distributed across 17 languages.

- Total records: 10,337
- Features: Text and Language
- Target variable: Language
- Number of language classes: 17

### Supported Languages

Arabic, Danish, Dutch, English, French, German, Greek, Hindi, Italian, Kannada, Malayalam, Portuguese, Russian, Spanish, Swedish, Tamil, and Turkish.

## Methodology

The project follows these major steps:

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Exploration:** Examined the dataset structure, dimensions and language distribution.
3. **Data Splitting:** Divided the dataset into training and testing sets.
4. **Feature Extraction:** Used CountVectorizer to convert text into numerical representations.
5. **Model Training:** Implemented the Multinomial Naive Bayes classifier.
6. **Prediction:** Tested the trained model using unseen text samples.
7. **Evaluation:** Evaluated model performance using accuracy score, confusion matrix and classification report.

## Model Performance

The trained model achieved an accuracy of:

### 98.38%

The model was evaluated using a test set containing 2,585 samples.

Evaluation metrics included:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Sample Prediction

The trained model can identify the language of a new text input.

Example:

```python
p.predict(["ب المقالات تعاونيًا بواسطة متطوعين مح"])
```

Output:

```python
['Arabic']
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd Language-Detection-Using-Machine-Learning
```

### 3. Install the required libraries

```bash
pip install pandas scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

Open `LANGUAGEDETECTION.ipynb` and execute the cells.

**Note:** Ensure that the dataset path in the notebook is updated to match your local environment.

## Future Improvements

- Develop a simple web interface for real-time language detection.
- Improve model performance with additional multilingual datasets.
- Explore alternative NLP feature extraction techniques.
- Deploy the trained model as a web application or API.

## Author

**Irfan**

Machine Learning | Python | Natural Language Processing

---

*This project was developed as part of my learning journey in Machine Learning and Natural Language Processing.*
