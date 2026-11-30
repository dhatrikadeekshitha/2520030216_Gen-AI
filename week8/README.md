WEEK-8: SCALED DOT-PRODUCT ATTENTION AND MULTI-HEAD ATTENTION USING PYTORCH

OBJECTIVE

To implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch and understand how attention mechanisms identify relationships between input tokens.

REQUIREMENTS

- Python
- PyTorch
- VS Code
- torch library

PROJECT STRUCTURE

week8/
|
|-- main.py
|-- requirements.txt

IMPLEMENTATION

1. Import PyTorch and math libraries.
2. Create the Scaled Dot-Product Attention function using Query (Q), Key (K), and Value (V).
3. Calculate attention scores by multiplying Query with the transpose of Key.
4. Scale the scores using the square root of the key dimension.
5. Apply softmax to calculate attention weights.
6. Multiply attention weights with Value to obtain the attention output.
7. Implement Multi-Head Attention using linear layers for Query, Key, and Value.
8. Split the input into multiple attention heads and combine their outputs.
9. Display attention weights, output values, and tensor shapes.

EXECUTION

Install the required library:

python -m pip install -r requirements.txt

Run the program:

python main.py

OUTPUT

- Scaled Dot-Product Attention scores and weights were calculated.
- Attention output was generated using Query, Key, and Value tensors.
- Multi-Head Attention was implemented using 2 attention heads.
- Input, attention weight, and output tensor shapes were displayed.
- The program successfully executed using PyTorch.

CONCLUSION

Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch. The experiment demonstrated how attention weights identify important relationships between tokens and how multiple attention heads learn different relationships simultaneously.
