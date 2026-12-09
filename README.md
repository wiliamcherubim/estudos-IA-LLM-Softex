🌎 **Language:** English | [Português (Brasil)](./README.pt-br.md)

# AI & LLM Study Group - Softex Campinas

This repository contains hands-on projects, experiments, and evaluations developed during the AI & LLM study program at Instituto Núcleo Softex (Campinas, Brazil).

## 📁 Repository Structure

- `P0/`: First end-to-end LLM workflow (Automated Action Item Extraction from meeting transcripts).
- `P1/`: AI feasibility analysis, technical memo, and structured prompt testing.
- `requirements.txt`: Python dependencies required to run the projects.

---

## 🚀 P0 — First End-to-End LLM Workflow

### Problem Overview

**Problem:** Automatically identify and extract structured action items (tasks, owners, and deadlines) from raw meeting transcripts.  
**Driving Question:** How can we build a language model workflow to solve a real-world problem from scratch, without relying on step-by-step tutorials?

### 🛠️ How to Run the Project

#### 1. Prerequisites

Make sure you have Python installed on your machine (Python 3.10+ recommended).

#### 2. Install Dependencies

Install the required packages using the requirements file:

```bash
pip install -r requirements.txt
```

#### 3. Credential Configuration (Security)

This project uses the Google Gemini API and follows security best practices to protect API keys:

1. Create a `.env` file in the root directory of the project.
2. Add your API key generated via Google AI Studio as follows:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```
   _(The `.env` file is properly listed in `.gitignore` to prevent credential leaks.)_

#### 4. Run the Script

To execute the application and view the extracted action items in your terminal, run:

```bash
python P0/app.py
```

---

## 🚀 P1 — AI Feasibility Analysis, Technical Memo & Prompt Testing

Evaluation of LLM feasibility, edge-case prompt testing, and technical documentation ([Watch the demo video](https://youtu.be)).
