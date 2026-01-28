
# Hybrid SRO Triplet Extraction Framework

This project implements a hybrid NLP pipeline for extracting **Subject–Relation–Object (SRO) triplets** from unstructured text. It combines rule-based linguistic methods with a large language model (LLM) to enable structured relation extraction and comparative evaluation.

---

## Overview

The system extracts relational triplets where:
- **Subject** and **Object** are proper nouns (entities)
- **Relation** is a verb or verb–preposition phrase

Three extraction strategies are implemented and compared:
1. **POS-based extractor** (heuristic, sequence-based)
2. **Dependency-tree extractor** (syntax-aware)
3. **LLM-based extractor** (Gemini-Pro)

Wikipedia articles are used as evaluation text, and random samples are produced for manual validation.

---

## Pipeline Components

### 1. POS-Based Extraction
- Identifies consecutive proper nouns
- Extracts relations using nearby verbs and adpositions
- Lightweight and fast, but heuristic-driven

### 2. Dependency Tree Extraction
- Uses spaCy dependency parsing
- Handles:
  - Subject–Verb–Object
  - Prepositional relations
  - Passive voice
  - Indirect objects

### 3. LLM-Based Extraction
- Uses Google Gemini (`gemini-pro`)
- Prompt-based SRO extraction
- Serves as a semantic reference / baseline

---

## Evaluation Strategy

For each Wikipedia page:
- All three extractors are applied
- Total number of triplets is reported
- A random subset (default: 5) from each extractor is sampled for manual inspection

This enables qualitative comparison between symbolic NLP and LLM outputs.

---

## Dependencies

- Python 3.8+
- spaCy
- wikipedia
- google-generativeai

spaCy model:
```
python -m spacy download en_core_web_sm
```

---

## Setup

1. Install dependencies:
```
pip install spacy wikipedia google-generativeai
```

2. Configure your Gemini API key:
```python
genai.configure(api_key="YOUR_API_KEY")
```

3. Run the script:
```
python Hybrid SRO Triplet Extraction.py
```

---

## Use Cases

- Knowledge graph construction
- Relation extraction research
- Comparing symbolic NLP vs LLMs
- Educational NLP pipelines

---

## Notes

- LLM output is not guaranteed to be perfectly structured
- The system prioritizes interpretability over recall
- API usage may incur costs
