
# EXPERIMENT 11: SAMPLING
## Temperature, Top-K and Top-P

### 1. Aim
To study and compare different language model sampling techniques such as Greedy Decoding, Temperature Sampling, Top-K Sampling and Top-P Sampling, and understand their effect on generated responses.

### 2. Objectives
- Understand how temperature affects text generation.
- Implement Greedy Decoding.
- Study Top-K sampling.
- Study Top-P (Nucleus) sampling.
- Compare generated answers using different sampling settings.
- Evaluate answer correctness and hallucination.
- Visualize sampling performance through a web application.

### 3. Technologies Used
- Python 3.14.0
- PyTorch
- Hugging Face Transformers
- Qwen2.5-0.5B-Instruct
- NumPy
- Pandas
- Matplotlib
- FastAPI
- Uvicorn
- HTML, CSS and JavaScript

### 4. Project Structure

```text
exp11_sampling/
│
├── .venv/
├── static/
│   └── index.html
│
├── results/
│
├── app.py
├── evalkit.py
├── golden.json
├── requirements.txt
├── sweep.py
├── review.py
├── sweep_raw.csv
├── sweep_summary.csv
├── pass_rate.png
└── README.md
```

### 5. Sampling Techniques

#### A. Greedy Decoding
Greedy decoding selects the token with the highest probability at every generation step.

#### B. Temperature Sampling
Temperature controls the randomness of generated text.

- Low temperature produces more predictable responses.
- High temperature produces more diverse responses.

#### C. Top-K Sampling
Top-K sampling selects the next token from the K most probable tokens.

#### D. Top-P Sampling
Top-P sampling selects tokens from the smallest group whose cumulative probability reaches the specified threshold.

### 6. Model Used

Model: Qwen/Qwen2.5-0.5B-Instruct

The model is downloaded from Hugging Face and loaded using the Transformers library.

### 7. Environment Setup

Create a virtual environment:

```powershell
py -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

### 8. Execution Steps

#### Step 1: Run the sampling experiment

```powershell
python sweep.py --quick
```

#### Step 2: Review experiment results

```powershell
python review.py
```

#### Step 3: Start the web application

```powershell
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

#### Step 4: Open the application

Visit:

http://127.0.0.1:8000

### 9. Experimental Results

Quick experiment results:

| Sampling Method | Correct | Hallucination |
|---|---:|---:|
| Greedy | 5 | 0 |
| Temperature 0.3 | 9 | 1 |
| Temperature 1.2 | 6 | 4 |
| Temperature 1.2 + Top-K 10 | 7 | 3 |
| Temperature 1.2 + Top-P 0.9 | 7 | 3 |

Reviewer agreement: 100% (45 answers).

### 10. Output Files

- `sweep_raw.csv`: Stores individual generated responses and labels.
- `sweep_summary.csv`: Stores the summarized evaluation results.
- `pass_rate.png`: Visualizes the pass rate of different sampling configurations.

### 11. Conclusion

The experiment demonstrates how different sampling techniques influence language model text generation.

Greedy decoding produces deterministic outputs, while temperature sampling controls randomness. Top-K and Top-P restrict the selection of possible next tokens.

In the quick evaluation, Temperature 0.3 achieved the highest number of correct responses among the sampling configurations tested, while Greedy decoding produced no hallucinations in the five tested questions.

Thus, sampling parameters play an important role in controlling the quality, diversity and reliability of generated text.
