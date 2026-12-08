# Week-9: BERT vs GPT-2 – Real Attention Visualization

## Objective

To visualize and compare the real attention mechanisms of BERT and GPT-2 using PyTorch and understand how both models identify relationships between input tokens.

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
week9/
│
└── Week9.ipynb
```

## Implementation

1. Imported the required libraries: PyTorch, Matplotlib, Seaborn, and Transformers.
2. Defined the pre-trained BERT and GPT-2 model names.
3. Loaded the respective tokenizers and models using Hugging Face Transformers.
4. Configured eager attention implementation to retrieve attention matrices.
5. Set the attention layer index and attention head index.
6. Tokenized the input sentence using the respective tokenizers.
7. Extracted actual attention weights from both models.
8. Converted input token IDs into readable tokens.
9. Selected the required attention head from the final transformer layer.
10. Visualized BERT attention weights using a heatmap.
11. Visualized GPT-2 attention weights using a heatmap.
12. Compared the attention patterns of both models and displayed classroom observations.

## Execution

Install the required libraries:

```bash
pip install torch transformers matplotlib seaborn
```

Run the Jupyter Notebook:

```bash
jupyter notebook Week9.ipynb
```

Execute all the cells and enter a sentence when prompted.

## Output

### BERT Attention Visualization

- Model: bert-base-uncased
- Number of Attention Layers: 12
- Selected Attention Head: 0
- Attention Tensor Shape: (12, 7, 7)
- BERT tokens were extracted successfully.
- Actual attention weights were calculated and displayed using a heatmap.

### GPT-2 Attention Visualization

- Model: gpt2
- Number of Attention Layers: 12
- Selected Attention Head: 0
- Attention Tensor Shape: (12, 5, 5)
- GPT-2 tokens were extracted successfully.
- Actual attention weights were calculated and displayed using a heatmap.

### Classroom Observations

1. BERT can attend to tokens on both sides of a given token.
2. GPT-2 can attend only to previous tokens and itself.
3. Each attention row contains weights that sum to 1.
4. Different attention heads can learn different patterns.

## Conclusion

Successfully visualized and compared the real attention mechanisms of BERT and GPT-2 using PyTorch and Hugging Face Transformers. The experiment demonstrated how BERT uses bidirectional attention, while GPT-2 uses causal attention to process previous tokens. The heatmaps helped understand how attention weights identify relationships between input tokens.
