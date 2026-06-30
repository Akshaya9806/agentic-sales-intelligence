<div align="center">

# 🚀 LeadForge AI

### 🤖 Agentic Multi-Agent Sales Intelligence Platform

Discover • Qualify • Recommend • Report

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Framework-009688?logo=fastapi)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Vite](https://img.shields.io/badge/Vite-Build-purple?logo=vite)
![Gemini](https://img.shields.io/badge/Gemini-AI-blueviolet)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-success)

</div>

---

# 📖 Overview

LeadForge AI is an **Agentic Multi-Agent Sales Intelligence Platform** that automates the complete lead discovery process using AI agents.

Instead of manually identifying potential customers, the platform coordinates multiple intelligent agents that analyze business requirements, discover relevant companies, qualify leads, generate recommendations, and produce an executive report.

---

# ✨ Features

- 🤖 Multi-Agent AI Workflow
- 🎯 Intelligent Lead Discovery
- 🔍 Business Trigger Detection
- 🏢 Company Search & Filtering
- 📊 Lead Qualification
- 💡 AI-Powered Recommendations
- 📄 Executive Report Generation
- 📈 Interactive Analytics Dashboard
- ⚡ FastAPI REST Backend
- 🎨 Modern React Dashboard

---

# 🏗️ System Architecture

```text
                 👤 User Query
                       │
                       ▼
             🧠 Planner Agent
                       │
                       ▼
            ⚡ Trigger Agent
                       │
                       ▼
             🔍 Search Agent
                       │
                       ▼
            📚 Research Agent
                       │
                       ▼
         ✅ Qualification Agent
                       │
                       ▼
       💡 Recommendation Agent
                       │
                       ▼
             📄 Report Agent
                       │
                       ▼
          🖥️ Interactive Dashboard
```

---

# 🧠 AI Agents

| Agent | Responsibility |
|--------|----------------|
| 🧠 Planner | Understands user intent and creates an execution plan |
| ⚡ Trigger | Detects hiring, funding, expansion, partnerships, etc. |
| 🔍 Search | Finds matching companies |
| 📚 Research | Enriches company information |
| ✅ Qualification | Scores and filters leads |
| 💡 Recommendation | Suggests outreach strategy |
| 📄 Report | Generates executive summary |

---

# 🖥️ Dashboard

The frontend provides:

- 📊 Workflow Timeline
- 🏢 Company Cards
- 💡 Recommendation Cards
- 📈 Statistics Dashboard
- 📄 Executive AI Summary
- 🔍 Smart Search
- ⬇️ Report Download

---

# 🛠️ Tech Stack

## Frontend

- ⚛️ React
- ⚡ Vite
- 🎨 CSS3
- 🎯 React Icons

## Backend

- 🐍 Python
- ⚡ FastAPI
- 🔗 LangGraph
- 🤖 Google Gemini API

---

# 📂 Project Structure

```text
LeadForge-AI
│
├── 📁 backend
│   ├── 🤖 agents
│   ├── 🌐 api
│   ├── 🗄️ database
│   ├── 📦 models
│   ├── 📝 prompts
│   ├── 📊 reports
│   ├── ⚙️ services
│   ├── 🧰 tools
│   ├── 🔧 utils
│   ├── main.py
│   ├── graph.py
│   ├── planner.py
│   └── state.py
│
├── 📁 frontend
│   ├── 📁 src
│   ├── 📁 public
│   └── package.json
│
├── 📄 requirements.txt
└── 📖 README.md
```

---

# 🚀 Installation

## 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/leadforge-ai.git
cd leadforge-ai
```

---

## 2️⃣ Backend Setup

Create virtual environment

```bash
python -m venv venv
```

Activate

### Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create `.env`

```env
GEMINI_API_KEY=YOUR_API_KEY
MODEL_NAME=gemini-2.5-flash
APP_ENV=development
```

Run backend

```bash
uvicorn main:app --reload
```

Swagger

```
http://127.0.0.1:8000/docs
```

---

## 3️⃣ Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Runs on

```
http://localhost:5173
```

---

# 💬 Example Queries

### 🏥 Healthcare

```text
Find healthcare startups in India that recently raised funding.
```

### 💳 FinTech

```text
Find fintech companies hiring AI engineers.
```

### ☁️ SaaS

```text
Find SaaS startups looking for AI automation solutions.
```

### 🤖 Artificial Intelligence

```text
Find AI companies expanding globally.
```

---

# 🌟 API

## POST `/run`

Request

```json
{
  "user_query": "Find healthcare startups in India that recently raised funding."
}
```
I, LangGraph & Gemini AI**

</div>
