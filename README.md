# 👋 Hi, I'm Dhavalkumar PATEL

🎓 Data Scientist & AI Engineer — Looking for an alternance (PGE 5, aivancity Paris), available immediately

---

## About Me

I'm in my final year of the Programme Grande École in AI & Data Science at aivancity in Paris, looking for an ML / AI Engineering alternance, available immediately. I've built and evaluated model pipelines (LLM evaluation, classification) delivered to real clients through aivancity's AI Clinic — from data preparation through performance-metric analysis, for Sports N Data and Deep Scouting.

Outside of coursework, I build end-to-end personal projects to practice the skills I don't get enough hands-on time with in class — from data cleaning and dashboarding to agentic AI systems with LangGraph.

---

## 🛠️ Skills

**ML / NLP:** Scikit-learn, TensorFlow, PyTorch, Transformers (BERT), OpenCV, LangChain, RAGAS, LLM Evaluation

**Agentic AI:** LangGraph, Tool Calling, Agent Memory (short & long-term), Human-in-the-Loop, Langfuse

**Languages & Tools:** Python, SQL, C++, HTML/CSS, Google Colab

**Data Analysis:** Pandas, NumPy, Google Analytics, ETL, Data Cleaning & Structuring, Feature Engineering, Power BI, Excel, Google Sheets

**Visualization & Reporting:** Matplotlib, Seaborn, Power BI, PowerPoint, Word

**Cloud & APIs:** AWS Bedrock (LLM Inference), REST APIs

---

## 🔥 Featured Projects Overview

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

*(more projects coming — we'll work through the rest one by one)*

---

## 📫 Let's Connect

- LinkedIn: [dhavalkumar-patel1811](https://www.linkedin.com/in/dhavalkumar-patel1811/)
- Email: dhavalkumarpatel.data@gmail.com
