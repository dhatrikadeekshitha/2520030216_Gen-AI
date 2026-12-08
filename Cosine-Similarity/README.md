# Cosine Similarity for Document Search and Retrieval Using Python

## Objective

To implement Cosine Similarity using Python and Scikit-learn to measure the similarity between a user query and a collection of documents and identify the most relevant document.

## Requirements

- Python
- NumPy
- Scikit-learn
- Jupyter Notebook
- Internet Connection

## Project Structure

```text
Cosine-Similarity/
│
└── Cosine_Similarity.ipynb
```

## Implementation

1. Imported TfidfVectorizer and cosine_similarity from Scikit-learn.
2. Created five sample documents related to Python, Java, machine learning, deep learning, and artificial intelligence.
3. Accepted a search query from the user.
4. Initialized the TF-IDF vectorizer.
5. Converted the sample documents into numerical TF-IDF vectors.
6. Converted the user query into a TF-IDF vector.
7. Calculated cosine similarity between the query vector and document vectors.
8. Displayed the similarity scores for all five documents.
9. Identified the document with the highest similarity score.
10. Displayed the most relevant document based on the user's search query.

## Execution

Install the required libraries:

```bash
pip install numpy scikit-learn
```

Run the Jupyter Notebook:

```bash
jupyter notebook Cosine_Similarity.ipynb
```

Execute the cell and enter a search query when prompted.

## Output

### Cosine Similarity Calculation

- Number of Documents: 5
- Text Vectorization: TF-IDF
- Similarity Measurement: Cosine Similarity
- User Search Query was accepted successfully.
- Document vectors were generated.
- Query vector was generated.
- Similarity scores were calculated for all five documents.

### Displayed Results

- Document Similarity Scores for all five documents.
- Individual similarity score for each document.
- Most Relevant Document based on the user's query.
- Higher cosine similarity scores indicate greater similarity between the query and the document.

## Conclusion

Successfully implemented Cosine Similarity using Python and Scikit-learn. The experiment demonstrated how TF-IDF converts documents and search queries into numerical vectors and how cosine similarity measures their similarity. The system successfully identifies and displays the most relevant document based on the user's search query.
