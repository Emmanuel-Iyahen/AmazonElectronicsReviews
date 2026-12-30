# SENTIMENT ANALYSIS ON AMAZON ELECTRONICS REVIEWS



![PowerBI Dashboard](bi.png)

## About the Project

This project implements a scalable **Big Data processing and Natural Language Processing (NLP) pipeline** using Apache Spark (PySpark) to process and prepare Amazon Electronics customer reviews for sentiment analysis.

The project processes approximately **1.38 million records**, transforming raw, unstructured text into structured Spark DataFrames. It applies distributed data processing, missing-value handling, text cleaning, normalisation and feature preparation to produce a dataset suitable for machine learning and deep learning applications.

## Key Features

- **Distributed Data Processing:** Large-scale data processing using Apache Spark and PySpark.
- **Data Transformation:** Conversion of unstructured review data into structured DataFrames.
- **Data Cleaning:** Handling missing values and retaining 965,826 records.
- **NLP Preprocessing:** Text normalisation, punctuation removal, numerical character removal and whitespace cleaning.
- **Feature Engineering:** Combining review summaries and review descriptions into a unified text feature.
- **Machine Learning Preparation:** Preparing customer reviews and ratings for sentiment classification.

## Technologies Used

- Python
- Apache Spark
- PySpark
- Spark SQL
- Resilient Distributed Datasets (RDDs)
- Natural Language Processing (NLP)
- Regular Expressions (Regex)

## Dataset Overview

| Metric | Value |
|---|---:|
| Dataset | Amazon Electronics Reviews |
| Initial parsed records | 1,379,754 |
| Records after cleaning | 965,826 |
| Data processing framework | Apache Spark |
| Application domain | Customer Sentiment Analysis |

The project demonstrates the application of distributed computing and NLP techniques to large-scale e-commerce data, establishing a foundation for automated sentiment classification, customer feedback analysis and business intelligence.

Huge thanks to the open-source community and the LangChain team!

![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-blueviolet)
