# Knowledge Graph-Enhanced RAG for Academic Question Answering

A local question-answering system over lecture PDFs from the MSc in Data Science at the University of Milano-Bicocca (Data Semantics course project). It compares standard **Retrieval-Augmented Generation (RAG)** with a version that adds a lightweight **knowledge graph (KG)** to the prompt, and evaluates both with **blind manual scoring**.

## Result in one line

On 20 questions, baseline RAG and KG-RAG both scored **4.40 / 5** under blind scoring. The KG added context to only **3 of 20** questions, so at its current size it gives **no measurable improvement**.

## How it works

| Step | Tool |
|---|---|
| Text extraction from 118 lecture PDFs | PyMuPDF |
| 1,048 chunks (500 words, 50-word overlap) | Python |
| Embeddings | SentenceTransformers `all-MiniLM-L6-v2` |
| Vector search (cosine, top-5) | ChromaDB |
| Answer generation (temperature 0) | Llama 3 via Ollama, fully local |
| Knowledge graph | JSON index, 3 topics (Classification, RDF, NoSQL) |

- **Baseline RAG:** question → top-5 chunks → Llama 3.
- **KG-RAG:** the same, plus one line with the topic's course and related terms when the question names a KG topic (exact match).

| Course | PDFs | Chunks |
|---|---|---|
| Data Semantics | 51 | 699 |
| Machine Learning | 50 | 266 |
| Data Management | 17 | 83 |
| **Total** | **118** | **1,048** |

## Evaluation

- 20 hand-written questions (7 ML, 6 DM, 6 DS, 1 cross-course), each answered by both systems.
- Answers were shuffled into columns A/B (seed 42) and scored 1–5 without knowing which system wrote them.

| | Baseline RAG | KG-RAG |
|---|---|---|
| Average score | 4.40 | 4.40 |
| Questions with KG context | – | 3 / 20 |
| Per question | | 3 better, 13 equal, 4 worse |

On the 17 questions without KG context, both systems received the same prompt, so their differences come from run-to-run variation of the LLM, not from the KG.

> **Note:** an earlier version of this repo reported 3.0 vs 4.0. Those scores were filled in automatically by the notebook, not judged, and have been withdrawn.

## Run it locally

Requirements: [Ollama](https://ollama.com) with `llama3`, and Python.

```bash
ollama pull llama3
pip install pymupdf chromadb sentence-transformers ollama pandas matplotlib tqdm jupyter
```

1. Put the lecture PDFs in `data/machine_learning/`, `data/data_management/` and `data/data_semantics/` (not included, for copyright reasons).
2. Run `KG_RAG_Project.ipynb` once to build the index.
3. Ask questions with `Run_KG_RAG_Locally.ipynb`, or from the terminal:

```bash
python ask.py          # KG-RAG
python ask.py --no-kg  # baseline RAG
```

## Repository structure

```
├── KG_RAG_Project.ipynb          # full pipeline + evaluation
├── Run_KG_RAG_Locally.ipynb      # ask questions locally
├── ask.py                        # terminal question answering
├── kg_files/kg_index.json        # knowledge graph (3 topics)
├── outputs/
│   ├── evaluation_results.csv    # answers of both systems
│   ├── blind_scoring.csv         # shuffled answers + scores
│   ├── blind_key.csv             # which column is KG-RAG
│   ├── evaluation_scored.csv     # final scores
│   └── evaluation_chart.png
├── KG-RAG_Technical_Report.pdf
├── KG-RAG_Academic_QA.pptx
└── README.md
```

## Limitations and future work

- Small test: 20 questions, one scorer, one run per system.
- The KG covers 3 topics and only changes the prompt, not retrieval.
- Next steps: expand the KG to 30–50 topics, use it for query expansion or course filtering, add a correct-course hit-rate@5 metric, and add cross-course questions.

## Author

Abdul Sami, MSc Data Science, University of Milano-Bicocca
