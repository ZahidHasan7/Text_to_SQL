# SCoT: Structured Chain-of-Thought Prompting for Text-to-SQL

> Research code for a two-person undergraduate thesis (SUST) and a manuscript in preparation: Structured Chain-of-Thought (SCoT) prompting for Text-to-SQL, compared with four other prompting methods on the Spider benchmark.

---

## Overview

This repository contains the code for the manuscript in preparation:

> **"The Role of Structure in Reasoning: A Comparative Evaluation of Structured Chain-of-Thought Prompting for Text-to-SQL with Modern Language Models"**  
> Evaluated on the **Spider** benchmark (Cross-Domain Text-to-SQL)  
> Metric: **Execution Accuracy (EX)**

The codebase includes:
- A unified LLM pipeline supporting **OpenRouter**, **Gemini**, and **OpenAI** models via a single API
- Preparation of the full **Spider dev set** (1,034 questions)
- Automated **data integrity checks** (see [Known Limitations](#data-integrity-and-known-limitations) for what they do not cover)
- Five evaluation methods: **SCoT**, **CoT**, **Standard**, **QDecomp**, **QDecomp-InterCol**
- Complete **experiment logging and audit trail** for journal reproducibility

---

## Results

Execution accuracy on all 1,034 Spider dev questions (from [overall_accuracy_summary.md](overall_accuracy_summary.md)):

| Method | Gemini 2.5 Flash | Claude Haiku 4.5 | Llama 3.3 70B | GPT-4o-mini |
|---|---:|---:|---:|---:|
| Standard | 76.11% | 72.82% | 73.31% | **71.08%** |
| CoT | 73.89% | 69.83% | 68.28% | 65.86% |
| QDecomp | **77.76%** | 72.34% | 73.02% | 69.73% |
| QDecomp-InterCol | 77.47% | **73.89%** | **75.44%** | 70.70% |
| SCoT | 77.47% | 67.89% | 64.80% | 54.64% |

SCoT came level with the best simpler method on Gemini 2.5 Flash and trailed it on the other three models. The [ablation report](ablation_study_report.md) gives 65.96% for full SCoT with GPT-4o-mini, higher than the 54.64% above; the difference has not been explained yet.

The thesis reported 84.33% for SCoT against 75.17% for the best baseline (Gemini 2.5 Pro, first 600 dev questions). Those prompts included examples from dev-set databases, and the gain did not appear in the full runs on other models. Treat it as a historical result. The thesis report and slides in this repository still show the original numbers.

---

## Repository Structure

```
.
├── utils_llm.py              # Unified LLM API (OpenRouter + Gemini + OpenAI, retry, cache)
│
├── 01_data_split.py          # Spider dev set preparation + audit manifest
├── 02_leakage_tests.py       # Automated data integrity checks
├── 03_run_scot.py            # SCoT (Structured Chain-of-Thought) runner  ← Main Method
├── 03_run_standard.py        # Standard prompting baseline
├── 03_run_cot.py             # Chain-of-Thought baseline
├── 03_run_qdecomp.py         # Question Decomposition baseline
├── 03_run_qd_intercol.py     # QDecomp + Inter-Column baseline
├── 04_evaluation.py          # Execution Accuracy evaluator + experiment log
│
├── utils_gemini_rest.py      # Backward-compatible wrapper that delegates to utils_llm.py
├── openai_gpt/               # Legacy OpenAI utilities (kept for reference)
│
├── diagrams/                 # Architecture and result figures
├── main.tex                  # LaTeX journal paper source
│
├── Thesis_Report_*.pdf       # Original thesis report
├── Exploring Chain of Thought*.pdf  # Reference paper (Tai et al., EMNLP 2023), not this work
├── QUICK_START_GUIDE.md      # Setup and run instructions
└── requirements.txt          # Python dependencies
```

> **Note:** `data/` (Spider dataset) and `runs/` (experiment outputs) are excluded from the repository due to size. See setup instructions below.

---

## Experimental Setup

| Parameter | Value |
|---|---|
| Dataset | Spider Dev Set |
| Evaluation Examples | 1,034 |
| Random Seed | 42 |
| Metric | Execution Accuracy (EX) |
| Primary Model | OpenRouter model selected via `OPENROUTER_MODEL` |
| Baseline Model | OpenRouter, Gemini, or OpenAI depending on `LLM_PROVIDER` |
| SQLite Timeout | 10 seconds per query |

---

## Setup

### 1. Clone the Repository
```bash
git clone https://github.com/ZahidHasan7/Text_to_SQL.git
cd Text_to_SQL
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Download the Spider Dataset
Download from [Yale Spider](https://yale-seas.github.io/spider/) and place it as:
```
data/
└── spider/
    ├── dev.json
    ├── dev_gold.sql
    ├── tables.json
    └── database/
```

### 4. Configure API Keys
Create a local `.env` file in the project root. The recommended setup uses a single OpenRouter API key:
```env
# Recommended: OpenRouter
OPENROUTER_API_KEY=your_openrouter_api_key_here
OPENROUTER_MODEL=google/gemini-2.5-pro

# Optional: force OpenRouter explicitly if you want to override auto-detection
LLM_PROVIDER=openrouter

# Legacy direct providers are still supported if you explicitly configure them:
# GEMINI_API_KEY=your_gemini_api_key_here
# OPENAI_API_KEY=your_openai_api_key_here
```

> **Important:** `.env` is local only and must not be committed to GitHub. The repository includes `.env.example` as a placeholder template, not a secret-bearing file.

The active LLM path is:

`runner -> utils_gemini_rest.py (legacy compatibility only, where used) -> utils_llm.py -> OpenRouter`

For OpenRouter, you only need to change `OPENROUTER_MODEL` to switch models. No Python source changes are required.

---

## Running the Experiment

Execute the pipeline in order:

```bash
# Step 1: Prepare the dataset (writes runs/spider_full/my_test_set.json)
python 01_data_split.py

# Step 2: Validate data integrity (must pass all 6 tests)
python 02_leakage_tests.py

# Step 3: Run the SCoT method (main contribution)
python 03_run_scot.py

# Step 3b: Run baselines (optional, for comparison)
python 03_run_standard.py
python 03_run_cot.py
python 03_run_qdecomp.py
python 03_run_qd_intercol.py

# Step 4: Evaluate all methods
python 04_evaluation.py
```

---

## Output Files

After running the full pipeline, the following audit trail files are generated in `runs/spider_full/`:

| File | Description |
|---|---|
| `split_manifest.json` | Dataset split details: seed, counts, DB distribution |
| `leakage_test_log.json` | Results of the 6 integrity checks (A–F) |
| `predicted_scot_*.sql` | Per-item SQL predictions from each method |
| `eval_report__<method>.csv` | Per-question breakdown: match, SQL, result rows |
| `eval_summary.csv` | Cross-model EX accuracy comparison table |
| `experiment_log.json` | Full evaluation protocol + final results |

---

## Data Integrity and Known Limitations

**Some few-shot examples overlap the evaluation set.** Every method is evaluated on the Spider dev set, but not every in-context example comes from outside it:

- The thesis prompts used dev-set databases, including `tvshow`, `concert_singer` and `dog_kennels`.
- The August 2026 replacements in `03_run_scot.py` use five databases. `department_management` and `flight_1` are not in the dev set, but **`employee_hire_evaluation`, `car_1` and `world_1` are**. Together those three cover 250 of the 1,034 questions. They are labelled `(TRAIN)` inside the prompt text, which is incorrect.
- The QDecomp and QDecomp-InterCol prompts use a table from `tvshow`, also in the dev set.

The prompts are left unchanged so that the code still matches the reported runs. All few-shot methods need new examples and a rerun before firm conclusions are drawn.

`02_leakage_tests.py` checks for duplicate questions, test set size, required fields, missing databases, empty gold SQL and a split manifest. Despite its name, it does **not** check whether few-shot examples overlap the evaluation databases.

---

## Requirements

```
requests
python-dotenv
```

> Python 3.10+ recommended. SQLite is part of the Python standard library.

---

## Citation

If you use this code, please cite:

```bibtex
@unpublished{scot_texttosql_2026,
  title   = {The Role of Structure in Reasoning: A Comparative Evaluation of Structured Chain-of-Thought Prompting for Text-to-SQL with Modern Language Models},
  author  = {[Authors]},
  note    = {Manuscript in preparation},
  year    = {2026}
}
```