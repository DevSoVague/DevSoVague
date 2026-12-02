# Devavrath Sandeep

MS in Artificial Intelligence Engineering (Biomedical Engineering), Carnegie Mellon University. BTech in Bioengineering, IIT Jodhpur. I build ML and agentic systems for health and biotech.

## Papers and patents

- **Patent (pending):** "Upstream AI Governance of an Action Selection Process Through Coherent Propagation," U.S. Patent Application No. 19/783,601 (named inventor, Track One prioritized examination).
- **Paper:** "A Digital Process Twin Simulation of Breast Pathology Workflows: Evaluating the Parametric and Structural Impacts of AI Integration," IEEE International Conference on Healthcare Informatics, 2026. Second author.
- **Paper:** "From Desert to Design: Adaptive Nesting of Dusky Crag Martin (*Ptyonoprogne concolor*) and Conservation Implications," *Ornithology Research*, vol. 34, no. 1, art. 34, 2026.

## Personal projects

### [tracelight](https://github.com/DevSoVague/tracelight)
A live, local monitor for agentic workflows. It shows every agent, tool call and LLM step as it runs, with a timeline of where the time goes.
**Tech:** Python, local web UI, works with OpenAI-compatible clients, LangChain and LangGraph.

### [Auctor](https://github.com/DevSoVague/Auctor---A-VC-advisor)
A multi-agent advisor for biotech investors. Give it a disease and a date and it returns ranked therapeutic hypotheses: why now, which mechanism, what the product must do, who owns something close, and what could kill it. Every claim is cited to a date-bounded evidence store and attacked by a red team. First applied to COPD.
**Tech:** Python, LangGraph, Langflow, PostgreSQL + pgvector, Docker, Qwen3 embeddings, Nebius-hosted LLMs.

### [hearth-ai](https://github.com/DevSoVague/hearth-ai)
Local-first chat with a sandboxed coding agent that needs your approval for every write and shell command, plus a live speech coach that transcribes your mic on-device.
**Tech:** JavaScript, Flask, Ollama (Gemma, Qwen), Whisper large-v3, macOS sandbox-exec, OpenAI- and Anthropic-compatible backends.

### [latent-map](https://github.com/DevSoVague/latent-map)
An interview that maps a person's archetype and unlived interests, then returns personalised guidance, a draggable life graph and mentor voices, with answers grounded in indexed research papers.
**Tech:** Claude API, Flask, D3.js, Milvus, sentence-transformers.

### [obesity-risk-rag](https://github.com/DevSoVague/obesity-risk-rag)
A leakage-free two-stage obesity risk classifier. Borderline cases escalate to a clinical model trained on NHANES, and a retrieval layer writes citation-grounded nutrition guidance.
**Tech:** Python, scikit-learn, FastAPI, Streamlit, Milvus, LangGraph, Gemini / Claude, Docker.

### [tc-dann-voice-screening](https://github.com/DevSoVague/tc-dann-voice-screening)
Voice-based disease screening that audits for confounders such as demographics and recording task, then removes site effects with an adversarial model. Validated on an external corpus.
**Tech:** PyTorch, domain-adversarial training (DANN) + FiLM, SHAP, FastAPI, Streamlit, Milvus, LangGraph, Langflow, Docker.

### [cxrisk-cervical-dss](https://github.com/DevSoVague/cxrisk-cervical-dss)
Cervical cancer risk decision support: a calibrated four-model ensemble with a per-patient confidence score and plain-language explanation, served over an API.
**Tech:** Python, scikit-learn, XGBoost, LightGBM, ADASYN, isotonic calibration, FastAPI, R Shiny.

### [DeepLearning-Dev](https://github.com/DevSoVague/DeepLearning-Dev)
Remaining useful life prediction for NASA C-MAPSS turbofan engines, moving from LSTM and CNN baselines to a TCN and a lightweight Transformer with gradient-reversal domain adaptation.
**Tech:** Python, PyTorch, Jupyter.

### [multilingual-rag-gke](https://github.com/DevSoVague/multilingual-rag-gke)
A multilingual research-paper assistant that answers in English, Spanish, French or Italian, checks its own answers against the retrieved text, and recommends two source papers.
**Tech:** LangGraph, Gemini, Milvus (HNSW / IVF_PQ / DiskANN), Streamlit, FastAPI, Docker, Kubernetes (GKE), Terraform.
