<div align="center">
  <img src="./frontend/public/logo.png" alt="Agent Paperpal Logo" width="120"/>

# 📝 Agent Paperpal — AI Manuscript Formatter

**An AI-powered multi-agent manuscript formatting system for automatic academic document standardization.**

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge\&logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge\&logo=react\&logoColor=61DAFB)](https://reactjs.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1C1C1C?style=for-the-badge\&logo=langchain\&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge\&logo=google\&logoColor=white)](https://ai.google.dev/)

</div>

---

## 📌 Overview

Agent Paperpal (Fix My Format) is an intelligent document-processing platform that automatically converts raw academic manuscripts into publication-ready documents following:

* APA 7th Edition
* MLA 9th Edition
* Chicago Style

The system uses a **multi-agent orchestration pipeline** where each agent performs a specialized formatting task, improving accuracy, modularity, and maintainability.

---

## ✨ Key Features

* 🪄 Multi-style formatting support (APA / MLA / Chicago)
* 📄 Upload `.docx`, `.pdf`, `.txt`
* 🤖 Multi-agent processing using LangGraph
* 📊 Compliance score generation
* 🔗 Citation-reference validation
* 💾 DOCX export after formatting
* 🌙 Modern React UI with drag-drop upload

---

## 🧠 System Architecture

```mermaid
graph TD
    A[Upload File] --> B(Parser Agent)
    B --> C(Style Loader Agent)
    C --> D(Structure Agent)
    D --> E(Formatter Agent)
    E --> F(Citation Agent)
    F --> G(Scorer Agent)
    G --> H[DOCX Generator]
```

---

## 🤖 Agent Workflow

### 1. Parser Agent (`parser_agent.py`)

Extracts raw text from uploaded files.

### 2. Style Loader Agent (`style_agent.py`)

Loads JSON-based academic style rules.

### 3. Structure Agent (`structure_agent.py`)

Detects:

* headings
* abstracts
* paragraphs
* references

### 4. Formatter Agent (`formatter_agent.py`)

Applies strict formatting transformations.

### 5. Citation Agent (`citation_agent.py`)

Checks citation-reference consistency.

### 6. Scorer Agent (`scorer_agent.py`)

Generates compliance score (0–100).

### 7. Output Generator (`orchestrator.py`)

Builds downloadable DOCX file.

---

## 🧠 DAA / Algorithmic Concepts Used

This project also demonstrates practical **Design and Analysis of Algorithms (DAA)** concepts:

### ✔ Pipeline Decomposition

The formatting problem is broken into independent stages using agent decomposition.

### ✔ Sequential Graph Execution

LangGraph executes nodes in deterministic order, similar to directed acyclic workflow traversal.

### ✔ Hash-based Citation Matching

Citation validation uses efficient lookup structures for reference matching.

### ✔ Rule-Based Parsing Optimization

Style rules are loaded from JSON and applied through structured condition matching.

### ✔ Complexity Reduction via Modular Processing

Instead of reprocessing the entire manuscript repeatedly, each agent transforms only relevant sections.

---

## ⚙️ Technology Stack

### Frontend

* React 19
* Vite
* Tailwind CSS v4
* Framer Motion
* Lucide React

### Backend

* FastAPI
* LangGraph
* Google Gemini API
* Python-docx
* PyPDF2

---

## 🚀 Quick Start

### Clone Repository

```bash
git clone https://github.com/your-username/manuscript-formatter.git
cd manuscript-formatter
```

---

## Backend Setup

```bash
cd backend
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Add API Key

Create `.env`

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

### Run Backend

```bash
uvicorn main:app --reload --port 8000
```

Backend runs on:

```bash
http://localhost:8000
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:

```bash
http://localhost:5173
```

---

## 📖 Usage

1. Select formatting style
2. Upload manuscript
3. Start formatting
4. View compliance report
5. Download formatted DOCX

---

## 📊 Output Includes

* Compliance Score
* Citation Report
* Formatting Logs
* Final DOCX Download

---

## 📄 License

MIT License

---

> ⚠ AI formatting improves speed, but final academic review is always recommended before submission.
