# NLP Assignment 2 — Fallacy Detection with Open-Source LLMs

Multi-label fallacy detection on the **MAFALDA** benchmark with open-source LLMs. Given a text, the models say which fallacy categories it contains (`credibility`, `emotion`, `logic`), or `none`. No model is trained: we only use zero-shot and few-shot prompting.

The project covers all core tasks and three bonus extensions: prompt tuning, inference through a public API (Gemma), and Level 2 classification (23 fine-grained fallacy types).

## Repository Structure

- `Assignment2_Fallacy_Detection.ipynb` — Colab notebook with the full pipeline, the results, and the error analysis.
- `Assignment2-2627.ipynb`, `Assignment2-2627.slides.html` — Assignment description.
- `requirements.txt` — Python dependencies.

## Main Results

Macro F1 on the 156 texts of `a2_test.csv`, with the official prompt. Few-shot uses 8 examples.

| Model | Zero-shot | Few-shot |
|---|---|---|
| Gemma 4 26B-A4B (API) | **0.612** | **0.598** |
| Qwen3-8B | 0.469 | 0.569 |
| Qwen3-4B | 0.470 | 0.533 |
| Mistral-7B-Instruct-v0.3 | 0.428 | 0.500 |
| Phi-4-mini | 0.474 | 0.485 |
| Villanova2-2B | 0.324 | 0.323 |

All models always answer in a valid format (fail-ratio 0). The error analysis focuses on Qwen3-8B and Mistral-7B, whose main weakness is finding fallacies in texts that contain none.

## How to Run

The notebook is designed for Google Colab. The local models run in 4-bit on a single GPU.

1. Add your Hugging Face token to the Colab Secrets as `HF_TOKEN`.
2. To run the Gemma section, also add `GEMINI_API_KEY`. Without it, the section is skipped.
3. Set `cache_only_replay` in the `CONFIG` dictionary (Section 0):
   - `True` reads the predictions already saved on Google Drive. It needs access to the shared folder, but no GPU.
   - `False` runs the models for every missing prediction and needs a GPU. Use this option if you do not have access to the shared folder.
4. Run all cells. The dataset is downloaded automatically if it is missing.

## Shared Google Drive Folder

Predictions and metrics are stored on Google Drive, so that team members share the same results. The notebook also writes to this folder, so **Editor** access is required.

1. Open the shared folder `NLP_Assignment2_Shared`.
2. Select **Organize** → **Add shortcut** and place it directly in **My Drive**.
3. Check that the folder has this layout:

```text
MyDrive/NLP_Assignment2_Shared/
├── data/       # a2_test.csv and demonstrations.csv
├── runs/       # One folder per experiment: config, predictions, and metrics
└── analysis/   # Leaderboards, figures, and error analysis tables
```

If the shortcut is missing, the notebook creates a new empty folder with the same name and does not find the saved predictions.
