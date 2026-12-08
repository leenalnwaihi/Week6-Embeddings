# Week 6 — Day 4: Embedding Model Comparison

## Objective

Compare two embedding models and a keyword search baseline to evaluate document retrieval performance.

## Implementation

- Used 2,225 news articles and 30 evaluation queries.
- Generated embeddings using MiniLM-L6-v2 and MiniLM-L12-v2.
- Stored embeddings in separate ChromaDB collections.
- Retrieved documents using cosine distance.
- Evaluated performance using Recall@1 and Recall@3.

## Results

| Search Method | Recall@1 | Recall@3 |
|---|---:|---:|
| TF-IDF | 70.00% | 96.67% |
| MiniLM-L6-v2 | 63.33% | 96.67% |
| MiniLM-L12-v2 | 73.33% | 100.00% |

## Conclusion

MiniLM-L12-v2 achieved the best retrieval performance. All 30 target documents were retrieved within the top two results.

The evaluation is limited to 30 queries.

## Tools

Python, Sentence Transformers, ChromaDB, Scikit-learn, Pandas, and NumPy.

## References

- [Sentence Transformers](https://sbert.net/)
- [ChromaDB](https://docs.trychroma.com/)
- [Scikit-learn](https://scikit-learn.org/)
