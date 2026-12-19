# Entity-Level Sentiment Analysis

An NLP pipeline that performs **entity-level sentiment analysis** on comments from a [YouTube debate video](https://www.youtube.com/watch?v=VzjoHtYN05k&t=3027s) to measure audience sentiment toward each participant.

It combines two pretrained Hugging Face models into a single workflow:
1. **Named Entity Recognition (NER)** via `SpanMarker` to identify people/entities mentioned in each comment.
2. **Zero-shot Sentiment Classification** via Hugging Face `transformers` `pipeline` to score the sentiment expressed toward each detected entity.

## Architecture

<p align="center">
  <img src="images/architecture.png" alt="Entity-level sentiment analysis architecture" />
</p>

## Project Structure

```text
.
├── entity_level_sentiment_analysis.ipynb   # Main analysis & visualization notebook
├── comments.csv                            # Collected YouTube comments dataset
├── images/
│   └── architecture.png                    # Pipeline architecture diagram
└── requirements.txt                        # Python dependencies
```

## Quick Start

```bash
git clone https://github.com/AHMEDBEL529/entity-level-sentiment-analysis.git
cd entity-level-sentiment-analysis

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

jupyter notebook entity_level_sentiment_analysis.ipynb
```

> **Tip:** Running the notebook with a CUDA GPU (or in Google Colab) significantly speeds up NER and sentiment inference across `comments.csv`.
