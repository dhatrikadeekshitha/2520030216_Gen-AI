# TF-IDF (Term Frequency–Inverse Document Frequency) Using Python

## Objective

To implement TF-IDF (Term Frequency–Inverse Document Frequency) using Python and Scikit-learn to convert text documents into numerical vectors and understand the importance of words in a collection of documents.

## Requirements

- Python
- NumPy
- Scikit-learn
- Jupyter Notebook
- Internet Connection

## Project Structure

```text
TF-IDF/
│
└── TF_IDF.ipynb
```

## Implementation

1. Imported the TfidfVectorizer class from Scikit-learn.
2. Created five sample documents related to machine learning, artificial intelligence, deep learning, and neural networks.
3. Initialized the TF-IDF vectorizer.
4. Converted the text documents into numerical TF-IDF vectors.
5. Generated the vocabulary from the given documents.
6. Calculated TF-IDF scores for the words in each document.
7. Displayed the complete vocabulary.
8. Displayed the TF-IDF matrix.
9. Extracted and displayed individual document vectors.
10. Observed how TF-IDF assigns importance to words based on their frequency and distribution across documents.

## Execution

Install the required libraries:

```bash
pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu
```

Run the Jupyter Notebook:

```bash
jupyter notebook TF_IDF.ipynb
```

Execute all the cells to generate the vocabulary, TF-IDF matrix, and document vectors.

## Output

### TF-IDF Vectorization

- Number of Documents: 5
- Text Vectorization: TF-IDF
- Vectorizer: TfidfVectorizer
- Vocabulary was generated successfully.
- TF-IDF scores were calculated for all documents.
- Numerical document vectors were generated successfully.

### Displayed Results

- Complete vocabulary of the sample documents.
- TF-IDF matrix containing word importance scores.
- Individual numerical vector for each document.
- Words appearing more frequently across documents receive different importance scores based on their distribution.

## Conclusion

Successfully implemented TF-IDF vectorization using Python and Scikit-learn. The experiment demonstrated how text documents can be converted into numerical vectors and how TF-IDF identifies the importance of words based on their frequency within individual documents and across the entire document collection.
