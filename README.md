# Dev Bansal

AI Systems & Quantitative Finance Researcher — B.Tech. CSE @ VIT Chennai · MSc Financial Engineering @ WorldQuant University.  
I build low-latency ML infrastructure, hybrid retrieval engines, multi-objective LLM alignment pipelines, and systematic equity alpha models.

[Hugging Face](https://huggingface.co/Dev2506) · [LinkedIn](https://www.linkedin.com/in/dev-bansal-606021375) · [Email](mailto:dev25bansal@gmail.com)

### Currently

- **Quantitative Alpha Research** — Developing and backtesting systematic US equity alphas (TOPSP500) on **WorldQuant BRAIN** (Gold Level).
- **AI Systems & Retrieval** — Maintaining [OmniDB](https://github.com/dev25bansal-ops/omnidb-server) (PyPI) and [DistLLM](https://github.com/dev25bansal-ops/distributed-llm), and preparing reproducibility and hybrid-retrieval manuscripts.

### Selected Work

- **[Pareto-Aligned Financial LLM](https://huggingface.co/Dev2506/pareto-aligned-financial-llm)** — Qwen2.5-32B-Instruct aligned across 6 financial dimensions and 12 stakeholder profiles via rsLoRA, PCGrad, and Lagrangian MO-DPO on AMD Instinct MI300X (89,482 real financial examples; CSGT, VIT Chennai).
- **[OmniDB](https://github.com/dev25bansal-ops/omnidb-server)** — Local-first MCP hybrid retrieval engine combining SQLite WAL/FTS5 BM25, sub-1 ms p50 `hnswlib` vector search, and RRF (`0.947` recall@10 with SQ8+f32; published on PyPI).
- **[DistLLM](https://github.com/dev25bansal-ops/distributed-llm)** — Distributed LLM inference across heterogeneous consumer GPUs with DP pipeline partitioning, mDNS auto-discovery, 10 backends (`PyTorch`, `vLLM`, `llama.cpp`, `ONNX`, `WebGPU`), and an OpenAI-compatible API.
- **[Flash-Crash Watchdog](https://huggingface.co/Dev2506/flash-crash-watchdog)** — 5-stage TCN + Isolation Forest financial market anomaly detection cascade running in ~27 ms end-to-end p99 (`PyTorch`, `ONNX`, `Rust`; Infosys Springboard 7.0).
- **[NeurIPS 2026 × ML Intern Repro](https://huggingface.co/Dev2506)** — Complete 7/7 Table 1 full reproduction (`n = 500/500`, 3,500 evaluations), open Parquet artifact dataset, 3-task Harbor RL suite, and live Space.

### Stack

- **AI / ML Systems**: PyTorch, vLLM, ONNX Runtime, llama.cpp, CUDA, LoRA / MO-DPO, `hnswlib`
- **Quantitative & Statistical ML**: Python, NumPy, SciPy, Pandas, Scikit-Learn, Time Series & Alpha Research
- **Systems & Infrastructure**: Rust, C++, TypeScript, SQLite, PostgreSQL, Docker, Kubernetes
