# ⚖️ Multi-Agent AI Copyright Investigation Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![RAG Architecture](https://img.shields.io/badge/Architecture-LangChain%20%7C%20RAG-indigo.svg)](#architecture)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-emerald.svg)](#features)

An advanced Multi-Agent AI system designed to analyze, detect, and investigate potential copyright violations across text documents, source code, images, and manuscripts. Powered by a collaborative 7-agent architecture and Retrieval-Augmented Generation (RAG).

![Dashboard Banner](hero.jpg)

---

## 🌟 Key Features

- **🧠 7 Collaborative Autonomous Agents**: Specialized agents for Content Understanding, RAG Vector Search, Similarity & AST Code Clone Detection, Citation Verification, Statutory Legal Audit, Risk Assessment, and Report Generation.
- **🔍 Side-by-Side Passage Diff**: Real-time visual comparison highlighting exact matches in **Red** and paraphrased passages in **Yellow**.
- **📚 Interactive RAG Vector DB Manager**: Add custom reference texts, literature, or code repositories to the index on the fly.
- **🛡️ 5-Tier Infringement Risk Matrix**: Quantitative 0-100 risk score and classification (**Very Low**, **Low**, **Medium**, **High**, **Critical**).
- **⚖️ Statutory Legal Analysis**: Automatically applies **17 U.S.C. § 107 (Fair Use 4-Factor Test)**, Creative Commons guidelines, and GPL/copyleft rules.
- **📄 Formatted Markdown & PDF Exporter**: One-click report generator for legal teams and researchers.
- **📊 Presentation Included**: Includes an interactive 10-slide presentation deck (`presentation.html`) and PowerPoint (`.pptx`).

---

## 🏗️ Multi-Agent Architecture

```mermaid
graph TD
    UserUpload[Input Document / Code] --> Agent1[1. Content Understanding Agent]
    Agent1 --> Agent2[2. Retrieval Agent - RAG Vector DB]
    Agent2 --> Agent3[3. Similarity & AST Code Clone Agent]
    Agent3 --> Agent4[4. Citation Verification Agent]
    Agent3 --> Agent5[5. Statutory Legal Knowledge Agent]
    Agent4 & Agent5 --> Agent6[6. Risk Assessment Agent]
    Agent6 --> Agent7[7. Report Generation Agent]
    Agent7 --> Report[Structured Markdown Report & PDF]
```

---

## 🚀 Quick Start (Local Run)

No complex installations required! Run directly in any modern browser:

### Option 1: Direct File Opening
Double-click `index.html` to run 100% locally.

### Option 2: Python Localhost Dev Server
```bash
python -m http.server 8000
```
Open **[http://localhost:8000](http://localhost:8000)** in your browser.

---

## 📂 Project Structure

```
├── index.html            # Main Web Application Interface
├── app.js                # 7-Agent RAG Orchestration & Similarity Engine
├── styles.css            # Dark Glassmorphism Design System
├── hero.jpg              # Dashboard Banner Graphic
├── presentation.html     # Interactive 10-Slide Web Presentation
├── make_ppt.py           # Python PowerPoint Generator Script
├── Copyright_Investigation_Assistant_Presentation.pptx # Generated PPTX Presentation
└── .gitignore            # Git Ignore Rules
```

---

## 🔒 Privacy & Legal Disclaimer

- **100% Client-Side Privacy**: All processing runs locally in your browser.
- **Non-Legal Authority**: This tool provides evidence-based analysis and similarity metrics. It does not provide binding legal advice. Consult a qualified copyright attorney for final clearance.
