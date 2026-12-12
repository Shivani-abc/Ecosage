# EcoSage – Eco Lifestyle Agent 🌿

> **Problem Statement No. 6** · Powered by **IBM watsonx.ai (IBM Granite)**, **Slate Embeddings**, and **ChromaDB RAG**

EcoSage is a personalized, RAG-powered sustainability assistant that helps individuals adopt practical, low-cost, greener habits—grounded in trusted environmental sources (MoEFCC, CPCB, MNRE, BEE, UNEP) with source citations, local Indian recycling rules, government scheme guidance, an Eco Impact Tracker, and multilingual support (English, Hindi, Kannada).

---

## Architecture

```mermaid
flowchart LR
    UI["Web UI (HTML/CSS/JS + Chart.js)"] -->|POST /chat, /track, /profile, /footprint| API["Flask Backend (app.py)"]
    API --> Storage["SQLite (ecosage.db)<br/>Profile & Impact Logs"]
    API --> Retriever["RAG Retriever (rag/retriever.py)"]
    Retriever -->|Top-K Cosine Search| Chroma["ChromaDB (chroma_db/)"]
    Data["Knowledge Base (/data)<br/>.md / .json / .txt / .pdf"] -->|rag/ingest.py| Chroma
    Retriever -->|Context + Profile + Guardrails| Prompt["Prompt Builder (rag/prompt.py)"]
    Prompt -->|IBM Granite 3 8B Instruct| WX["IBM watsonx.ai (IBM Cloud Lite)"]
    Retriever -->|Embeddings + Local Fallback| Emb["watsonx Slate 125M /<br/>sentence-transformers"]
```

---

## Project Structure

```text
ecosage/
├── app.py                     # Flask app (/chat, /ingest, /profile, /track, /tip, /footprint)
├── rag/
│   ├── ingest.py              # Document loader (.md/.txt/.pdf/.json), ~500-token chunker, ChromaDB indexer
│   ├── retriever.py           # Top-k cosine retriever with confidence scoring
│   └── prompt.py              # Granite 3 instruct prompt, profile personalization, guardrails, multilingual
├── services/
│   ├── watsonx_client.py      # ibm-watsonx-ai Granite + Slate wrapper with retries & local embedding fallback
│   └── storage.py             # SQLite persistence for user profile, eco-actions, and streak calculation
├── data/                      # Starter India-focused sustainability datasets (with source URL & last_verified)
├── static/
│   ├── css/style.css          # Responsive eco-themed UI
│   └── js/app.js              # Chat, citations, Chart.js impact chart, profile & footprint estimator
├── templates/index.html       # Main web interface
├── tests/test_ecosage.py      # Pytest suite for retriever and Flask endpoints
├── DEMO_SCRIPT.md             # 8-question live hackathon demo script
├── requirements.txt
└── .env.example
```

---

## 1. Get IBM Cloud Lite & watsonx.ai Credentials

1. Create a free **IBM Cloud Lite** account at [cloud.ibm.com](https://cloud.ibm.com/).
2. Provision **watsonx.ai** (Lite plan) in your preferred region (e.g., `us-south` / Dallas).
3. **API Key**: Go to **Manage → Access (IAM) → API keys → Create** and copy your `WATSONX_API_KEY`.
4. **Project ID**: Open **watsonx.ai → Projects → New project** (or existing project) → **Manage → General** and copy `WATSONX_PROJECT_ID`.
5. **Region URL**: Use the endpoint for your region, e.g. `https://us-south.ml.cloud.ibm.com`.

---

## 2. Setup on Windows (PowerShell)

```powershell
cd ecosage

# 1. Create and activate virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure environment variables
Copy-Item .env.example .env
# Edit .env in VS Code and paste your WATSONX_API_KEY and WATSONX_PROJECT_ID
```

---

## 3. Run Knowledge Base Ingestion

Index all documents in `/data` into persistent ChromaDB:

```powershell
python -m rag.ingest
```

- Uses `ibm/slate-125m-english-rtrvr` via watsonx.ai when configured.
- Automatically falls back to local `sentence-transformers` (`all-MiniLM-L6-v2`) if watsonx.ai quota is exhausted or offline.

---

## 4. Run the Application

```powershell
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

---

## 5. Run Tests

```powershell
pytest -v
```

---

## 6. Deploy to IBM Cloud Code Engine (Optional)

1. Add a `Dockerfile` (Python 3.11-slim, `pip install -r requirements.txt`, `EXPOSE 8080`, `CMD ["python", "app.py"]` with `PORT=8080`).
2. Install the IBM Cloud CLI and Code Engine plugin:
   ```powershell
   ibmcloud login
   ibmcloud plugin install code-engine
   ibmcloud ce project create --name ecosage-proj
   ibmcloud ce project select -n ecosage-proj
   ```
3. Create a secret for your `.env` credentials and deploy from source:
   ```powershell
   ibmcloud ce secret create --name ecosage-secrets --from-env-file .env
   ibmcloud ce app create --name ecosage-app --build-source . --port 8080 --env-from-secret ecosage-secrets --min-scale 0 --max-scale 2
   ```
4. Optionally store `/data` documents in **IBM Cloud Object Storage (Lite)** and sync them before running `python -m rag.ingest`.

---

## Impact & Innovation (Hackathon Pitch Summary)

- **Grounded Actionability, Not Generic Advice**: Combines **IBM Granite 3 (`ibm/granite-3-8b-instruct`)** with **ChromaDB RAG** over verified Indian environmental guidelines (MoEFCC, CPCB, MNRE, BEE, BBMP, UNEP) so every recommendation is cited, low-cost, and free from hallucinations.
- **Hyper-Local & Inclusive**: Personalizes waste segregation and transport guidance to the user's city, household size, and budget, and breaks language barriers with **English, Hindi, and Kannada** responses.
- **Behavior-Change Loop**: Pairs AI Q&A with a daily **Eco Impact Tracker** (CO₂ saved, plastic avoided, streak counter, Chart.js progress) and a **Carbon Footprint Quick Estimator**, turning awareness into measurable daily habits.
- **Resilient Hybrid Architecture**: Runs on **IBM Cloud Lite** with automatic local embedding fallback (`all-MiniLM-L6-v2`) to ensure uninterrupted demos even under free-tier API limits.
