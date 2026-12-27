# Task 3: Label Quality Audit and Clean-Up

Tantuvi Textiles (fictional), inspection and folding department, October 2026.

450 training patches of finished cloth, 1050 inspector judgements (three inspectors), and a gold
set of 120 patches labelled by the quality head. This repo audits the labels, finds what is wrong
with them and why, fixes what can be fixed, and measures the effect on the gold set.

## Results - the same model on three label sets, scored once on the gold set

Model: standardised logistic regression on the 19 `patch_features` features, fitted once per
label set. Gold set (120 patches) used only here, at the end.

| label set | patches | macro-F1 | ok | hole | stain | broken_end | slub |
| --- | --- | --- | --- | --- | --- | --- | --- |
| (a) house-rule labels, as recorded | 450 | 0.868 | 1.00 | 1.00 | 0.58 | 0.80 | 0.78 |
| (b) only patches where every inspector agreed, as recorded | 309 | 0.918 | 1.00 | 1.00 | 0.63 | 0.90 | 0.94 |
| (c) cleaned labels | 441 | **0.936** | 0.98 | 1.00 | 0.74 | 0.90 | 1.00 |

(columns after macro-F1 are per-class recall; `results_gold.csv` has the same numbers)

## What was wrong with the labels

1. **Process - a paper sheet typed one row out.** A's batches 7 and 8 were typed one row out:
   agreement with C was 24% and 14% (kappa -0.03, -0.12); moving A's labels down one row gives
   92% and 88%. 100 labels affected, 78 house-rule labels changed. Fixed by rule R1.
2. **People - faint stains called `ok`** (15 of the 34 A-C disagreements after R1), and
   **streak direction swapped** (`slub` vs `broken_end`, 8 disagreements). 16 labels relabelled
   after reviewing the 60 lowest-confidence patches.
3. **Process - the tie-break.** A tie goes to A, so 107 of 450 final labels (24%) were decided by
   one A vote.
4. **Not labels at all.** 3 blank frames and 6 training patches that are pixel copies of gold
   patches - 9 patches removed from training (the gold set is untouched).

Agreement as recorded: 68.7% unanimous (309/450); kappa A-B 0.798, A-C 0.538, B-C 0.744.
After rule R1: 84.4% unanimous; kappa A-C 0.850. Full evidence in `agreement_report.md`.

## Files

| file | what it is |
| --- | --- |
| `label_quality_audit.ipynb` | the whole audit, saved with outputs visible |
| `agreement_report.md` | kappa per inspector pair, per batch, pairwise confusion tables (A-B, A-C, B-C), and each problem with its evidence |
| `label_audit.csv` | one row per patch reviewed or removed (157 rows): labels given, house rule, model suggestion and confidence, final label, action, reason |
| `clean_labels.csv` | `image_id`, `final_label` for the 441 training patches kept |
| `flagged_contact_sheet.png` | the 60 lowest-ranked patches with the given label and the model's suggestion |
| `results_gold.csv` | the table above |
| `memo.md` | one-page memo to the quality head (294 words) |
| `labelling_guide.md` | the one-page guide, with pictures and the 20-patch check |
| `guide_images/` | clear and difficult example patches, and the 20-patch check sheet |
| `guide_check.csv` | the 20-patch agreement (20/20, kappa 1.00) |

## How to run the notebook

In Google Colab: upload `torodo-ai-machine-learning-task-3.zip`, uncomment the two `unzip` / `%cd`
lines in the setup cell, run all. Locally: run it from the kit folder (it needs `annotations.csv`,
`gold_labels.csv`, `images/`, `patch_features.py`). The 570 kit patches are not committed - the
repo holds the audit outputs and the 11 guide images only.

## History

- `8fbec84` - Task 3: Label Quality Audit and Clean-Up (first submission)
- `e076086` - add the pairwise confusion tables (A-B, A-C, B-C) after rule R1
- last commit - README: point to the confusion tables and record the history
