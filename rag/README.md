# Course Material RAG Lab

## Project Overview

The Course Material RAG Lab demonstrates how Retrieval-Augmented Generation (RAG) works using course documents.

The project retrieves relevant information from documents and uses the retrieved content to provide answers to user questions.

It compares different information retrieval techniques, stores document chunks in MongoDB, creates a Chroma vector database, evaluates retrieval performance, and provides a REST API using FastAPI.

## Technologies Used

- Python 3.14
- Sentence Transformers
- TF-IDF
- BM25
- MongoDB
- ChromaDB
- FastAPI
- Uvicorn
- Scikit-learn
- PyTorch

## Project Structure

```text
course_rag_lab/
│
├── data/
│   ├── transformers.txt
│   ├── rag_basics.txt
│   └── information_retrieval.txt
│
├── main.py
├── requirements.txt
├── README.md
└── chroma_db/
```

## Requirements

- Python 3.10 or above
- Visual Studio Code
- Ubuntu / Linux environment
- MongoDB
- Internet connection for downloading the embedding model

## Installation and Setup

### Step 1: Open the project

Open the `course_rag_lab` folder in Visual Studio Code.

### Step 2: Create a virtual environment

```bash
python3 -m venv .venv
```

### Step 3: Activate the virtual environment

```bash
source .venv/bin/activate
```

### Step 4: Upgrade pip

```bash
python -m pip install --upgrade pip
```

### Step 5: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run the project

```bash
python main.py
```

## Experiments Performed

### Experiment 1: Compare Sentence Transformers, TF-IDF and BM25

- Enter a query related to course material.
- Retrieve relevant documents using three retrieval techniques.
- Compare the relevance scores.
- Identify the best-matching document.

### Experiment 2: Document Ingestion Pipeline and MongoDB Storage

- Load course documents from the data folder.
- Clean and split documents into smaller chunks.
- Store the document chunks in MongoDB.
- Verify the stored records.

MongoDB database: `course_rag_lab`

Collection: `course_chunks`

### Experiment 3: Chroma Indexing – HNSW Recall and Latency

- Create a Chroma vector database.
- Generate document embeddings.
- Perform similarity search.
- Measure retrieval recall and latency.

### Experiment 4: Evaluate Hit Rate@K and MRR

- Test different document chunk sizes.
- Compare different values of K.
- Calculate Hit Rate@K.
- Calculate Mean Reciprocal Rank (MRR).
- Analyze retrieval performance.

### Experiment 5: Start RAG API with Citations

- Start the FastAPI application.
- Retrieve relevant course documents.
- Generate an answer using retrieved content.
- Return citations with the answer.

## MongoDB Configuration

The application uses the default MongoDB connection:

```text
mongodb://localhost:27017/
```

Make sure MongoDB is running before executing Experiment 2.

To check MongoDB:

```bash
sudo systemctl status mongod
```

To start MongoDB:

```bash
sudo systemctl start mongod
```

To verify stored chunks:

```bash
mongosh
```

```javascript
use course_rag_lab
db.course_chunks.countDocuments()
db.course_chunks.find()
```

## Running the RAG API

Run the application:

```bash
python main.py
```

Select option `5` to start the RAG API.

Open the following URL in your browser:

```text
http://127.0.0.1:8000/docs
```

### API Endpoint

**POST** `/ask`

Example request:

```json
{
  "question": "What is retrieval augmented generation?",
  "k": 3
}
```

The API returns:
- Question
- Answer
- Retrieved document citations

### Example API Response

```json
{
  "question": "What is retrieval augmented generation?",
  "answer": "Retrieved course material...",
  "citations": [
    "rag_basics.txt",
    "information_retrieval.txt",
    "transformers.txt"
  ]
}
```

*The actual answer and citation format depend on the retrieved documents.*

## Optional Ollama Integration

The project can optionally use Ollama with the `llama3.2` model to generate answers.

If Ollama is unavailable, the application returns the retrieved course material instead. This fallback allows the API to work without a local language model.

## Results

The project demonstrates:

1. Comparison of Sentence Transformers, TF-IDF and BM25.
2. Successful document chunking and MongoDB storage.
3. Chroma vector indexing and retrieval performance analysis.
4. Evaluation using Hit Rate@K and MRR.
5. Successful RAG API execution with HTTP 200 response and citations.

## Conclusion

The Course Material RAG Lab demonstrates the complete workflow of a Retrieval-Augmented Generation system. It covers document ingestion, preprocessing, chunking, embedding generation, vector indexing, information retrieval, performance evaluation, and API development.

The system retrieves relevant course information and provides answers with document citations, helping users understand how RAG can be applied to educational materials.
