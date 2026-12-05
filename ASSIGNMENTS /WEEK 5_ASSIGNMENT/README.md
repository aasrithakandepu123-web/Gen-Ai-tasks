# WEEK 5 – Transformer Layers Mathematical Calculation

## Aim

To implement and understand the mathematical calculations involved in the seven major Transformer layers using Python and NumPy. The program takes the input sentence "Pranavi learns AI" and performs tokenization, embedding, positional embedding, self-attention, residual connection, feed-forward network, and normalization.

## Technologies Used

- Python
- NumPy
- Transformer Architecture
- Tokenization
- Word Embedding
- Positional Embedding
- Self Attention Mechanism
- Residual Connection
- Feed Forward Network
- Layer Normalization

## Tools Used

- Python
- Google Colab
- Visual Studio Code
- Jupyter Notebook

## Folder Structure

```text
WEEK5/
├── Transformer_Layers_Calculation.ipynb
└── README.md
```

## Installation Steps

1. Install Python on your system.

2. Open the WEEK5 folder in VS Code or Google Colab.

3. Install the required NumPy library:

```bash
pip install numpy
```

4. Import NumPy into the Python program.

## Execution Steps

1. Open the `Transformer_Layers_Calculation.ipynb` file in Google Colab.
2. Install and import the NumPy library.
3. Define the input sentence: "Pranavi learns AI".
4. **Step 1 – Tokenization:** Split the input sentence into individual tokens and assign token IDs.
5. **Step 2 – Embedding:** Convert the tokens into numerical embedding vectors.
6. **Step 3 – Positional Embedding:** Add positional information to the embedding vectors.
7. **Step 4 – Attention:** Calculate Query, Key, and Value matrices, similarity scores, Softmax attention weights, and attention output.
8. **Step 5 – Residual Connection:** Add the original input matrix to the attention output.
9. **Step 6 – Feed Forward Network (FFN):** Apply weight matrices and activation function to process the residual output.
10. **Step 7 – Normalization:** Apply Layer Normalization using mean, variance, and epsilon value (0.1).
11. Display the final normalized output.
12. Run all the cells in Google Colab to complete the execution.

## Expected Output

The program displays the mathematical calculations and output matrices for all seven Transformer layers.

**Example:**

Input:

```text
Input Sentence:
Pranavi learns AI
```

Output:

```text
STEP 1: Tokenization
Tokens: ['Pranavi', 'learns', 'AI']
Token IDs: [1, 2, 3]

STEP 2: Embedding
Embedding Matrix:
[[1 0]
 [0 1]
 [1 1]]

STEP 3: Positional Embedding
Positional Embedding Matrix:
[[0 0]
 [1 0]
 [0 1]]

Combined Embedding Matrix:
[[1 0]
 [1 1]
 [1 2]]

STEP 4: Attention
Query, Key and Value Matrices
Similarity Scores
Softmax Attention Weights
Attention Output

STEP 5: Residual Connection
Residual Output Matrix

STEP 6: Feed Forward Network
FFN Output Matrix
Final FFN Residual Output

STEP 7: Normalization
Mean
Variance
Normalized Output Matrix
```

## Result

Successfully implemented the mathematical calculations of seven Transformer layers using Python and NumPy. The input sentence "Pranavi learns AI" was processed through tokenization, embedding, positional embedding, self-attention, residual connection, feed-forward network, and layer normalization. The final normalized output was obtained successfully.

