
## **README.md — Week 7**

&#x20;Copy

Copy the complete text below and save it as `README.md`.

\# Week 7: Next Token Prediction Using DistilGPT-2\
\
\## Aim\
To understand how a pretrained language model predicts the next token in a text sequence and displays the most likely tokens with their probabilities.\
\
\## Tools and Libraries\
\- Google Colab\
\- Python\
\- PyTorch\
\- Hugging Face Transformers\
\- DistilGPT-2 pretrained language model\
\
\## Description\
This notebook loads the pretrained \`distilgpt2\` model and its tokenizer. Given a text prompt, the model calculates scores for possible next tokens, converts the scores into probabilities using softmax, and displays the top predictions.\
\
\## Procedure\
1\. Open Google Colab and create a new notebook.\
2\. Install the required libraries using \`!pip -q install transformers torch\`.\
3\. Import PyTorch and the Hugging Face Transformers classes.\
4\. Load the \`distilgpt2\` tokenizer and model.\
5\. Enter a text prompt.\
6\. Calculate the next-token probabilities.\
7\. Display the top-k predicted tokens and their probabilities.\
8\. Try different prompts and compare the results.\
\
\## Example\
\`\`\`python\
inspect_next_tokens("The capital of France is", top_k=10)\
\`\`\`\
\
The output displays the prompt and a table containing each predicted token, token ID, raw logit, and probability.\
\
\## Key Concepts\
\- \*\*Tokenizer:\*\* Converts text into token IDs that the model can process.\
\- \*\*Logits:\*\* Raw scores assigned to possible next tokens by the model.\
\- \*\*Softmax:\*\* Converts logits into probabilities that sum to approximately 1.\
\- \*\*Top-k prediction:\*\* Displays the k tokens with the highest predicted probabilities.\
\- \*\*DistilGPT-2:\*\* A smaller, pretrained causal language model.\
\
\## Expected Result\
The notebook displays the most likely next tokens for each input prompt, along with their token IDs, raw logits, and probability percentages. Predictions vary depending on the prompt and model output.\
\
\## Conclusion\
The experiment demonstrates next-token prediction using a pretrained language model. It shows how tokenization, logits, and softmax probabilities are used to rank possible continuations of a text prompt.\
\
\## Notes\
\- Run the notebook cells in order.\
\- The first model load requires an internet connection to download model files.\
\- Model predictions are probabilistic and may not always be factually correct.
