SMS Spam Detection Using Machine Learning

Overview

This research project evaluates the impact of class imbalance handling on SMS spam detection using Logistic Regression and Support Vector Machine (SVM).

Research Objective

To investigate how class weighting affects spam detection performance, particularly spam recall and F1-score, while maintaining fair and reproducible model evaluation.

Dataset

- Source: UCI SMS Spam Collection
- Task: Binary classification (Ham / Spam)
- Preprocessing: Duplicate removal and TF-IDF feature extraction

Models

- Logistic Regression
- Linear Support Vector Machine (SVM)
- Standard and class-weighted configurations

Experimental Methodology

- Repeated Stratified 5-Fold Cross-Validation
- 5 repetitions
- 25 evaluation folds
- Random seed: 42
- TF-IDF feature extraction within the modeling pipeline to reduce data leakage risk

Evaluation Metrics

- Accuracy
- Spam Precision
- Spam Recall
- Spam F1-score
- Macro F1-score
- Average Precision

Repository Contents

- "SMS_Spam_Research_Exploration.ipynb" — Experimental notebook
- "SMS-Spam-Detection.pdf" — Research paper
- "requirements.txt" — Python dependencies

Setup

Install the required packages:

pip install -r requirements.txt

Run the Project

1. Download or open the notebook in Google Colab.
2. Obtain the SMS Spam Collection dataset from the UCI repository.
3. Update dataset paths to match your environment.
4. Run the notebook cells in order.

Reproducibility

The experiments use a fixed random seed and repeated stratified cross-validation. Dataset paths may need to be updated for a different environment.

For exact reproduction, use the same dataset version, preprocessing steps, package versions, and evaluation configuration.

Limitations

The study focuses on classical machine learning models and a single SMS dataset. Results may not generalize to other messaging domains or newer spam patterns.

License

This project is released under the MIT License.
