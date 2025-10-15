# N-gram Next Word Predictor

A Python-based natural language processing tool that predicts the next word in a sentence using statistical n-gram models trained on the Brown Corpus.

## Features

- **Bigram Prediction**: Predict next word based on one previous word
- **Trigram Prediction**: Predict next word based on two previous words
- **Smart Sentence Prediction**: Automatically analyzes any sentence and selects the best n-gram model for accurate predictions
- **Probability Scoring**: Shows prediction confidence with probability scores
- **Interactive CLI**: Easy-to-use command-line interface with multiple prediction modes

## How It Works

The system uses n-gram language models to analyze word patterns from the Brown Corpus (a comprehensive English text collection). It builds statistical models that learn which words commonly follow specific word sequences, then uses these patterns to predict likely next words.

When you enter a sentence, the predictor extracts the context (last 1-2 words) and searches its trained models for matching patterns. It returns the top 5 most probable next words with their likelihood scores.

## Installation

```bash
pip install nltk
```

The Brown Corpus will be automatically downloaded on first run.

## Usage

Run the program:
```bash
python next_word_predictor.py
```

Choose from three prediction modes:

1. **Bigram Mode**: Enter a single word (e.g., "the")
2. **Trigram Mode**: Enter two words (e.g., "in the")
3. **Sentence Mode**: Enter any sentence (e.g., "I want to go to")

## Example

```
Input: "the cat is"
Predictions:
  1. on        (15.23%)
  2. in        (12.45%)
  3. a         (10.87%)
  4. not       (8.92%)
  5. very      (7.34%)
```

## Technical Details

- **Corpus Size**: 5,000 sentences from Brown Corpus
- **Models**: Bigram (2-gram) and Trigram (3-gram)
- **Preprocessing**: Tokenization and lowercase normalization
- **Algorithm**: Maximum Likelihood Estimation with frequency counting

## Applications

- Text autocomplete systems
- Writing assistance tools
- Language learning applications
- NLP research and education
