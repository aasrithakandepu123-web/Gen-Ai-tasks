WEEK 1 – Tokenization: BPE and WordPiece
Aim
To implement Byte Pair Encoding (BPE) tokenization using Python. The program calculates adjacent character pair frequencies, identifies the most frequent pair, and merges the selected pairs iteratively to generate final tokens.

Technologies Used
Python
Byte Pair Encoding (BPE)
Tokenization
Tools Used
Python
Google Colab
Visual Studio Code
Jupyter Notebook
Folder Structure
WEEK9/
├── Tokenization_BPE_and_WordPiece.ipynb
└── README.md
Installation Steps
Install Python on your system.

Open the WEEK9 folder in VS Code or Google Colab.

Install Jupyter Notebook if required:

pip install notebook
No additional external libraries are required for this program.
Execution Steps
Open the Tokenization_BPE_and_WordPiece.ipynb file.
Define input words with their frequencies.
Convert each word into character-level tokens.
Calculate the frequencies of adjacent character pairs.
Identify the most frequently occurring pair.
Merge the selected pair into a single token.
Repeat the merging process for the specified iterations.
Display the updated tokens and final tokenization.
Expected Output
The program displays pair frequencies, selected pairs, merging iterations, updated tokens, and final tokenization.

Example:

Input:

Low: 5
Lower: 2
Newest: 3
Wildest: 4
Output:

Iteration 1
Pair Frequencies: ...
Selected Pair: ...
Frequency: ...

Updated Tokens:
Low : ...
Lower : ...
Newest : ...
Wildest : ...

Final Tokenization:
Low : ...
Lower : ...
Newest : ...
Wildest : ...
Result
Successfully implemented Byte Pair Encoding (BPE) tokenization using Python by calculating character pair frequencies and merging the most frequent pairs iteratively to generate final tokens.
