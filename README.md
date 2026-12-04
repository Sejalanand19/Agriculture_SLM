Agriculture SLM Assignment

## Project objective
Build a small language-model prototype for classifying farmer queries into:
- Crop
- Query category
- Specific entity

## Dataset
Source: Omegaindebt/Kisan_Call_Centre_Transcripts (Hugging Face)
Download date: 2026-12-02
Original records: 1,000,000
After removing missing query/answer rows: 983,716
After exact duplicate removal: 982,641

License status: Not independently verified. Confirm the dataset license before redistribution.

## Files
- kcc_cleaned.csv: cleaned dataset
- train.csv: training split
- validation.csv: validation split
- test.csv: test split
- Task1_metrics.csv: previously measured evaluation metrics
- PROJECT_REPORT.md: experiment report
- MODEL_CARD.md: model limitations and intended use

## Model experiment
Base model: Qwen/Qwen2.5-0.5B-Instruct
LoRA rank: 8
Training subset: 5,000 examples
Validation subset: 500 examples
Epochs: 1
Training steps: 625
Peak GPU memory reported: 3.43 GB

IMPORTANT: The trained adapter files could not be recovered into this submission folder.
The model is therefore not currently runnable from this package.

## Reproducibility
The original Colab notebook and trained adapter are not included in this recovered package.
Do not treat this folder as a complete reproducible model release.
