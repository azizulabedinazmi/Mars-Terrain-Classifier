# Reference check

Every entry in `references.bib` was written by `work/bib.py` from its Crossref, arXiv or DataCite record on 2026-12-22; none from memory.
One DOI typed from memory (Thomas et al. 2000) did not resolve and was replaced by the one Crossref returns for the title.

| key | title | authors | year | identifier | verified | cited for |
|---|---|---|---|---|---|---|
| wagstaff2018 | Deep Mars: CNN Classification of Mars Imagery for the PDS Imaging Atlas | Wagstaff et al. (6) | 2018 | doi:10.1609/aaai.v32i1.11404 | yes | deployed HiRISE classifier, origin of the dataset |
| wagstaff2021 | Mars Image Content Classification: Three Years of NASA Deployment and Recent Advances | Wagstaff et al. (11) | 2021 | doi:10.1609/aaai.v35i17.17784 | yes | HiRISENet, 92.8% test accuracy, 81.1% majority, 96.7% at 20% abstention, split by source image |
| mcewen2007 | Mars Reconnaissance Orbiter's High Resolution Imaging Science Experiment (HiRISE) | McEwen et al. (15) | 2007 | doi:10.1029/2005je002605 | yes | HiRISE camera, resolution and swath |
| selvaraju2017 | Grad-CAM: Visual Explanations from Deep Networks via Gradient-Based Localization | Selvaraju et al. (6) | 2017 | doi:10.1109/iccv.2017.74 | yes | Grad-CAM |
| cui2019 | Class-Balanced Loss Based on Effective Number of Samples | Cui et al. (5) | 2019 | doi:10.1109/cvpr.2019.00949 | yes | class weights by class frequency |
| he2016 | Deep Residual Learning for Image Recognition | He et al. (4) | 2016 | doi:10.1109/cvpr.2016.90 | yes | ResNet |
| krizhevsky2017 | ImageNet classification with deep convolutional neural networks | Krizhevsky et al. (3) | 2017 | doi:10.1145/3065386 | yes | AlexNet (HiRISENet backbone) |
| roberts2017 | Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure | Roberts et al. (14) | 2017 | doi:10.1111/ecog.02881 | yes | spatial / blocked cross-validation |
| ploton2020 | Spatial validation reveals poor predictive performance of large-scale ecological mapping models | Ploton et al. (13) | 2020 | doi:10.1038/s41467-020-18321-y | yes | spatial validation lowers apparent skill |
| kaufman2012 | Leakage in data mining | Kaufman et al. (4) | 2012 | doi:10.1145/2382577.2382579 | yes | leakage |
| palafox2017 | Automated detection of geological landforms on Mars using Convolutional Neural Networks | Palafox et al. (4) | 2017 | doi:10.1016/j.cageo.2016.12.015 | yes | earlier CNN landform detection on HiRISE |
| deng2009 | ImageNet: A large-scale hierarchical image database | Deng et al. (6) | 2009 | doi:10.1109/cvpr.2009.5206848 | yes | ImageNet |
| kapoor2023 | Leakage and the reproducibility crisis in machine-learning-based science | Kapoor et al. (2) | 2023 | doi:10.1016/j.patter.2023.100804 | yes | leakage in ML-based science |
| hansen2010 | HiRISE observations of gas sublimation-driven activity in Mars' southern polar regions: I. Erosion of the surface | Hansen et al. (9) | 2010 | doi:10.1016/j.icarus.2009.07.021 | yes | spiders: sublimation-driven troughs, south polar |
| thomas2000 | North--south geological differences between the residual polar caps on Mars | Thomas et al. (10) | 2000 | doi:10.1038/35004528 | yes | swiss cheese terrain, south residual cap |
| liu2022 | A ConvNet for the 2020s | Liu et al. (6) | 2022 | doi:10.1109/cvpr52688.2022.01167 | yes | ConvNeXt |
| loshchilov2017adamw | Decoupled Weight Decay Regularization | Ilya Loshchilov et al. (2) | 2017 | arXiv:1711.05101 | yes | AdamW |
| geifman2017 | Selective Classification for Deep Neural Networks | Yonatan Geifman et al. (2) | 2017 | arXiv:1705.08500 | yes | selective classification |
| guo2017 | On Calibration of Modern Neural Networks | Chuan Guo et al. (4) | 2017 | arXiv:1706.04599 | yes | temperature scaling |
| paszke2019pytorch | PyTorch: An Imperative Style, High-Performance Deep Learning Library | Adam Paszke et al. (21) | 2019 | arXiv:1912.01703 | yes | PyTorch |
| wightman2021 | ResNet strikes back: An improved training procedure in timm | Ross Wightman et al. (3) | 2021 | arXiv:2110.00476 | yes | timm ResNet recipe (resnet18.a1_in1k) |
| doran2020 | Mars orbital image (HiRISE) labeled data set version 3.2 | Doran et al. (4) | 2020 | doi:10.5281/zenodo.4002935 | yes | the dataset, v3.2, CC BY 4.0 |
| ode | Mars Orbital Data Explorer | PDS Geosciences Node | 2026 | https://ode.rsl.wustl.edu/mars/ (official page) | yes | footprints of the 232 source images |
