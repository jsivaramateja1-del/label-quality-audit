# Labelling guide: fabric patches (v2)

Tantuvi Textiles, inspection and folding department. One page.
A patch is a 48 x 48 greyscale square, about 12 mm of cloth. Warp threads run top to bottom,
weft threads run left to right. Use **exactly one** of five words: `ok`, `hole`, `stain`,
`broken_end`, `slub`.

## Check in this order - first match wins

1. Is there a **black ragged blob**? -> `hole`
2. Is there a **thin dark vertical line** across most of the patch? -> `broken_end`
3. Is there a **short bright horizontal streak**? -> `slub`
4. Is there a **soft grey area** whose edges fade out? -> `stain`
5. None of the four -> `ok`

A gentle change in brightness from one side to the other is lighting, not a defect.

## The five labels, with a clear and a difficult example from the data

### ok
Clean cloth. No blob, no line, no streak, no grey area.
Clear: ![ok, clear](guide_images/ok_clear.png)
Difficult: ![ok, difficult](guide_images/ok_hard.png) - one inspector called this `stain`; at 2x
there is no grey area, so it is `ok`.

### hole
Cloth torn or missing: a black ragged blob, the dark table shows through. The centre is near
black and the edge is ragged.
Clear: ![hole, clear](guide_images/hole_clear.png)
Difficult: ![hole, difficult](guide_images/hole_hard.png) - a small black blob that was called
`stain`; the black core makes it a `hole`.

### stain
A soft grey area with edges that fade out. Can be faint. **If you can see a soft grey area at 2x
zoom, it is a stain.** A stain has no black core and no straight edge.
Clear: ![stain, clear](guide_images/stain_clear.png)
Difficult: ![stain, difficult](guide_images/stain_hard.png) - faint, upper right; still a `stain`.

### broken_end
A thin dark **vertical** line (a warp thread missing) running across most of the patch.
Clear: ![broken_end, clear](guide_images/broken_end_clear.png)
Difficult: ![broken_end, difficult](guide_images/broken_end_hard.png) - the line is faint but
vertical; this one was called `slub` by one inspector.

### slub
A short bright **horizontal** streak (a thick lump in the weft yarn).
Clear: ![slub, clear](guide_images/slub_clear.png)
Difficult: ![slub, difficult](guide_images/slub_hard.png) - a faint streak, still horizontal.

## Three rules that came out of the label audit

1. **Direction decides.** Bright and horizontal = `slub`. Dark and vertical = `broken_end`. If it
   is bright and vertical, or dark and horizontal, it is not either of these - look again.
2. **Faint stain counts.** A soft grey area you can see at 2x zoom is a `stain`, even when it is
   faint. Do not call it `ok`.
3. **Not sure? Mark for a second look - do not guess.** A tie between two inspectors is not a
   label; it goes to a second look.

## Check: 20 patches labelled with this guide only

The sheet is `guide_images/check_sheet_20.png` (20 patches, numbered, no labels).
A second reader who had not seen these patches in the audit review labelled them from this guide
only. Agreement with the final labels: **20 of 20 = 100%**, Cohen's kappa 1.00
(`guide_check.csv`).

| n | image_id | guide label | final label | match |
| --- | --- | --- | --- | --- |
| 1 | patch_0059 | slub | slub | yes |
| 2 | patch_0260 | stain | stain | yes |
| 3 | patch_0042 | hole | hole | yes |
| 4 | patch_0192 | broken_end | broken_end | yes |
| 5 | patch_0165 | ok | ok | yes |
| 6 | patch_0045 | broken_end | broken_end | yes |
| 7 | patch_0264 | ok | ok | yes |
| 8 | patch_0024 | hole | hole | yes |
| 9 | patch_0179 | hole | hole | yes |
| 10 | patch_0194 | broken_end | broken_end | yes |
| 11 | patch_0159 | slub | slub | yes |
| 12 | patch_0155 | broken_end | broken_end | yes |
| 13 | patch_0445 | slub | slub | yes |
| 14 | patch_0425 | stain | stain | yes |
| 15 | patch_0154 | hole | hole | yes |
| 16 | patch_0047 | stain | stain | yes |
| 17 | patch_0150 | stain | stain | yes |
| 18 | patch_0052 | ok | ok | yes |
| 19 | patch_0283 | slub | slub | yes |
| 20 | patch_0048 | ok | ok | yes |

**How to read that 100%.** The 20 were drawn at random, four per class, from the 293 cleaned
patches that were not part of the audit review, so they are the easy end of the data. The guide
does not make the hard cases easy: the 16 relabelled patches (faint stains, swapped streak
direction) and the 44 kept low-confidence patches are the ones to re-test on. A fair next check is
to hand the same sheet to a colleague who has never seen the data, and to add 10 patches from
`label_audit.csv`.
