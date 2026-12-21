# Research plan

Written on 2026-12-21, after checking the data and before any model was trained. Changes after that date are listed at the end, with the reason.

## Question

JPL's HiRISE landmark dataset asks which of eight terrain classes a 227 x 227 crop of a Mars orbital image shows. The published
classifier, HiRISENet (AlexNet, fine-tuned), reached 92.8% accuracy on the official test set, where always answering "other" gives 81.1%.
How much better is a modern pretrained network, measured fairly, and how much of any test score comes from places the model has
already seen?

## Data

HiRISE labeled data set v3.2 (Doran, Dunkel, Lu and Wagstaff, Zenodo, doi:10.5281/zenodo.4002935, CC BY 4.0). Label files checked
by MD5: `labels-map-proj_v3_2.txt` 95a5abf8e73694fcae4397bcdfee0296, `labels-map-proj_v3_2_train_val_test.txt`
f06458bd0f6484ba249c7177a4b04545, `landmarks_map-proj-v3_2_classmap.csv` b9dc125718046bf2db4d7df8ab24f602.

Known before training, from the label files, the file names and the PDS footprints only:

- 64,947 images: 10,815 original landmarks from 232 HiRISE source images, plus six copies (three rotations, two flips, one brightness
  change) of 9,022 of them. A copy's file name is the original's name with `-r90`, `-r180`, `-r270`, `-fh`, `-fv` or `-brt`.
- Originals per class: other 8,802, crater 794, swiss cheese 298, slope streak 267, bright dune 250, dark dune 166, spider 164,
  impact ejecta 74.
- The official split has 6,997 training, 2,025 validation and 1,793 test originals. The test set has no copies. The split file has
  67,810 rows because 2,863 training rows appear twice: the authors up-sampled their second labelling campaign by two.
- No landmark and no source image appears in two splits. The copies do not leak.
- Always answering "other" is right on 1,482 of 1,793 test originals (82.7%). The paper reports 81.1% for this baseline; the
  difference is not explained yet.
- The test set is thin where it matters. Its 16 bright dune, 42 swiss cheese and 42 spider landmarks each come from **one** source
  image. Its 7 impact ejecta come from 5.
- HiRISE photographs some places many times. I fetched the footprint of every source image from the PDS Orbital Data Explorer
  (`data/footprints.csv`) and intersected them (`data/overlaps.csv`): 39 pairs overlap, 12 of them across splits. In 11 of the 12
  pairs the smaller footprint is at least 94% covered by the other image.
- **All 16 test bright dunes and all 42 test swiss cheese landmarks come from sites that the training set also covers**: two
  images of a north polar dune field that overlap a training image by 98% and more than 99%, and one south polar image that overlaps a
  training image by 19%. 64 validation landmarks (28 spider, 16 swiss cheese, 13 impact ejecta, 7 dark dune) are in the same position.
- Merging overlapping footprints gives 211 sites. Bright dune occurs at 5 sites, spider at 9, dark dune at 17.

## Two evaluations

1. **Official test**, for comparison with HiRISENet. Uncertainty by bootstrap over the 30 test source images (2,000 resamples), not over
   landmarks, because landmarks of one image are not independent.
2. **Leave-site-out cross-validation** on all 10,815 originals. A site is a connected group of source images whose footprints
   intersect at all (any area above zero). Five folds, stratified by class and grouped by site (`StratifiedGroupKFold`, seed 0).
   Out-of-fold predictions from the five folds are pooled and scored once. Uncertainty by bootstrap over sites.

Validation copies are never scored: every score uses originals only.

## Models

All networks start from ImageNet weights (timm), take 224 x 224 inputs (resized from 227) and train on the originals only, with
the dataset's own augmentations drawn at random (the eight rotations and flips of the square, and a brightness change). They use AdamW,
a cosine schedule and mixed precision, for a fixed number of epochs chosen on the official validation originals before anything
is scored. No early stopping on the test set.

1. **Majority**: always "other".
2. **Linear probe**: frozen ConvNeXt-Tiny features, class-weighted logistic regression.
3. **ResNet-18**, fine-tuned, class-weighted cross-entropy.
4. **ConvNeXt-Tiny**, fine-tuned, plain cross-entropy.
5. **ConvNeXt-Tiny**, fine-tuned, class-weighted cross-entropy (weights proportional to 1 / sqrt(class count)). This is the main model,
   trained with three seeds on the official split.

Test-time augmentation (TTA): average the softmax over the eight rotations and flips. Calibration: one temperature fitted on the
validation originals (official split) or on the training folds' held-out tenth (cross-validation).

## Scores

Primary: **macro-F1** over the eight classes. Also per-class recall, accuracy (only for comparison with the published numbers),
expected calibration error, and accuracy on the most confident 80% of images.

## Hypotheses and pass rules

| | Hypothesis | Passes if |
|---|---|---|
| H1 | The main model beats HiRISENet on the official test | Accuracy with TTA, lower end of the 95% interval > 92.8% |
| H2 | Fine-tuning beats a linear probe | Leave-site-out macro-F1, model 5 minus model 2 >= 0.05, paired interval above 0 |
| H3 | Rotation averaging helps (Mars images have no "up") | Leave-site-out macro-F1 with TTA minus without >= 0.01, paired interval above 0 |
| H4 | Class weights help the rare classes | Leave-site-out macro-F1, model 5 minus model 4 >= 0.02, paired interval above 0 |
| H5 | Revisited sites flatter the official test | Mean recall of bright dune and swiss cheese, official test minus leave-site-out, >= 0.10 |
| H6 | Calibrated abstention matches the deployed system | Official-test accuracy on the 80% most confident images >= 96.7% (HiRISENet, deployed) |

H5 compares models trained on different amounts of data (6,997 originals against about 7,800 per fold, after the tenth held back for the temperature), which works against it. It
has no interval, because each of the two classes has one test source image. It is reported as a measurement, not a test.

A failed hypothesis is reported as failed.

## Details fixed before training, on 2026-12-21

- Hypotheses about the main model on the official split use seed 0. Seeds 1 and 2 are reported to show the spread.
- Macro-F1 averages over the classes present in the scored set, so a bootstrap sample that misses a class is not scored as zero on it.
- The epoch count is chosen on the official validation originals with the main model, before any test or leave-site-out scoring.
  Result: validation macro-F1 levelled off from epoch 10 (0.83 to 0.84 at epochs 10 to 15), so every network trains for 15 epochs.

## Changes after 2026-12-21

None yet.
