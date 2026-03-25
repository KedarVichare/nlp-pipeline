# NLP Pipeline - 20 Newsgroups

Complete NLP pipeline performing text preprocessing, TF-IDF extraction, keyword extraction, and Named Entity Recognition (NER) on the 20 Newsgroups dataset.

## Setup

```bash
pip install scikit-learn numpy pandas nltk spacy
python -m spacy download en_core_web_sm
```

## Run

```bash
jupyter notebook Vichare_HW2.ipynb
```

## Pipeline Stages

1. **Data Loading**: Fetch 20 Newsgroups dataset (comp.graphics, sci.space, rec.sport.baseball categories)
2. **Text Preprocessing**: Remove stopwords, tokenization, lowercasing
3. **TF-IDF**: Create TF-IDF matrix, extract top keywords per class
4. **Named Entity Recognition**: Identify and count entity types using spaCy
5. **Sentiment Analysis**: Analyze sentiment across dataset
