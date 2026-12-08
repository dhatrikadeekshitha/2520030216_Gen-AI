# Week-10: BERT vs GPT-2 vs FLAN-T5 – Transformer Comparison

## Objective

To compare three different transformer architectures (BERT, GPT-2, and FLAN-T5) by performing text prediction, sentence continuation, and summarization tasks and understanding their different capabilities.

## Requirements

- Python
- PyTorch
- Transformers
- Matplotlib
- Seaborn
- Jupyter Notebook
- Internet Connection

## Project Structure

```text
week10/
│
└── Week10.ipynb
```

## Implementation

1. Imported the required libraries: PyTorch, Transformers, Matplotlib, and Seaborn.
2. Loaded three pre-trained transformer models: BERT, GPT-2, and FLAN-T5.
3. Configured BERT as an encoder-only model using the fill-mask pipeline.
4. Configured GPT-2 as a decoder-only model using the text-generation pipeline.
5. Loaded FLAN-T5 as an encoder-decoder model using its tokenizer and sequence-to-sequence language model.
6. Implemented a text generation function for FLAN-T5.
7. Performed attention visualization using BERT and GPT-2.
8. Extracted and displayed attention weights using heatmaps.
9. Performed missing-word prediction using all three models.
10. Compared sentence continuation capabilities of BERT, GPT-2, and FLAN-T5.
11. Performed summarization using the three transformer models.
12. Displayed the generated outputs and compared the capabilities of different transformer architectures.

## Execution

Install the required libraries:

```bash
pip install torch transformers matplotlib seaborn
```

Run the Jupyter Notebook:

```bash
jupyter notebook Week10.ipynb
```

Execute all the cells to load the models and perform the comparison tasks.

## Output

### Attention Visualization

- BERT Model: bert-base-uncased
- GPT-2 Model: gpt2
- Number of Attention Layers: 12
- Selected Attention Head: 0
- BERT Attention Tensor Shape: (12, 12, 12)
- GPT-2 Attention Tensor Shape: (12, 10, 10)
- Attention weights were extracted successfully.
- BERT and GPT-2 attention heatmaps were displayed.

### Model Comparison

**1. Fill in the Missing Word**

- BERT predicted the top five missing-word candidates.
- GPT-2 generated the continuation of the incomplete sentence.
- FLAN-T5 generated a missing-word prediction.
- BERT's top prediction was "exam".
- FLAN-T5 generated "student".

**2. Continue the Sentence**

- BERT displayed its contextual representation capability and explained that it is not designed for open-ended text generation.
- GPT-2 generated a continuation of the given sentence.
- FLAN-T5 generated a sentence continuation.

**3. Summarization**

- BERT displayed that standard BERT is not designed as a text summarization generator.
- GPT-2 generated a summary-style text continuation.
- FLAN-T5 generated a summary response.

### Model Architecture Comparison

- BERT: Encoder-only architecture.
- GPT-2: Decoder-only architecture.
- FLAN-T5: Encoder-decoder architecture.

## Conclusion

Successfully implemented and compared three transformer models: BERT, GPT-2, and FLAN-T5. The experiment demonstrated their different architectures and capabilities in missing-word prediction, sentence continuation, and summarization. It also helped understand the differences between encoder-only, decoder-only, and encoder-decoder transformer models.
