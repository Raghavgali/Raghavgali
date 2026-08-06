# Raghav Gali

ML Engineer at **Squark AI**, working on Seer, a production AutoML platform.
MS Data Science, Northeastern. Based in Boston.

I build ML systems that survive contact with production — distributed training, model registries with gated promotion, retrieval systems with real evaluation harnesses.

[Portfolio](https://raghavgali.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/raghavgali/) · [Hugging Face](https://huggingface.co/Raghav77) · raghavgali397@gmail.com

---

### Selected work

**[Multimodal Vehicle Damage Assessment](https://github.com/Raghavgali/Multimodal-Vehicle-Damage-Assessment)** — LoRA fine-tune of GLM-4.6V-Flash for image-only damage reporting. Multi-GPU DDP on RunPod at 92.6% scaling efficiency. The interesting part is the dataset cleanup: the source data leaked annotation metadata into prompts, so the model would have learned to read hidden labels instead of looking at the image.

**[BAF Fraud Detection](https://github.com/Raghavgali/BAF-Fraud-Detection)** — Fraud classification on 1M bank account applications at ~1.1% prevalence, wired as a real service: MLflow registry with gated champion promotion, FastAPI serving, Prometheus/Grafana, Evidently drift detection. ~0.90 ROC-AUC at a fixed 5% FPR operating point. Whole stack runs on one docker-compose file.

**[FrontShiftAI](https://github.com/MLOpsGroup9/FrontShiftAI)** — Multi-agent voice + RAG assistant for deskless workers. LangGraph routing with LLM provider fallback chains, a 7-stage PDF-to-vector ingestion pipeline on Airflow, RAG evaluation gates in CI, 20+ GitHub Actions workflows deploying to Cloud Run. [Live demo](https://frontshiftai.vercel.app)

**[Responza](https://github.com/Raghavgali/Responza)** — Multilingual AI voice triage for city 911/311 across 4 languages. Hands true emergencies to 911, files everything else as structured tickets routed across ~40 Boston departments. 2nd place, BU Questrom Hackathon 2026 — solo build.

**[VisaWise](https://github.com/Raghavgali/Visa-Wise)** — USCIS immigration policy RAG. Hybrid retrieval (70/30 vector/BM25) on BGE embeddings + Pinecone, RAGAS evaluation. Weight tuning lifted context recall 13% over a vector-only baseline.

**[NYC Taxi Demand Intelligence](https://github.com/Raghavgali/NYC-Taxi-Demand-Intelligence-Platform)** — Databricks medallion lakehouse over 8.43M trips in PySpark. Compared Spark ML forecasters against a historical zone-day-hour baseline; the baseline won on holdout MAE and ships as v1.

---

### Also

**[BrainStorm 2026 Neural Decoder](https://github.com/qsimeon/brainstorm-track1-public)** — 1st place, Track 1. Real-time decoder classifying auditory stimuli from streaming 1024-channel ECoG under a <25MB, causal-only edge budget. Depthwise-separable EEGNet with PCA channel reduction.

**[RoboSight](https://github.com/Hacknation-AI-Hackathon/RoboSight)** — Top 3 of 1,500+ builders, HackNation World2Data. ML architect for a 3-model parallel vision pipeline (YOLO, SAM3, LFM2.5-VL) on Modal GPUs with a temporal signal compiler.

---

### Stack

Python · PyTorch · LangGraph/LangChain · RAG & hybrid retrieval · LoRA/PEFT · FastAPI · MLflow · W&B · Airflow · Docker · GitHub Actions · Spark/Dask · GCP/AWS · XGBoost/CatBoost

More detail on any of these at [raghavgali.github.io/Portfolio](https://raghavgali.github.io/Portfolio/)
