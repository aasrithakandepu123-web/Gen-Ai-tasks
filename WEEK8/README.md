# WEEK 8 – Generative AI Programming Practical

## Implement Scaled Dot-Product Attention and Multi-Head Attention from Scratch Using PyTorch

## 1. Aim
To implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch.

## 2. Technologies Used
- Python
- PyTorch
- Google Colab

## 3. Project Description
This practical demonstrates how attention mechanisms work in Generative AI and Transformer models. Scaled Dot-Product Attention calculates attention weights using Query, Key, and Value tensors. Multi-Head Attention processes information through multiple attention heads and combines their outputs.

## 4. Project Structure
```text
Week8/
├── main.py
├── requirements.txt
└── README.md
```

## 5. Requirements
- Python 3.x
- PyTorch
- Google Colab or Visual Studio Code

## 6. Installation
Install the required PyTorch library using:

```bash
pip install torch
```

The `requirements.txt` file contains:

```text
torch
```

## 7. How to Run

### Using Google Colab
1. Open [Google Colab](https://colab.research.google.com/).
2. Create a new notebook.
3. Install PyTorch if required:

   ```python
   !pip install torch
   ```

4. Copy the Python program into a code cell.
5. Click the Run button.
6. Observe the attention weights, attention outputs, and tensor shapes.

### Using VS Code
1. Create a folder named `Week8`.
2. Save the program as `main.py`.
3. Create a `requirements.txt` file containing `torch`.
4. Open the terminal in the project folder.
5. Install the dependency:

   ```bash
   pip install -r requirements.txt
   ```

6. Run the program:

   ```bash
   python main.py
   ```

## 8. Implementation Details

### Scaled Dot-Product Attention
- Calculates the product of Query and transposed Key tensors.
- Scales the scores by the square root of the key dimension.
- Applies an optional causal mask.
- Uses softmax to calculate attention weights.
- Multiplies the attention weights by the Value tensor to produce the output.

### Multi-Head Attention
- Generates Query, Key, and Value using linear layers.
- Splits the tensors into multiple attention heads.
- Applies Scaled Dot-Product Attention to each head.
- Combines the attention heads.
- Applies a final linear projection to generate the output.

## 9. Expected Output
The program displays:
- Query, Key, and Value tensor shapes.
- Scaled Dot-Product Attention weights.
- Scaled Dot-Product Attention output.
- Number of attention heads.
- Multi-Head Attention weights shape.
- Multi-Head Attention output and its shape.

Expected tensor shapes:

```text
Query Shape: torch.Size([1, 3, 4])
Key Shape: torch.Size([1, 3, 4])
Value Shape: torch.Size([1, 3, 4])
Output Shape: torch.Size([1, 3, 4])

Input Shape: torch.Size([1, 3, 8])
Number of Heads: 2
Attention Weights Shape: torch.Size([1, 2, 3, 3])
Output Shape: torch.Size([1, 3, 8])
```

The numerical values may change between executions because random tensors and randomly initialized model parameters are used.

## 10. Applications
- Transformer neural networks
- Large Language Models (LLMs)
- Text generation
- Natural Language Processing (NLP)
- Machine translation and text understanding

## 11. Conclusion
Scaled Dot-Product Attention and Multi-Head Attention were implemented using PyTorch. The practical demonstrates how attention weights are calculated and how multiple attention heads process and combine information, forming an important component of Transformer-based Generative AI models.

