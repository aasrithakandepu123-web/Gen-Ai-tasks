# WEEK 5 Mathematical Calculation of the 7 Transformer Layers


## Project Overview
This project demonstrates how a Transformer processes a sentence through seven stages using Python and NumPy in Google Colab.

**Input Sentence:** `Students play cricket`

## Objectives
- Understand the seven Transformer layers.
- Perform mathematical calculations at each stage.
- Implement attention, residual connections, FFN, and normalization using Python.
- Display the numerical output of each layer.

## Seven Layers Implemented

1. **Tokenization:** Converts words into token IDs.
2. **Embedding:** Converts token IDs into numerical vectors.
3. **Positional Embedding:** Adds position information to token embeddings.
4. **Attention:** Calculates attention scores, softmax weights, and contextualized vectors.
5. **Residual Connection:** Adds the original input to the attention output.
6. **Feed-Forward Network (FFN):** Applies linear transformations and ReLU activation.
7. **Normalization:** Normalizes each token's feature values using Layer Normalization.

## Technologies Used
- Python
- NumPy
- Google Colab

## Input Example
```text
Students play cricket
```

Illustrative token IDs:

| Token | ID |
|---|---:|
| Students | 110 |
| play | 220 |
| cricket | 330 |

## Mathematical Formulas

**Positional Embedding**
```text
X = E + P
```

**Attention**
```text
S = QKᵀ / √dk
A = Softmax(S)
Z = AV
```

**Residual Connection**
```text
R = X + Z
```

**Feed-Forward Network**
```text
FFN(x) = ReLU(xW1 + b1)W2 + b2
```

**Layer Normalization**
```text
LN(x) = (x - mean) / √(variance + epsilon)
```

## How to Run
1. Open [Google Colab](https://colab.research.google.com/).
2. Create a new notebook.
3. Copy the Python implementation into a code cell.
4. Click the Run button.
5. Observe the output for all seven layers.

## Expected Output
The program prints:
- Token IDs
- Embedding and positional embedding matrices
- Attention score matrix and attention weights
- Attention output
- Residual connection output
- FFN output
- Normalized vectors

## Important Note
This is an educational demonstration using manually selected vectors and simplified weight matrices. It does not represent the actual output of a pretrained Transformer model.

## Conclusion
This project provides a step-by-step mathematical understanding of how text representations are transformed through seven important stages of a simplified Transformer architecture.
