# Project 3 Capstone: Dialogue Summarization with BERT and GPT-2

## Overview

This project is a proof of concept for dialogue summarization using natural language processing (NLP) techniques and transformer-based architectures. The solution uses the SAMSum dataset from Hugging Face and implements an encoder-decoder architecture using a BERT encoder and GPT-2 decoder for auto-regressive text generation.

The project also includes a comparative benchmarking section using ChatGPT (GPT-5) to evaluate differences between a custom-trained summarization model and a large-scale foundation model.

---

## Objectives

The primary objectives of this project were to:

- Build an end-to-end NLP summarization workflow
- Explore and preprocess conversational dialogue datasets
- Implement a transformer-based encoder-decoder architecture
- Train and evaluate a dialogue summarization model
- Compare model outputs using ROUGE evaluation metrics
- Analyze model strengths, weaknesses, and limitations
- Benchmark results against ChatGPT-generated summaries

---

## Technologies Used

- Python
- Jupyter Notebook
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- GPT-2
- BERT
- OpenAI API
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Dataset

Dataset used:
- SAMSum (`knkarthick/samsum`)

The project uses a representative stratified subset of the dataset to reduce computational overhead while preserving key characteristics of the original data distribution.

---

## Model Architecture

The summarization model uses:

- Encoder: `bert-base-uncased`
- Decoder: `gpt2`

Implemented using Hugging Face's `EncoderDecoderModel`.

The architecture combines contextual understanding from BERT with auto-regressive generation capabilities from GPT-2.

---

## Evaluation Metrics

Model performance was evaluated using:

- ROUGE-1
- ROUGE-2
- ROUGE-L
- ROUGE-Lsum

The project also includes qualitative analysis comparing generated summaries against reference summaries.

---

## Project Structure

```text
project-3-capstone/
│
├── checkpoints/
├── deliverables/
├── notebooks/
└── outputs/
