# Agriculture SLM Assignment — Project Report

## 1. Objective
The project explores a small language-model approach for understanding farmer queries.
Task 1 maps a farmer query to structured JSON containing crop, query_category and
specific_entity.

## 2. Dataset and preprocessing
Dataset: Omegaindebt/Kisan_Call_Centre_Transcripts (Hugging Face).
Download date: 2 December 2026.
The original dataset contained 1,000,000 rows.

Rows with missing query or answer were removed: 983,716 rows remained.
Exact duplicate rows removed: 1,075.
Final cleaned dataset: 982,641 rows.

The dataset fields Crop, Category and QueryType were mapped to crop,
query_category and specific_entity. These are dataset-derived labels and were
not independently human-verified. Dataset license has not yet been independently
verified and must be checked before redistribution.

## 3. Model and training
Base model: Qwen/Qwen2.5-0.5B-Instruct.
Fine-tuning method: LoRA.
LoRA rank: 8; alpha: 16; dropout: 0.05.
Training subset: 5,000 rows; validation subset: 500 rows.
Epochs: 1; steps: 625.
Reported training loss: approximately 0.1818.
Reported validation loss: approximately 0.1806.
Reported peak GPU memory: 3.43 GB on a Tesla T4.

The adapter was previously saved during the experiment, but its files could not
be recovered into this submission folder. Therefore, model inference cannot
currently be reproduced from this recovered package.

## 4. Evaluation
The prepared test split contained 3,000 rows. Exact normalized query overlap
was found between splits: train-test 169, train-validation 136 and
validation-test 20.

To reduce exact-query leakage, test rows overlapping with train or validation
were excluded. The resulting clean test contained 1,755 rows; 1,245 rows
were removed.

Clean-test results:
- Crop accuracy: 0.6632
- Crop macro-F1: 0.2064
- Query-category accuracy: 0.7014
- Query-category macro-F1: 0.3692

Original-test results:
- Crop accuracy: 0.7120
- Crop macro-F1: 0.1938
- Query-category accuracy: 0.7397
- Query-category macro-F1: 0.3558

The clean test evaluation contained Roman-script queries only (1,755).
Native-script and mixed-language performance was not evaluated. Exact normalized
query filtering does not prove the absence of semantic or near-duplicate leakage.

## 5. Safety and limitations
Task 2 groundedness and abstention evaluation is incomplete.
The 100-item human-reviewed test set is not complete.
Restricted chemical verification against the CIB list is pending.
The 7B–14B baseline comparison is incomplete.
CPU tokens/second and 4-bit/8-bit deployment have not been verified.
Offline operation has not been verified.
Dataset license verification and semantic near-duplicate checks are pending.

This is an experimental Task 1 prototype, not a validated farmer-facing advisory
system. It must not be used to recommend pesticide doses, chemical concentrations,
pre-harvest intervals, veterinary treatment, human medical treatment or financial
decisions. Farmers should be directed to a KVK or Kisan Call Centre for
authoritative advice.

## 6. Submission recovery status
The cleaned dataset and train/validation/test CSV files were recovered into the
FINAL_SUBMISSION folder. The trained adapter, original notebook, prediction
files and earlier documentation were not found in the current Drive/runtime.
This report records the available experiment results but does not replace those
missing artifacts.


## 7. Simple Majority-Class Baseline

A majority-class baseline was evaluated on the available 87,919-row test split.

| Task | Majority prediction | Accuracy | Macro-F1 |
|---|---|---:|---:|
| Crop | Others | 0.409172 | 0.001341 |
| Category | Others | 0.407898 | 0.025193 |

This baseline predicts the most frequent training class for every test query.
These results cannot be directly compared with the earlier fine-tuned model
results because the test splits and evaluation sizes differ.
