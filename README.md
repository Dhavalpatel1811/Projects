# 👋 Hi, I'm Dhavalkumar PATEL

🎓 ML & AI Engineer — Looking for an alternance or internship (PGE 5, aivancity Paris), available immediately

---

## About Me

I'm in my final year of the Programme Grande École in AI & Data Science at aivancity in Paris, looking for an ML / AI Engineering alternance or internship, available immediately. I've built and evaluated model pipelines (LLM evaluation, classification) delivered to real clients through aivancity's AI Clinic — from data preparation through performance-metric analysis, for Sports N Data and Deep Scouting.

Outside of coursework, I build end-to-end personal projects to practice the skills I don't get enough hands-on time with in class — from data cleaning and dashboarding to agentic AI systems with LangGraph and RAG applications deployed to the cloud.

---

## 🛠️ Skills

**ML / NLP:** Scikit-learn, TensorFlow, PyTorch, Transformers (BERT), OpenCV, Contrastive learning (CLIP), LangChain, RAGAS, LLM Evaluation

**RAG & Retrieval:** Chunking strategies, Sentence-Transformers embeddings, Hybrid search (semantic + BM25), FAISS, Grounded answers with citations, Retrieval evaluation (hit@k, rank analysis)

**Agentic AI:** LangGraph, Tool Calling, Agent Memory (short & long-term), Human-in-the-Loop, Langfuse

**Backend & Deployment:** FastAPI, Docker, Google Cloud Run, Secret Manager, Rate limiting, Git & GitHub

**Languages & Tools:** Python, SQL, C++, HTML/CSS, Google Colab

**Data Analysis:** Pandas, NumPy, Google Analytics, ETL, Data Cleaning & Structuring, Feature Engineering, Power BI, Excel, Google Sheets

**Visualization & Reporting:** Matplotlib, Seaborn, Power BI, PowerPoint, Word

**Cloud & APIs:** AWS Bedrock (LLM Inference), Google Cloud (Cloud Run, Cloud Build, Secret Manager), OpenAI API, REST APIs

---

## 🔥 Featured Projects Overview

### 🔍 Sherlock Holmes RAG — Built, Evaluated and Deployed

**🎯 Objective:**
A question-answering system over *The Adventures of Sherlock Holmes*, built step by step to learn RAG and deployment end to end. It answers only from the book, cites the passage behind each fact, and says "not in the book" instead of guessing.

**🛠️ Tech Stack:**
Python, LangChain text splitters, Sentence-Transformers (all-MiniLM-L6-v2), BM25 (rank-bm25), OpenAI (gpt-4o-mini), FastAPI, slowapi, Docker, Google Cloud Run, Secret Manager

**📌 Highlights:**
- Hybrid retrieval: semantic top-10 plus BM25 keyword extras, chosen after comparing top-k values, two embedding models, Reciprocal Rank Fusion and union retrieval
- Every change tested one at a time on a fixed question set: from 7/10 to 9/10 correct, checked on a fresh set I didn't tune on
- Diagnosed failures by type (retrieval miss vs generation error) and documented known limitations instead of hiding them
- FastAPI backend with input validation, per-IP rate limiting and a daily cap, plus a small web UI showing the cited evidence
- Dockerized with embeddings built at image build time; deployed on Google Cloud Run with the API key in Secret Manager, max 1 instance and scale-to-zero

