
# Jihyung Yoon (윤지형)

**Applied Machine Learning | Recommendation Systems | Ads AI**

CTR Prediction · Sequential Recommendation · Ranking · ML Serving

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/%EC%A7%80%ED%98%95-%EC%9C%A4-878902372/)

## About Me

My research at Yonsei University focused on
sequential recommender systems and click-through
rate (CTR) prediction.

My interests include applied machine learning
for advertising, recommendation systems,
personalized ranking, and user behavior modeling.

My current portfolio extends my academic research
into reproducible ML experimentation, model
evaluation, and trained model inference.

## Research & Engineering Highlights

- Two first-author research publications
- Master's thesis on sequential recommendation
  and CTR prediction
- CTR benchmark on 2 million Avazu impressions
- SASRec- and DIN-inspired sequential modeling
- Chronological evaluation and leakage prevention
- Reproduction of benchmark results with the same seed
- Trained PyTorch model serving with FastAPI
- Verified in-process P95 latency of 4.37 ms
- Automated testing with GitHub Actions

## Featured Projects

| Project | Description | Technologies |
|---|---|---|
| [CTR & Sequential Recommendation](https://github.com/yoonjihyung2023/ctr-seqrec-avazu) | Chronological CTR benchmark on 2M impressions | PyTorch, LightGBM, scikit-learn |
| [CTR Inference API](https://github.com/yoonjihyung2023/ctr-api) | Trained model inference, automated tests, and latency benchmarking | PyTorch, FastAPI, Docker, GitHub Actions |
| [Ranking Evaluation Toolkit](https://github.com/yoonjihyung2023/ranking-eval-toolkit) | Offline evaluation utilities for CTR and recommendation models | Python, Ranking Metrics |

## Research to Engineering

```mermaid
flowchart TD
    A[Sequential Recommendation Research]
    --> B[CTR Prediction]
    B --> C[Chronological Data Processing]
    C --> D[Model Training]
    D --> E[Offline Evaluation]
    E --> F[Model Artifact Export]
    F --> G[FastAPI Inference]
    G --> H[Automated Testing and Benchmarking]
```

## CTR Prediction Benchmark

**Avazu — November 28-29, 2026**

Compared three models using the first
2,000,000 Avazu advertising impressions
and chronological train/validation/test splits.

| Model | ROC AUC ↑ | LogLoss ↓ |
|---|---:|---:|
| Logistic Regression | 0.740531 | 0.396285 |
| LightGBM | 0.720676 | 0.402776 |
| **SASRec-DIN-inspired** | **0.742281** | **0.392768** |

### Key Findings

- 0.89% lower LogLoss than Logistic Regression
- 2.48% lower LogLoss than LightGBM
- Best observed ROC AUC: 0.742281
- Best observed LogLoss: 0.392768
- Reported metrics reproduced through retraining
  with the same random seed

### Experimental Design

| Setting | Value |
|---|---|
| Total impressions | 2,000,000 |
| Training samples | 1,435,205 |
| Validation samples | 416,555 |
| Test samples | 148,240 |
| Data split | Chronological |
| History length | 20 |
| Random seed | 42 |
| Epochs | 3 |

- Train-only categorical vocabulary
- Strictly earlier-hour behavioral histories
- Validation-based checkpoint selection
- Evaluation including cold-start events
- No click labels used as input features

[View Project](https://github.com/yoonjihyung2023/ctr-seqrec-avazu)

[Benchmark Code and Results](https://github.com/yoonjihyung2023/ctr-seqrec-avazu/blob/main/github_ctr_update.zip)

## Trained Model Inference

Successfully integrated the trained
SASRec-DIN-inspired model with FastAPI.

| Metric | Result |
|---|---:|
| Model readiness | HTTP 200 |
| Mean latency | 3.77 ms |
| P50 latency | 3.74 ms |
| P95 latency | 4.37 ms |
| P99 latency | 4.76 ms |
| Sequential throughput estimate | 265.01 req/s |
| Successful requests | 200/200 |

### Benchmark Conditions

- Kaggle environment
- PyTorch and FastAPI
- FastAPI TestClient
- 20 warm-up requests
- 200 sequential requests
- Concurrency: 1

These measurements represent warm,
in-process API inference without
external network overhead.

Model artifacts are stored privately.
Public deployment and concurrent production
load testing remain pending.

[View Inference API](https://github.com/yoonjihyung2023/ctr-api)

## Research Publications

### Master's Thesis — Yonsei University

**Sequential Recommendation and CTR Prediction**

Research focused on sequential user behavior
modeling and CTR prediction using Transformer-based
recommendation architectures, including BERT4Rec
and SASRec.

[Read Thesis](https://www.dbpia.co.kr/journal/detail?nodeId=T17157916)

### IEEE Access — 2023

**Evolution of Deep Learning-Based Sequential
Recommender Systems**

First Author

[Read Paper](https://doi.org/10.1109/ACCESS.2023.3281981)

### Journal of Internet Computing and Services — 2022

**A Comparison Study of RNN, CNN, and GAN
Models in Sequential Recommendation**

First Author · KCI-indexed Journal

[Read Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002872765)

## Technical Skills

| Area | Technologies |
|---|---|
| Programming | Python |
| Deep Learning | PyTorch, Transformer, Attention |
| Machine Learning | scikit-learn, LightGBM |
| Data Processing | Pandas, NumPy |
| Model Evaluation | ROC AUC, LogLoss, Precision@K, Recall@K, NDCG@K |
| ML Serving | FastAPI, Docker |
| Engineering | Git, GitHub Actions |

## Research Interests

- Sequential Recommender Systems
- Click-Through Rate Prediction
- User Behavior Modeling
- Transformer and Attention Architectures
- Ranking and Personalization
- Reliable ML Evaluation
- Applied ML Engineering

## Experimental Limitations

- Single-seed benchmark over a short
  chronological window
- Device IDs are behavioral proxies rather
  than verified user identities
- Sequential models use additional
  historical features
- Statistical significance and multi-day
  generalization remain unverified
- Inference latency excludes external
  network overhead

## Career Interests

- Applied Machine Learning Engineer
- Recommendation Systems Engineer
- Ads ML Engineer
- Search and Ranking Engineer
- AI Research Engineer
- Data Scientist

## Contact

- [LinkedIn](https://www.linkedin.com/in/%EC%A7%80%ED%98%95-%EC%9C%A4-878902372/)
- [GitHub](https://github.com/yoonjihyung2023)
