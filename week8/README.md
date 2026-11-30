# Week-8: Scaled Dot-Product Attention and Multi-Head Attention Using PyTorch

## Objective

To implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch and understand how attention mechanisms identify relationships between input tokens.

## Requirements

- Python
- PyTorch
- VS Code
- Internet Connection

## Project Structure

```text
week8/
│
├── main.py
└── requirements.txt
```

## Implementation

1. Imported the required libraries: PyTorch, math, and torch.nn.
2. Created the Scaled Dot-Product Attention function using Query (Q), Key (K), and Value (V).
3. Calculated attention scores by multiplying Query with the transpose of Key.
4. Scaled the scores using the square root of the key dimension.
5. Applied causal masking if required.
6. Applied softmax to calculate attention weights.
7. Multiplied attention weights with Value to obtain the attention output.
8. Implemented Multi-Head Attention using linear layers for Query, Key, and Value.
9. Split the input into multiple attention heads.
10. Combined all attention heads and applied the final linear projection.
11. Displayed attention weights, output values, and tensor shapes.

## Execution

Install the required library:

```bash
python -m pip install -r requirements.txt
```

Run the program:

```bash
python main.py
```

## Output

### Scaled Dot-Product Attention

- Query Shape: torch.Size([1, 3, 4])
- Key Shape: torch.Size([1, 3, 4])
- Value Shape: torch.Size([1, 3, 4])
- Attention weights were calculated and displayed.
- Attention output was generated.
- Output Shape: torch.Size([1, 3, 4])

### Multi-Head Attention

- Input Shape: torch.Size([1, 3, 8])
- Number of Heads: 2
- Attention Weights Shape: torch.Size([1, 2, 3, 3])
- Multi-Head Attention output was generated.
- Output Shape: torch.Size([1, 3, 8])

## Conclusion

Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch. The experiment demonstrated how attention weights identify important relationships between tokens and how multiple attention heads learn different relationships simultaneously.
