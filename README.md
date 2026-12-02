# NLP Lab 12 – BERT Attention

This lab uses `bert-base-uncased` to explore Transformer layers and attention heads. The notebook counts the heads across all layers and extracts the attention matrix from the third layer and second head.

## Results

- 12 Transformer layers
- 12 attention heads per layer
- 144 attention heads in total
- An 11 × 11 attention matrix for the sentence “Transformers use self-attention to understand language.”

Each row shows how much attention one token gives to the tokens in the columns. For example, `self` gives `attention` a weight of about 0.0811 in the selected head.

## How to run

Open the `.ipynb` file in Jupyter Notebook or Google Colab and run the cells in order.