🌐 [Live demo](https://sherlock-rag-914583487865.europe-west1.run.app) · 🔗 [GitHub Repo](https://github.com/Dhavalpatel1811/RAG_for_Books)

---

### 🤖 LLM Evaluation Pipeline for RAG Applications

**🎯 Objective:**
Built a reproducible pipeline to benchmark 5 LLMs for a production RAG system, comparing response quality, latency, consistency, and citation accuracy to produce a data-driven model recommendation — for a real client (Sports N Data) via aivancity's AI Clinic.

**🛠️ Tech Stack:**
Python, AWS Bedrock, LangChain, RAGAS-inspired evaluation, Hugging Face Datasets, Pandas, NumPy

**📌 Highlights:**
- Automated benchmarking across 5 LLMs × 15 standardized questions × 3 repetitions for consistency
- LLM-as-a-Judge evaluation methodology (factual correctness, completeness, scientific rigor, clarity)
- Solved a real multilingual response bug through prompt engineering
- Recommendations used directly by the client's project lead to inform production model choice

🔗 [GitHub Repo](https://github.com/Dhavalpatel1811/llm-rag-evaluation-pipeline)

---

### 🧠 Agentic AI Assistant — Built Step by Step with LangGraph

**🎯 Objective:**
A personal AI assistant built incrementally after the LangChain Academy agentic AI course, adding one capability at a time: LLM brain → short-term memory → tools → long-term memory → human-in-the-loop actions.

**🛠️ Tech Stack:**
Python, LangGraph, LangChain, OpenAI, SQLite, Tavily, Langfuse, Gmail SMTP

**📌 Highlights:**
- Agent loop with tool calling: the LLM decides when to search the web (Tavily) or act
- Two-level memory: per-conversation history (SQLite checkpointer) and long-term user facts shared across all threads (SQLite store)
- Human-in-the-loop email tool: the agent drafts the email, pauses with `interrupt()`, and sends only after my approval
- Full tracing of LLM calls, tool calls, tokens and latency with Langfuse

🔗 [GitHub Repo](https://github.com/Dhavalpatel1811/langgraph-agentic-assistant)

---

### 🧪 Mini CLIP from Scratch — What Does It Really Learn?

**🎯 Objective:**
A small CLIP model trained from scratch (no pretrained weights) on synthetic two-shape images, to test whether it understands relations ("left of") and colour–shape binding, or only matches words. Individual lab at aivancity.

**🛠️ Tech Stack:**
Python, PyTorch, CNN image encoder, Transformer text encoder, Contrastive learning (InfoNCE), Google Colab

**📌 Highlights:**
- "Break it" tests (relation swap, colour swap, unseen combinations) run over 3 seeds, with a bag-of-words control that stays at chance (0.50–0.51) on the relation and colour-swap tests, showing they do catch a model that ignores word order
- Baseline scores 1.000 on retrieval, relation and colour-swap tests for familiar combinations, but only 0.84 on unseen ones: colour changes are detected (0.995), shape changes are at chance for two of the three held-out objects
- Relation-flip hard negatives, inspired by Yuksekgonul et al. (ICLR 2023), did not change accuracy: the baseline was already perfect on what they target
- Limits documented in the report, including the small world of 120 training scenes

🔗 [GitHub Repo](https://github.com/Dhavalpatel1811/mini-clip-from-scratch)

---

### 🪙 Gold Price Prediction & Investment Advisor

**🎯 Objective:**
Academic capstone forecasting gold price movement from historical market data and financial news sentiment, with results exposed through a RAG-powered investment chatbot.

**🛠️ Tech Stack:**
TensorFlow/Keras (LSTM), XGBoost, scikit-learn, SHAP, FinBERT, sentence-transformers, FAISS, Ollama (LLaMA3), Gradio, Pandas, NumPy

**📌 Highlights:**
- Three-part pipeline: LSTM next-day price forecasting → XGBoost + FinBERT sentiment-based direction classifier explained with SHAP → RAG chatbot answering both prediction and investment-theory questions
- RAG chatbot grounded in *The Intelligent Investor* via a local LLaMA3 model and FAISS vector search
- Full local setup with a Gradio UI, documented environment/version troubleshooting, and a preserved earlier prototype for reference

🔗 [GitHub Repo](https://github.com/Dhavalpatel1811/Gold_Price)

---

### 💳 Credit Risk Dashboard — Loan Default Prediction

**🎯 Objective:**
Cleaned a 150,000-borrower credit dataset, defined a risk-band KPI, trained a model to validate the risk drivers, and built a Power BI dashboard to present the findings.

**🛠️ Tech Stack:**
Python, Pandas, Scikit-learn, Power BI

**📌 Highlights:**
- Caught and corrected hidden sentinel/error values in the raw data before they could distort the KPIs
- Built a Low/Medium/High risk-band segmentation showing a 6x default-rate gap between the lowest and highest risk borrowers
- Random Forest model (AUC 0.85, 74% recall on defaulters) independently confirmed the same risk drivers as the segmentation
- Delivered as a 4-visual Power BI dashboard with a KPI header, color-coded risk segmentation, and top risk factors

🔗 [GitHub Repo](https://github.com/Dhavalpatel1811/credit-risk-dashboard)

---

### ⚽ Football xT Analysis — Argentina vs Colombia

**🎯 Objective:**
Team project computing Expected Threat (xT) from StatsBomb match event data to measure the offensive danger created by each pass and dribble, delivered for a real client (Deep Scouting) through aivancity's AI Clinic.

**🛠️ Tech Stack:**
Python, Pandas, NumPy, Matplotlib

**📌 Highlights:**
- Built an xT scoring grid from scratch and used it to score every pass and dribble in a match by change in offensive threat
- Ranked the most and least effective actions per team, with pitch visualizations
- Aggregated each player's cumulative xT contribution across the match into a final per-player ranking

🔗 [GitHub Repo](https://github.com/Dhavalpatel1811/Football_Analysis)

---

*(more projects coming — we'll work through the rest one by one)*

---

## 📫 Let's Connect

- LinkedIn: [dhavalkumar-patel1811](https://www.linkedin.com/in/dhavalkumar-patel1811/)
- Email: dhavalkumarpatel.data@gmail.com
