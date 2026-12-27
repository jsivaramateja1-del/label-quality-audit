# Memo to the quality head

**Re: the 450 training patches - what is wrong with the labels**

The labels are the problem, not the model.

## What went wrong

1. **A paper sheet typed one row out.** Batches 7 and 8 were written by inspector A on paper and typed later. Every label on those two sheets sits one row above its patch: agreement between A
   and C was 24% and 14%, and moving A's labels down one row takes it to 92% and 88%. 100 labels
   were wrong and 78 final labels changed.
2. **Faint stains called ok.** After that fix, 15 of the 34 A-C disagreements are A saying stain
   and C saying ok. A tie goes to A, so one A vote can make a label: 107 of the 450 final labels
   (24%) were decided by a tie.
3. **Not labels at all.** Three patches are blank frames and six training patches are pixel
   copies of gold patches. All nine were removed.

## How much it hurt

On the 120-patch gold set the house-rule labels score 0.868 macro-F1, with stain recall 0.58.
The cleaned labels score 0.936, stain recall 0.74, slub recall 1.00. Keeping only unanimous patches gives 0.918 and throws away 141.

## Three changes

1. Number every row on a paper sheet and have the typist check the first and the last row before
   saving; no paper above 20 patches.
2. Put a picture of a faint stain in the guide, with the test "a soft grey area you can see at 2x
   is a stain", and give the new inspector 20 check patches a month.
3. Replace "tie goes to A" with "tie goes to a second look", and review the model's 60
   lowest-confidence patches every month.
