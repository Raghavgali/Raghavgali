## Hi there 👋

# Raghav Gali

AI/ML engineer building LLM applications, multi-agent systems, and healthcare AI.
Recently completed my MS in Data Science at Northeastern University (GPA 3.9).

[![Profile Views](https://komarev.com/ghpvc/?username=Raghavgali&color=4F46E5&style=flat&label=Profile+Views)](https://github.com/Raghavgali)
[![Open to Work](https://img.shields.io/badge/Open%20to-AI%2FML%20%26%20DS%20roles-4F46E5?style=flat)](https://www.linkedin.com/in/raghavgali/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-raghavgali-4F46E5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raghavgali/)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-Raghav77-4F46E5?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/Raghav77)
[![Email](https://img.shields.io/badge/Email-raghavgali397-4F46E5?style=flat&logo=gmail&logoColor=white)](mailto:raghavgali397@gmail.com)

---

## What I'm building

**[FrontShiftAI](https://github.com/MLOpsGroup9/FrontShiftAI)** — a multi-agent voice + RAG platform for deskless workers (nurses, field technicians, construction crews).

- LangGraph multi-agent orchestration behind a FastAPI backend, with a voice pipeline on LiveKit, Modal, and Deepgram
- A 7-stage data pipeline (OCR → chunking → bias checks → ChromaDB) on Airflow, plus a RAG eval harness and a version-controlled model registry with rollback
- Deployed on GCP (Cloud Run, Cloud SQL, Cloud Storage) with 20+ GitHub Actions CI/CD workflows

[![Live Demo](https://img.shields.io/badge/Live-Demo-4F46E5?style=flat&logo=vercel&logoColor=white)](https://frontshiftai.vercel.app)
[![GitHub](https://img.shields.io/badge/Source-GitHub-4F46E5?style=flat&logo=github&logoColor=white)](https://github.com/MLOpsGroup9/FrontShiftAI)

---

## Recent

**BrainStorm 2026 — Neural Decoder Challenge** (1st place, Track 1)

- Real-time decoder classifying auditory stimuli from 1024-channel ECoG brain recordings
- Custom EEGNet built under hard edge constraints: under 25 MB model size, causal inference only, streaming input
- Won the most competitive track against 10 teams of graduate students and post-docs

**RoboSight** (Hack-Nation Global AI Hackathon — Top 3, World2Data Challenge, 1,500+ builders)

- AI/ML architect for a pipeline that turns raw video into structured ground truth for humanoid robot navigation
- Three parallel GPU vision services (YOLO, SAM3, LFM2.5-VL) fused by a temporal compiler into object, action, and spatial signals

**FlowSight** (IBM Dev Day: AI Demystified Hackathon)

- 5-agent IBM watsonx Orchestrate platform built in 48 hours
- Turns GitHub, Jira, Slack, Teams, and CI/CD activity into engineering-bottleneck insights
- Hybrid retrieval with 768-dim IBM Slate embeddings + BM25 over Astra DB

**T-Shirt Idea Validation Engine** (agent hackathon POC)

- Proof-of-concept for zero-overhead, autonomous digital businesses
- Recursive agent harness on the Claude Agent SDK with W&B Weave for tracing

---

## Projects

**[Insurance Damage Assessment VLM](https://github.com/Raghavgali/insurance-adjuster-vlm)**

- Fine-tunes GLM-4.6V-Flash with LoRA + 8-bit quantization to generate vehicle damage reports from a single image
- Multi-GPU distributed training (PyTorch DDP via torchrun) on RunPod, tracked with Weights & Biases; checkpoints published to the Hugging Face Hub

**[VisaWise](https://github.com/Raghavgali/Visa-Wise)**

- USCIS immigration-policy RAG chatbot with hybrid retrieval (vector + BM25) and optional Cohere reranking
- Built on LlamaIndex + Pinecone with a full RAGAS evaluation framework

**[SharedLM](https://github.com/SundAI-73/SharedLM)**

- Unified chat across OpenAI, Anthropic, and Mistral with persistent cross-model memory via Mem0
- React + FastAPI, AES-256 encrypted key storage, web and Electron desktop clients

**[NYC Taxi Demand Intelligence](https://github.com/Raghavgali/NYC-Taxi-Demand-Intelligence-Platform)**

- Databricks lakehouse (Bronze / Silver / Gold Delta tables) over 8.4M+ cleaned trips and over $152M in fares
- PySpark + Spark SQL pipeline powering a 5-page Databricks SQL dashboard and an hourly demand-forecasting comparison

---

## Experience

**Machine Learning Intern** at Transformly AI (Jan 2025 – Jun 2025)

- Owned an SKU rationalization POC: UMAP + K-Means clustering over 5M+ transaction records and 50K+ SKUs, surfacing $1M+ in annual margin opportunity
- Built Dask metadata-tagging and scoring workflows that cut iteration time from ~120 min to ~2 sec (60x), enabling rapid clustering experiments
- Shipped a CatBoost 30-day churn model (70% TPR) behind asynchronous FastAPI inference microservices

**Data Scientist** at Axon Electric Corporation (Sep 2022 – Feb 2023)

- End-to-end SKU demand analytics across 2,000+ products: SQL data integration, 15+ engineered features, PCA + K-Means segmentation into 5 revenue tiers
- XGBoost demand forecasting over 50K+ historical records to guide marketing-budget reallocation
- Replaced manual reporting with automated cross-channel Tableau and Plotly dashboards

---

## Stack

**Languages** — Python, SQL, JavaScript, Java

**ML & Deep Learning** — PyTorch, PyTorch Lightning, Scikit-learn, XGBoost, CatBoost, LightGBM, HuggingFace Transformers, TensorFlow, OpenCV

**GenAI & LLMs** — LangGraph, LangChain, RAG, Multi-Agent Systems, LoRA, QLoRA, RAGAS, Vector DBs (ChromaDB, Pinecone, FAISS, Astra DB)

**Backend & Data** — FastAPI, REST APIs, Microservices, AsyncIO, Pandas, NumPy, Dask, Apache Airflow

**Cloud & MLOps** — GCP (Cloud Run, Cloud SQL), AWS (S3, Glue, Athena, SageMaker), Docker, CI/CD (GitHub Actions), MLflow, Weights & Biases

**Databases & Viz** — PostgreSQL, MySQL, MongoDB, Redis, Tableau, Plotly, Streamlit

---

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Raghavgali&show_icons=true&hide_border=true&title_color=4F46E5&icon_color=4F46E5&text_color=9f9f9f&bg_color=0D1117" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Raghavgali&layout=compact&hide_border=true&title_color=4F46E5&text_color=9f9f9f&bg_color=0D1117" alt="Top languages" />

</div>

[![Streak Stats](https://streak-stats.demolab.com?user=Raghavgali&theme=dark&hide_border=true&background=0D1117&ring=4F46E5&fire=4F46E5&currStreakLabel=4F46E5&sideLabels=E0E0E0&dates=E0E0E0)](https://github.com/Raghavgali)

[![Trophies](https://github-profile-trophy.vercel.app/?username=Raghavgali&theme=darkhub&no-frame=true&no-bg=true&row=1&column=7&margin-w=10)](https://github.com/Raghavgali)

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=Raghavgali&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=4F46E5&line=4F46E5&point=FFFFFF&area=true&area_color=4F46E5)](https://github.com/Raghavgali)

---

[LinkedIn](https://www.linkedin.com/in/raghavgali/) · [Hugging Face](https://huggingface.co/Raghav77) · [Email](mailto:raghavgali397@gmail.com)
