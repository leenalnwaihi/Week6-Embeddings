# Text Representation Methods Comparison

## Project Overview
This project explores and compares five text representation methods using Python:

1. Bag of Words (BoW)
2. TF-IDF
3. Word2Vec
4. GloVe
5. FastText

The goal is to understand how each method converts text into numerical vectors and compare how it represents and measures the similarity between sentences.

## Dataset
I used a small dataset containing 12 English sentences covering different topics, such as:
- Artificial Intelligence and Machine Learning
- Education
- Sports
- Weather
- Programming
- Food
- Cars

The same dataset was used across the experiments to keep the comparison consistent.

## What I Did in the Notebook

### 1. Bag of Words (BoW)
- Created a vocabulary from the sentences.
- Converted sentences into numerical vectors using word counts.
- Generated a similarity matrix.
- Compared selected sentence pairs.

### 2. TF-IDF
- Converted sentences into TF-IDF vectors.
- Calculated word importance using Term Frequency and Inverse Document Frequency.
- Measured sentence similarity.
- Conducted an additional experiment using preprocessing techniques such as lowercasing, stop-word removal, and lemmatization.

### 3. Word2Vec
- Tokenized the sentences.
- Trained a Word2Vec model using the Skip-gram architecture.
- Extracted word vectors.
- Explored similar words.
- Created sentence vectors by averaging word vectors.
- Calculated sentence similarity.

### 4. GloVe
- Built a vocabulary.
- Created a Co-occurrence Matrix.
- Trained a simplified educational GloVe implementation.
- Extracted word vectors.
- Created sentence vectors using average word embeddings.
- Calculated sentence similarity.

### 5. FastText
- Trained a FastText model.
- Explored word vectors and similar words.
- Examined the use of character n-grams.
- Created sentence vectors by averaging word vectors.
- Calculated sentence similarity.

## Similarity Measurement
I used **Cosine Similarity** to compare the numerical sentence vectors.

For each method, I compared the same selected sentence pairs and displayed the results in a table containing:
- Sentence 1
- Sentence 2
- Actual Relation
- Similarity Score

## Tools and Libraries
- Python
- NumPy
- Pandas
- Scikit-learn
- Gensim
- spaCy
- Jupyter Notebook / Google Colab

## Conclusion
This project helped me understand the differences between count-based methods and word embedding methods.

BoW and TF-IDF focus on word occurrence and importance, while Word2Vec, GloVe, and FastText learn word representations using different approaches.

The experiments showed that each method has different strengths and limitations when comparing sentences.

**Note:** The dataset contains only 12 sentences, so the results are educational and should not be considered a reliable evaluation of real-world semantic understanding.
