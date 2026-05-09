# Assignment17_NPL_pipeline_data_cleanning
## Assignment 17: Text Cleaning Preprocessing & NLP Pipeline

### Problem Statement
You are working as an NLP Engineer. Before building any NLP or GenAl model, raw text data must be cleaned and preprocessed properly. In this assignment, you will build a complete NLP preprocessing pipeline starting from raw text to model-ready text.

This assignment focuses ONLY on:
1. NLP Pipeline & Basic Text Cleaning
2. Advanced Text Cleaning
3. Basic Text Preprocessing techniques
No vectorization, no ML models yet, only text preparation.

# PART 1 - NLP Pipeline & Basic Text Cleaning

## Task 1: Understanding Raw Text Data
1. Load the text dataset using Pandas.
2. Print:
• First 5 text samples
• Length of each text
3. Identify common issues in raw text such as:
• Uppercase/lowercase mismatch
• Punctuation
• Numbers
• Extra spaces

## Task 2: Basic Text Cleaning
Apply the following basic cleaning steps:
1. Convert text to lowercase
2. Remove punctuation
3. Remove numbers
4. Remove extra whitespaces
5. Other Techniques Mentioned in the Lectures Store cleaned text in a new column: clean_text_basic.
Extra (optional): Compare original text vs cleaned text side by side.

# PART 2 - Advanced Text Cleaning

## Task 3: Removing Noise
Apply advanced cleaning techniques:
1. Remove URLs
2. Remove email addresses
3. Remove HTML tags
4. Remove special characters & emojis
5. All Other Techniques Mentioned in the Lectures Store result in: clean_text_advanced.

## Task 4: Handling Stopwords
1. Load stopwords using NLTK or spaCy.
2. Remove stopwords from clean_text_advanced.
3. Save output as text_no_stopwords.

## Task 5: Handling Repeated Characters & Slang (Optional)
1. Normalize repeated characters:
• soooo good → so good
2. Create a small slang dictionary:
o u → you o gr8 → great
3. Replace slang words.


### PART 3 — Basic Text Preprocessing in NLP

## Task 6: Tokenization
1. Perform word tokenization.
2. Perform sentence tokenization.
3. Display tokens for at least 3 text samples.

## Task 7: Stemming
1. Apply Porter Stemmer or Snowball Stemmer.
2. Compare original words vs stemmed words.

## Task 8: Lemmatization
1. Apply WordNet Lemmatizer or spaCy lemmatisation.
2. Compare stemming vs lemmatization results.

## Task 9: Final NLP Pipeline Creation
Create a single function nip_preprocess(text) that performs: 1. Lowercasing
2. Noise removal
3. Stopword removal
4. Tokenization
5. Lemmatization
Apply this function to the full dataset and store output in final_clean_text.

## Task 10: Observations & Insights
Write short observations:
1. Difference between basic and advanced cleaning
2. Why lemmatization is preferred over stemming
3. Importance of preprocessing in NLP models

## Dataset used : 
1. Fake_info : https://www.kaggle.com/datasets/mahdimashayekhi/fake-news-detection-dataset
## Required Lib : 
1. NTLK
2. PANDAS
3. SCIKIT-LEARN


## To install:
copy folloing code and paste into terminal

! pip install pandas
! pip install nltk
! pip install scikit-learn

## To Execute 
shite + Enter

## If you face certificate issue :
copy content from Certificate_issue and then paste into a cell and execute it

