# Clinical Timeline Event Extraction using CRF

This project implements a **Conditional Random Field (CRF) based NLP system** to perform sequence labeling and demonstrate how medical events and temporal information can be extracted from text to construct a **clinical timeline**.

## Approach
- Load and preprocess the **CoNLL-2003 NER dataset**
- Convert tokens and entity labels into a sequence labeling format
- Generate **token-level features** (word, lowercase, capitalization, context words)
- Train a **CRF model using sklearn-crfsuite**
- Predict entities for new sentences
- Evaluate extraction performance using **Precision, Recall, F1-score, and Accuracy**

## Example Pipeline
Text
→ Tokenization
→ Feature Extraction
→ CRF Model
→ Entity Detection
→ Timeline Representation


## Technologies
- Python
- NLP
- CRF (sklearn-crfsuite)
- HuggingFace Datasets
- Pandas

## Result
The CRF model achieved approximately **97% accuracy** on the test dataset for entity extraction.