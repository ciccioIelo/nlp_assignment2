# NLP Assignment 2 — Fallacy Detection with Open-Source LLMs

Multi-label fallacy detection on the **MAFALDA** benchmark using quantized open-source LLMs (zero-shot and few-shot prompting), extended with prompt tuning, public API inference, and Level 2 fine-grained classification.

## Repository Structure

- `Assignment2_Fallacy_Detection.ipynb` — Self-contained Colab notebook implementing all core tasks and bonus extensions.
- `requirements.txt` — Python dependencies for Google Colab.
- `.gitignore` — Excludes local artifacts, checkpoints, and credentials.

## Shared Google Drive Setup

All datasets and experiment logs are stored on Google Drive to keep results synchronized across team members without polluting Git history.

1. Locate the shared folder `NLP_Assignment2_Shared` in **Shared with me**.
2. Right-click → **Organize** → **Add shortcut to Drive** → place it in the root of **My Drive**.
3. Ensure the following directory layout exists:
   ```text
   MyDrive/NLP_Assignment2_Shared/
   ├── data/
   │   ├── a2_test.csv
   │   └── demonstrations.csv
   ├── runs/        # Auto-generated, one immutable folder per run_id
   └── exports/     # Aggregated leaderboards and tables