# Semantic Search Using Sentence Transformers and ChromaDB

## Project Overview
This project implements a semantic search system that retrieves news articles based on the meaning of a user's query rather than exact keyword matching.

## Dataset
- The dataset contains 2,225 news articles.
- It includes two columns: `Text` and `Label`.
- The `Text` column contains the article content.
- The `Label` column represents the article category.

## Tools and Technologies
- **Python:** Main programming language.
- **Sentence Transformers:** Used to convert articles and queries into embeddings.
- **all-MiniLM-L6-v2:** Pre-trained model used to generate 384-dimensional embeddings.
- **ChromaDB:** Used to store embeddings and perform similarity search.
- **Pandas and NumPy:** Used for data handling and processing.

## Project Workflow

1. **Data Preparation:** Loaded the dataset and prepared the article texts, IDs, and metadata.
2. **Embedding Generation:** Used Sentence Transformers to convert all 2,225 articles into numerical vectors (embeddings).
3. **Vector Database:** Stored the embeddings, original documents, IDs, and metadata in ChromaDB.
4. **Semantic Search:** Converted user queries into embeddings and retrieved the Top 3 most similar articles.
5. **Evaluation:** Tested the system using 30 questions linked to relevant articles.
6. **Error Analysis:** Examined incorrect results to understand why the system failed to retrieve some articles.

## Evaluation Results

| Metric | Result |
|---|---:|
| Total Questions | 30 |
| Recall@1 | 63.33% |
| Recall@3 | 96.67% |

The system retrieved the correct article within the Top 3 results for 29 out of 30 questions.

## Conclusion
The project demonstrates how semantic search can retrieve relevant news articles based on meaning. The evaluation showed strong Top 3 retrieval performance, while some queries still need better ranking or more specific wording.

## How to Run
1. Install the required libraries.
2. Load the dataset.
3. Run the notebook cells in order.
4. Generate embeddings and store them in ChromaDB.
5. Run semantic search and evaluation.


