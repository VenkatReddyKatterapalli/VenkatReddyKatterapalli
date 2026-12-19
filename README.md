<p align="center">
  <img src="assets/banner.svg" alt="Venkat Reddy — AI Engineer | Generative AI · RAG · LLM Engineering" width="100%" />
</p>

<p align="center">
  <a href="https://venkatreddykatterapalli.github.io/VenkatReddyKatterapalli/"><strong>Interactive portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/venkatkatterapalli"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/VenkatReddyKatterapalli/Python-and-AI-Projects"><strong>AI project repository</strong></a>
</p>

I'm **Venkat Reddy**, an AI Engineer focused on building reliable LLM applications, retrieval systems and Python-powered automation. I work with model APIs, backend services, evaluation and AWS infrastructure.

## Featured projects

| **[DocTrace — Document Intelligence](https://github.com/VenkatReddyKatterapalli/Python-and-AI-Projects/tree/main/production-rag-app)** | **[Search Query Anomaly Detection](https://github.com/VenkatReddyKatterapalli/Python-and-AI-Projects/tree/main/search-queries-anomaly-detection)** |
| :--- | :--- |
| Production-style RAG application with grounded answers, citations, structured response validation and retrieval filtering. | Guided ML project exploring search performance using Isolation Forest, Pandas and Plotly. |
| `FastAPI` `LangChain` `Qdrant` `OpenAI / Ollama` `RAGAS` `Docker` | `Python` `scikit-learn` `Pandas` `Plotly` |
| **20/20 offline integration tests passed** · 10-question evaluation set. Live model quality has not yet been benchmarked. | **1,000 queries analysed** · 10 flagged using a 1% contamination setting, not an accuracy result. |
| [Architecture, source and setup](https://github.com/VenkatReddyKatterapalli/Python-and-AI-Projects/tree/main/production-rag-app) | [Notebook, dataset and results](https://github.com/VenkatReddyKatterapalli/Python-and-AI-Projects/tree/main/search-queries-anomaly-detection) |

### Explore the mechanics

```mermaid
flowchart LR
    Q[Question] --> API[FastAPI]
    API --> R[LangChain retrieval]
    R --> V[(Qdrant)]
    V --> L[LLM]
    L --> C[Citation validation]
    C --> A[Grounded answer]
    classDef core fill:#102d36,stroke:#56e3d3,color:#f0f9fa
    class API,R,V,L,C core
```

[**Try the interactive AI lab →**](https://venkatreddykatterapalli.github.io/VenkatReddyKatterapalli/#lab) — explore a local retrieval demo, deterministic tool router, token segmentation, architecture walkthrough and memory estimator. No external model API or credentials required.

## Engineering stack

| Area | Tools |
| :--- | :--- |
| **Backend & data** | Python · SQL · FastAPI · Pydantic · REST APIs · PySpark |
| **LLM engineering** | OpenAI · Anthropic Claude · Ollama · Hugging Face · Prompt engineering · Structured outputs |
| **Retrieval & evaluation** | LangChain · Qdrant · FAISS · Embeddings · RAGAS · Semantic search |
| **Machine learning** | scikit-learn · Pandas · Isolation Forest · Feature engineering |
| **Cloud & engineering** | AWS Lambda · S3 · API Gateway · Glue · Redshift · CloudWatch · Docker · Git · pytest |
| **Familiarity / learning** | LangGraph · MCP · CrewAI · Langfuse · CI/CD · LoRA/QLoRA · vLLM |

## Professional background

**AI Engineer · Mapple Logic** · 2023–Present  
Integrated OpenAI and Claude into conversational AI workflows; developed Python and REST API automation; refined and evaluated prompts; and deployed applications using AWS Lambda, S3 and API Gateway. Professional applications are described here, not presented as public source code.

<details>
<summary><strong>Education</strong></summary>

- PG Diploma, Artificial Intelligence and Data Science · Loyalist College, Toronto (2023)
- B.E., Computer Science and Engineering · New Horizon College of Engineering (2020)

</details>

---

<p align="center"><strong>Build for correctness. Measure performance. Optimize with evidence.</strong></p>
<p align="center"><a href="https://www.linkedin.com/in/venkatkatterapalli">Connect on LinkedIn</a> · <a href="https://venkatreddykatterapalli.github.io/VenkatReddyKatterapalli/">Explore my portfolio</a></p>
