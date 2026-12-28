# Agreement report - Task 3: Label Quality Audit and Clean-Up

Tantuvi Textiles (fictional), inspection and folding department, October 2026.
All numbers come from `label_quality_audit.ipynb`.

## The data in one paragraph

450 training patches, 1050 inspector judgements. A labelled batches 1-9 (450 judgements),
B batches 1-6 (300), C batches 4-9 (300). 299 patches were labelled by two inspectors, 150 by
three, and 1 by one inspector only (patch_0400: A's cell is blank). 900 labels were tapped on a
tablet and 150 were written on a paper sheet and typed later (B in batch 3; A in batches 7 and 8).

## Agreement as recorded

| | |
| --- | --- |
| all inspectors agree | **309 of 450 = 68.7%** |
| they disagree | 141 of 450 = 31.3% |

| pair | patches | Cohen's kappa |
| --- | --- | --- |
| A - B | 300 | 0.798 |
| A - C | 299 | 0.538 |
| B - C | 150 | 0.744 |

Kappa per batch, as recorded (NaN = that pair did not share the batch):

| batch | A-B | A-C | B-C | unanimous |
| --- | --- | --- | --- | --- |
| 1 | 0.73 | | | 80% |
| 2 | 0.89 | | | 92% |
| 3 | 0.85 | | | 90% |
| 4 | 0.77 | 0.79 | 0.79 | 76% |
| 5 | 0.75 | 0.80 | 0.63 | 72% |
| 6 | 0.79 | 0.90 | 0.79 | 80% |
| 7 | | **-0.03** | | **24%** |
| 8 | | **-0.12** | | **14%** |
| 9 | | 0.87 | | 90% |

Every batch sits between 72% and 92% agreement and between 0.63 and 0.90 kappa, except batches
7 and 8, where A and C agree **less than chance**.

---

## Pairwise confusion tables (after rule R1)

Rows = the first inspector's label, columns = the second's; counts only, patches both inspectors
labelled. Rule R1 has already moved A's batches 7-8 labels, so the tables are not distorted by the
shift. Before R1 the A-C table is scattered over all 25 cells (kappa 0.538).

**A vs B** - n=300, kappa 0.798

| A \ B | ok | hole | stain | broken_end | slub |
| --- | --- | --- | --- | --- | --- |
| ok | 108 | 5 | 5 | 2 | 3 |
| hole | 2 | 38 | 4 | 1 | 0 |
| stain | 7 | 2 | 51 | 0 | 1 |
| broken_end | 1 | 1 | 0 | 30 | 2 |
| slub | 2 | 2 | 2 | 3 | 28 |

**A vs C** - n=298, kappa 0.850

| A \ C | ok | hole | stain | broken_end | slub |
| --- | --- | --- | --- | --- | --- |
| ok | 102 | 0 | 4 | 0 | 0 |
| hole | 1 | 41 | 4 | 0 | 0 |
| stain | 15 | 2 | 42 | 0 | 0 |
| broken_end | 0 | 0 | 0 | 40 | 3 |
| slub | 0 | 0 | 0 | 5 | 39 |

**B vs C** - n=150, kappa 0.744

| B \ C | ok | hole | stain | broken_end | slub |
| --- | --- | --- | --- | --- | --- |
| ok | 51 | 0 | 0 | 1 | 1 |
| hole | 4 | 20 | 2 | 1 | 2 |
| stain | 8 | 0 | 16 | 0 | 2 |
| broken_end | 1 | 1 | 0 | 19 | 1 |
| slub | 2 | 0 | 1 | 2 | 15 |

**What the tables say.** The biggest off-diagonal cell in every table is `stain` against `ok`:
A stain / C ok 15, B stain / C ok 8, A stain / B ok 7 - the faint-stain boundary (problem 2).
Next is `slub` against `broken_end`: A slub / C broken_end 5 and A broken_end / C slub 3
(problem 3). The rest are scattered single counts - ordinary disagreement.

---

## Problem 1 - PROCESS: A's paper sheets for batches 7 and 8 were typed one row out

**What it is.** Batches 7 and 8 are the two batches A recorded on a paper sheet (100 labels,
`entry_method = paper sheet, typed later`). The office typed the sheet **one row out**: the label
recorded against a patch is the label of the patch below it. Batch 3 also came from a paper sheet
(B's, 50 labels) and is fine - the mistake is not paper itself, it is how those two sheets were
typed.

**Which patches.** All 100 patches in batches 7 and 8 (patch_0301-patch_0350, patch_0351-patch_0400).

**Evidence.**

1. Agreement collapses exactly in those two batches: unanimous 24% (batch 7) and 14% (batch 8),
   kappa A-C -0.03 and -0.12, against 72-92% and 0.63-0.90 in the other seven batches.
2. Moving A's labels down one row and comparing with C:

   | A's labels moved | batch 7 agreement | batch 8 agreement |
   | --- | --- | --- |
   | as recorded | 24% | 12% |
   | one row down | **92%** | **88%** |
   | two rows down | 29% | 6% |

   After the move: kappa A-C 0.89 (batch 7) and 0.84 (batch 8), unanimous 84.4% overall.
3. The blank cell is the tell: the only empty `label` in the whole log sheet is A's row for
   patch_0400, the last row of batch 8's sheet - the label that fell off the end. After the move,
   patch_0301 and patch_0351 (first rows of the two sheets) are left with C's label only, and
   patch_0400 gets its label back.

**Most likely cause.** Paper sheet typed later, typed one row out of step. Nothing in the images
or in C's labels is wrong.

**Fix - rule R1.** For batches 7 and 8 only: move A's labels down one row (the recorded label for
patch *i* belongs to patch *i+1*). 100 labels affected; **78 house-rule labels change**.

---

## Problem 2 - PEOPLE: faint stains called `ok`

**What it is.** After rule R1, the commonest disagreement is A saying `stain` and C saying `ok`.

**Which patches.** 15 of the 34 A-C disagreements after R1 (7 of them in batch 5).

**Evidence.** The A vs C disagreement table after R1:

| A \ C | ok | stain | hole | slub | broken_end |
| --- | --- | --- | --- | --- | --- |
| stain | **15** | - | 2 | - | - |
| ok | - | 4 | - | - | - |
| hole | 1 | 4 | - | - | - |
| slub | - | - | - | - | 5 |
| broken_end | - | - | - | 3 | - |

Matching the other inspector when they agree: A 94.2% (n=121), B 87.0% (n=131), C 91.9% (n=124).
C is not a careless inspector overall - the miss is concentrated on one boundary: the faint stain.
The model agrees: on the gold set the `stain` class has the lowest recall of all five classes
(0.58 for the house-rule labels), and the 16 patches relabelled on review are mostly faint
stains called ok, or ok called stain.

**Most likely cause.** The guide says "any stain you can see counts as a stain" but gives no
picture of a faint one, so the threshold is left to each inspector.

---

## Problem 3 - PEOPLE: streak direction (`slub` vs `broken_end`)

**Which patches.** 8 of the 34 A-C disagreements after R1: A `slub` / C `broken_end` 5 times, the
other way 3. Also 2 of the 16 relabels on review (patch_0006, patch_0364: bright horizontal streak
labelled `broken_end`; patch_0128, patch_0404: vertical line labelled `slub`).

**Evidence.** The difference is the direction only: `slub` is a bright **horizontal** streak,
`broken_end` a thin dark **vertical** line. On patch_0006 the horizontal streak measure is 35.8
against a `broken_end` median of 8.4, and the vertical streak measure is -10.7 against a
`broken_end` median of -24.5.

**Most likely cause.** Two labels that look alike at a glance; no side-by-side example in the guide.

---

## Problem 4 - PROCESS: the tie-break gives A the deciding vote

**What it is.** The house rule says "if there is a tie, the senior inspector's (A's) label wins".
In the 299 two-inspector patches, a 1-1 tie goes to A, so a single A vote makes the final label.
**107 of the 450 house-rule labels (24%) were decided by a tie.**

**Which patches.** e.g. patch_0134, patch_0005, patch_0027 (A stain, B ok -> `stain`), patch_0221
(A stain, B hole, C ok -> three-way tie -> `stain`). On review none of these four shows a stain:
they were relabelled `ok`.

**Evidence.** After the review, 6 of the 16 relabels are ties that A decided wrongly (5 stains
and 1 broken_end/slub). The tie-break also hides disagreement: a tie looks like a decision.

**Most likely cause.** A rule that resolves a tie by seniority instead of by a second look.

---

## Problem 5 - NOT THE LABELS: blank frames and gold duplicates

**Which patches.**

- 3 near-black frames: patch_0016, patch_0102, patch_0158 (mean 4.0, std 2.6 against a median
  patch mean of 141). Not pictures of cloth; all three were labelled `ok`.
- 6 training patches are pixel-identical to gold patches (md5 of the decoded pixels, not the file
  names): patch_0049 = gold_018, patch_0145 = gold_019, patch_0146 = gold_052, patch_0261 =
  gold_053, patch_0285 = gold_077, patch_0446 = gold_096. Their labels agree with gold, so they
  leak the answer into training.
- The blank label cell for patch_0400 (A, batch 8, paper sheet) - part of problem 1.

**Fix.** All 9 removed from training; the gold set is not changed. No duplicates inside train and
none inside gold.

---

## Per-inspector accuracy against the gold set

The only training patches with a trusted label are the 6 that also appear in the gold set (found
by pixel hash, problem 5). Each inspector's label on those patches against the gold label:

| training patch | gold patch | gold label | A | B | C |
| --- | --- | --- | --- | --- | --- |
| patch_0049 | gold_018 | ok | ok | ok | - |
| patch_0145 | gold_019 | ok | ok | **hole** (wrong) | - |
| patch_0146 | gold_052 | ok | ok | ok | - |
| patch_0261 | gold_053 | hole | hole | hole | hole |
| patch_0285 | gold_077 | ok | ok | ok | ok |
| patch_0446 | gold_096 | stain | stain | - | stain |

| inspector | gold patches labelled | correct | percent |
| --- | --- | --- | --- |
| A | 6 | 6 | 100% |
| B | 5 | 4 | 80% |
| C | 3 | 3 | 100% |

14 judgements, 13 correct. The one miss is B calling patch_0145 `hole` where gold says `ok`.
6 patches are too few to rank the inspectors; the fuller check is the majority comparison
above (A 94.2%, B 87.0%, C 91.9%).

## What changed, and what it was worth

| | before | after |
| --- | --- | --- |
| unanimous | 68.7% | 84.4% |
| kappa A-C | 0.538 | 0.850 |
| kappa A-B | 0.798 | 0.798 |
| kappa B-C | 0.744 | 0.744 |
| training patches kept | 450 | 441 |

- 100 labels moved by rule R1 (78 house-rule labels changed)
- 16 labels relabelled on review (of the 60 lowest-confidence patches)
- 9 patches removed (3 blank frames, 6 gold duplicates)

On the 120-patch gold set (used once, at the end, with the same logistic regression each time):

| label set | patches | macro-F1 | stain recall | slub recall |
| --- | --- | --- | --- | --- |
| (a) house rule, as recorded | 450 | 0.868 | 0.58 | 0.78 |
| (b) unanimous only, as recorded | 309 | 0.918 | 0.63 | 0.94 |
| (c) cleaned | 441 | **0.936** | 0.74 | 1.00 |

Full per-class recall: `results_gold.csv`.
