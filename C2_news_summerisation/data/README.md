 Task C2 (BBC News XSum)

Per repository guidelines (files > 50 MB and raw datasets are excluded from Git), the BBC News XSum corpus is not committed directly to this folder. Follow the instructions below to fetch and verify the dataset locally or in Google Colab before running C2_notebook.ipynb.

Dataset Details

Name: XSum (BBC News Extreme Summarisation)

Source: Hugging Face Hub — GEM/xsum / EdinburghNLP/xsum

Size: 204,045 raw training pairs (15,000 sampled), 11,332 validation pairs (1,000 sampled), 11,334 test pairs (1,000 sampled) (~333 MB Parquet)

Automatic Download via Python / Google Colab (Recommended)

Install the Hugging Face datasets library:

pip install datasets

Load the XSum splits directly in Python (already included in Cell 2 of C2_notebook.ipynb):

from datasets import load_dataset ds = load_dataset("GEM/xsum")
