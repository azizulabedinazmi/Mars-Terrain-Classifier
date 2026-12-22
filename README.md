<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Banner: Mars Terrain Classifier, a red planet inside survey-frame corner marks"/>
</p>

<p align="center">
  <a href="https://www.kaggle.com/code/azizulabedinazmi/mars-terrain-classifier"><img src="assets/badges/kaggle.svg" alt="Kaggle notebook"/></a>
  <a href="Mars-Terrain-Classifier-Paper.pdf"><img src="assets/badges/paper_pdf.svg" alt="Paper PDF (two-column)"/></a>
  <a href="https://www.python.org/"><img src="assets/badges/python.svg" alt="Python"/></a>
  <a href="https://pytorch.org/"><img src="assets/badges/pytorch.svg" alt="PyTorch"/></a>
  <a href="LICENSE"><img src="assets/badges/license.svg" alt="MIT licence"/></a>
  <a href="https://orcid.org/0009-0003-5269-6900"><img src="assets/badges/orcid.svg" alt="ORCID 0009-0003-5269-6900"/></a>
</p>

**NASA's HiRISE camera photographs Mars at 30 cm per pixel, and JPL's classifier for it scores 92.8%. I trained a modern network and
it scored 94.4%. Then I looked at where on Mars the test images were taken. The test set comes from only 30 photographs, too few to show
that 94.4% beats 92.8%, and three of its eight classes are each tested on a single photograph.**

<p align="center">
  <a href="https://huggingface.co/spaces/azizulabedinazmi/mars-terrain-classifier"><b>Try the app</b></a> ·
  <a href="https://www.kaggle.com/code/azizulabedinazmi/mars-terrain-classifier"><b>Run the notebook</b></a> ·
  <a href="Mars-Terrain-Classifier-Paper.pdf"><b>Read the paper</b></a>
</p>

<p align="center">
  <img src="figures/fig_gradcam.png" width="92%" alt="One HiRISE image of each of the eight classes, with a heat map of where the model looked"/>
</p>

## What I found

| Model | Official test accuracy | Macro-F1, whole places on Mars held out |
|---|---|---|
| Always "other" | 0.827 | 0.112 |
| Linear probe on frozen ConvNeXt-Tiny features | 0.897 | 0.731 |
| ResNet-18, fine-tuned | 0.931 | 0.765 |
| **ConvNeXt-Tiny, fine-tuned** | **0.944** (0.890 to 0.974) | **0.849** (0.791 to 0.872) |
| HiRISENet, JPL (published) | 0.928 | |

- **The test set is too small to rank the models.** It holds 1,793 images, but they come from only 30 HiRISE photographs. Resampling those
  photographs puts my model anywhere from 89.0% to 97.4%, a range that includes JPL's 92.8%. A paired test would need JPL's predictions per
  image, which are not published. (Always answering "other" scores 82.7% on this test set, where the JPL paper reports 81.1%, so the two test
  sets may not be exactly the same.)
- **Three classes are each tested on a single photograph.** The test set has one source image each of bright dune, swiss cheese and spider.
  The first two read 100%, and both show places that the training images also cover. The spider image reads **12%**. With whole sites held
  out, the same recipe gets 90%, 97% and 59%. My pre-set test for whether revisited places inflate the score did not pass (a gap of 0.07
  against a bar of 0.10).
- **HiRISE comes back to the same places.** I pulled the footprint of all 232 source images from NASA's Planetary Data System: 12 pairs of
  images in different subsets cover the same ground, all of them near the poles.
- **Fine-tuning pays; tricks barely do.** Fine-tuning beats a frozen-feature probe by 0.118 macro-F1. Averaging over the eight rotations
  and flips (+0.013) and class weights (+0.004) did not clear the bars I set before training.
- **It knows when it is unsure.** After one temperature, it is right on 98.7% of the 80% of images it is surest of.

I fixed six hypotheses and their pass rules before training ([RESEARCH_PLAN.md](RESEARCH_PLAN.md)). Two passed and four failed. All six are in
the paper as they came out.

<p align="center">
  <img src="figures/fig_recall.png" width="88%" alt="Recall per class on the official test and with whole sites held out; three classes have one test image"/>
</p>

## Try the app

Ten real HiRISE images from the test set. Name the terrain, then see the model's answer, its confidence, where it looked, and whether the
place was in its training images. A second tab runs the model on any image you give it, in your browser, averaging over all eight
rotations and flips. **[Open the app](https://huggingface.co/spaces/azizulabedinazmi/mars-terrain-classifier)**. It works on a phone too.

## Where it fails

- **Spiders.** 57 of the 91 training spiders come from a single photograph, and the model calls most test spiders "other".
- **Where classes meet.** Its most confident mistakes are fresh craters with rays, which the labels call crater and the model calls
  impact ejecta, and "other" crops that contain a crater.
- **Sites are only as good as footprints.** Two photographs a few kilometres apart count as different sites, so even leave-site-out
  scores may be a little optimistic.

## Run it yourself

The whole study is **one notebook**, [`mars-terrain-classifier.ipynb`](mars-terrain-classifier.ipynb): the data audit, footprints, training,
statistics, figures, the app's model and tiles, and every number in the paper. Only the app's web page lives outside it.

1. Open it [on Kaggle](https://www.kaggle.com/code/azizulabedinazmi/mars-terrain-classifier) and press **Copy & Edit**. The HiRISE dataset and
   my [trained runs](https://www.kaggle.com/datasets/azizulabedinazmi/mars-terrain-classifier-runs) are already attached.
2. Turn the internet on. Any accelerator works, a CPU included.
3. Run all cells. With the trained runs attached it skips training and gives exactly the numbers here. Remove them to train all 20
   networks from scratch: choose **GPU T4 x2**, about 75 minutes.

The notebook checks the label files against the official v3.2 checksums and downloads from Zenodo if the attached copy differs.

| Folder | What is in it |
|---|---|
| [`paper/`](paper) | LaTeX source of the paper and the [reference check](paper/references_check.md) |
| [`figures/`](figures), [`results/`](results) | figures and all scores, written by the notebook |
| [`data/`](data) | footprints of the 232 HiRISE source images and their overlaps |
| [`huggingface/`](huggingface) | the app |

## Cite

```bibtex
@misc{azmi2026marsterrain,
  author       = {Azmi, Azizul Abedin},
  title        = {One Image Decides the Class: What the {HiRISE} Mars Landmark Test Set Can Measure},
  year         = {2026},
  howpublished = {\url{https://github.com/azizulabedinazmi/Mars-Terrain-Classifier}},
  note         = {Preprint. Author ORCID: 0009-0003-5269-6900},
  orcid        = {0009-0003-5269-6900}
}
```

Please also cite the dataset: G. Doran, E. Dunkel, S. Lu and K. Wagstaff, *Mars orbital image (HiRISE) labeled data set version 3.2*,
Zenodo, 2020, [doi:10.5281/zenodo.4002935](https://doi.org/10.5281/zenodo.4002935).

## Licence and thanks

Code: MIT. HiRISE labeled data set: CC BY 4.0. Images: NASA/JPL/University of Arizona. Footprints: NASA PDS Orbital Data Explorer.
Thanks to the JPL team for building and sharing the dataset.

How AI tools were used is stated in the paper.
