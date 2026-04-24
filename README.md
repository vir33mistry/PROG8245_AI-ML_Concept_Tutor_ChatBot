# AI/ML Concept Tutor Chatbot with Text Classification Pipeline

## Project Overview

This project implements an **AI/ML Concept Tutor Chatbot** for explaining Artificial Intelligence and Machine Learning concepts. The chatbot is designed as a course-focused educational assistant with support for text-based interaction, multilingual input/output ideas, and audio/text chatbot workflow.

Along with the chatbot, this project also includes a complete **text classification machine learning pipeline** required for the final dry-run project. The pipeline uses TF-IDF, dimensionality reduction, classification models, confusion matrices, and model comparison metrics.

## Project Purpose

The goal of this project is to show how NLP and machine learning techniques can support a chatbot system. User questions are processed as text, converted into numerical features, reduced into dense feature representations, and classified using supervised learning models.

This project is not a full large language model. It is a course-focused AI/ML tutor chatbot that uses a structured knowledge base, NLP preprocessing, retrieval/vectorization, evaluation logic, multilingual input/output concepts, and audio feature planning.

## Main Topics Covered

- Text preprocessing
- TF-IDF feature extraction
- Naive Bayes classification
- Logistic Regression classification
- SVD / Latent Semantic Analysis
- PCA dimensionality reduction
- Confusion matrix evaluation
- Accuracy, precision, recall, and F1-score
- Model comparison
- Chatbot intent detection
- AI/ML concept tutoring

## Models Implemented

| Model | Features Used | Algorithm | Purpose |
|---|---|---|---|
| Model 1 | TF-IDF | Naive Bayes | Baseline model using sparse text features |
| Model 2 | SVD-reduced TF-IDF | Logistic Regression | Dense semantic feature model |
| Model 3 | PCA-reduced TF-IDF | Logistic Regression | Dimensionality reduction comparison model |

## Evaluation Metrics

Each model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

The notebook also includes visual confusion matrices and a comparison table to explain which model performs better and why.

## Project Structure

```text
PROG8245-CSCN8010_Final_Project_Dry_Run/
│
├── app.py
├── README.md
├── requirements.txt
├── .gitignore
├── PROJECT_FIX_SUMMARY.md
│
├── data/
│   ├── chatbot_intent_dataset.csv
│   └── concept_knowledge.json
│
├── documentation/
│   ├── software_architecture.md
│   ├── software_architecture.png
│   ├── technical_notes.md
│   ├── user_manual.md
│   └── relevances.png
│
├── models/
│   └── README.md
│
├── notebooks/
│   ├── FinalProjectDryRun_AI_ML_Concept_Tutor_Chatbot.ipynb
│   └── FinalProjectDryRun_AI_ML_Concept_Tutor_Chatbot_FIXED.ipynb
│
└── src/
    ├── data_processing.py
    ├── evaluate.py
    ├── predict.py
    └── train.py
```

## Dataset

The project uses a text-based chatbot intent dataset for binary classification.

- Type: Text dataset
- Task: Binary classification
- Labels: Supervised learning labels
- Split: 75% training and 25% testing
- Purpose: Classify user text for chatbot intent/evaluation

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-github-repository-link>
cd PROG8245-CSCN8010_Final_Project_Dry_Run
```

### 2. Create a Python 3.11 Virtual Environment

```bash
py -3.11 -m venv venv
```

### 3. Activate the Virtual Environment

For Windows PowerShell:

```bash
.\venv\Scripts\activate
```

### 4. Install Required Packages

```bash
python -m pip install --upgrade pip
pip install --no-cache-dir -r requirements.txt
```

### 5. Run the Notebook

```bash
jupyter notebook
```

Then open:

```text
notebooks/FinalProjectDryRun_AI_ML_Concept_Tutor_Chatbot_FIXED.ipynb
```

Run all cells from top to bottom.

## How to Run the Chatbot App

After installing the requirements, run:

```bash
streamlit run app.py
```

## Required Deliverables Covered

- Jupyter Notebook with code and markdown explanations
- TF-IDF feature extraction
- Naive Bayes baseline model
- SVD dimensionality reduction
- Logistic Regression with SVD features
- PCA dimensionality reduction
- Logistic Regression with PCA features
- Three confusion matrix visualizations
- Model comparison chart/table
- Written interpretation of results
- README file
- GitHub-ready project structure

## Human Explanation for Presentation

In this project, I built an AI/ML concept tutor chatbot, but I also added the required machine learning pipeline behind it. The main idea is that chatbot messages are text, so first I convert them into numerical features using TF-IDF. Then I use Naive Bayes as a baseline model. After that, I reduce the feature size using SVD and PCA, and train Logistic Regression models on those reduced features. Finally, I compare all three models using accuracy, precision, recall, F1-score, and confusion matrices. This helps me understand which model works better for text classification and how dimensionality reduction affects the result.

## Author

**Viraj Dipakkumar Mistry**           **Student ID - 9088985**
**Param Avinashkumar Rasaniya**       **Student ID - 9086095**


## Notes

This project is prepared for academic learning and final project presentation purposes. The notebook should be executed before submission so that all outputs, confusion matrices, and comparison results are visible.
