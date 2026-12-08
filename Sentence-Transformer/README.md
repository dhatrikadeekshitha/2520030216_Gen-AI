# Sentence Embeddings Using Sentence Transformers

## Objective

To generate sentence embeddings using a pre-trained Sentence Transformer model and understand how sentences are converted into numerical vector representations for capturing their semantic meaning.

## Requirements

- Python
- Sentence Transformers
- PyTorch
- NumPy
- Jupyter Notebook
- Internet Connection

## Project Structure

```text
Sentence-Transformer/
│
└── Sentence_Transformer.ipynb
```

## Implementation

1. Imported the SentenceTransformer class from the Sentence Transformers library.
2. Loaded the pre-trained embedding model `all-MiniLM-L6-v2`.
3. Created five sample sentences related to machine learning, deep learning, artificial intelligence, Python, and computer science.
4. Generated sentence embeddings using the loaded pre-trained model.
5. Calculated the embedding dimensions for all sentences.
6. Displayed the total number of sentences.
7. Printed the complete numerical embedding for each sentence.
8. Extracted and displayed the first five values of each embedding.
9. Observed how sentences are represented as numerical vectors using the Sentence Transformer model.

## Execution

Install the required libraries:

```bash
pip install sentence-transformers
```

Run the Jupyter Notebook:

```bash
jupyter notebook Sentence_Transformer.ipynb
```

Execute all the cells to generate and display sentence embeddings.

## Output

### Sentence Embedding Generation

- Pre-trained Model: all-MiniLM-L6-v2
- Number of Sentences: 5
- Embedding Dimensions: 384
- Sentence embeddings were generated successfully.
- Numerical vector representations were displayed for all five sentences.

### Displayed Results

- Total number of input sentences.
- Embedding dimensions of the generated vectors.
- Complete numerical embedding for each sentence.
- First five embedding values of each sentence.
- Sentence representations in numerical vector format.

## Conclusion

Successfully implemented sentence embedding generation using the Sentence Transformers library and the pre-trained `all-MiniLM-L6-v2` model. The experiment demonstrated how natural language sentences can be converted into 384-dimensional numerical vectors that capture semantic information and can be used in applications such as semantic search, text similarity, and document retrieval.
