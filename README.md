# NLP_Assigniment
# Amharic Named Entity Recognition: Rule-Based vs Machine Learning Approaches

1. Project Overview

This project implements and compares three Named Entity Recognition (NER) systems for Amharic news articles:

Rule-Based NER

spaCy-Based NER

XLM-RoBERTa-Based NER

The objective is to identify and classify named entities in Amharic text into three categories:

PERSON: Names of people.

ORG: Names of organizations.

GPE: Geopolitical entities and geographical locations, approximated from the original LOC annotation.

The three approaches are evaluated using precision, recall, and F1-score to compare their performance.

2. Environment Setup

This project was developed using Google Colab and Python.

Requirements

The main libraries used include:

Python

PyTorch

Hugging Face Transformers

Hugging Face Datasets

spaCy

seqeval

scikit-learn

Install dependencies

Run the following command in a Google Colab cell:

!pip install -q transformers datasets accelerate spacy seqeval scikit-learn

If using a GPU, enable it through:

Runtime → Change runtime type → T4 GPU (or another available GPU).

The project uses the pretrained model:

FacebookAI/xlm-roberta-base

3. How to Run the Notebook

Open Google Colab: https://colab.research.google.com/

Upload or open Project2_Amharic_NER_Comparison.ipynb.

Select a GPU runtime if available.

Run the notebook cells in order, starting from the environment setup.

Load the Amharic MasakhaNER dataset.

Prepare and map the entity labels.

Train and evaluate the rule-based, spaCy, and XLM-RoBERTa systems.

Review the evaluation metrics and error analysis.

The notebook contains the data preparation, model training, prediction, and evaluation procedures.

4. Data Source and Provenance

Primary dataset

Dataset name: MasakhaNER
Language configuration: Amharic (amh)
Source: https://huggingface.co/datasets/masakhane/masakhaner
Original project repository: https://github.com/masakhane-io/masakhane-ner

Data origin: Publicly available dataset.

Collection method: The project uses the existing Amharic news-domain dataset provided by MasakhaNER. 
