---
title: Mars Terrain Classifier
emoji: 🔴
colorFrom: red
colorTo: yellow
sdk: static
app_file: index.html
license: mit
short_description: Can you read Mars from orbit better than the model?
thumbnail: https://huggingface.co/spaces/azizulabedinazmi/mars-terrain-classifier/resolve/main/social_card.png
---

# Mars Terrain Classifier

Ten real images of Mars taken by HiRISE, the camera on NASA's Mars Reconnaissance Orbiter. Name the terrain in each one, then compare your answer with a ConvNeXt-Tiny
network: its confidence, the heat map of where it looked, and whether the place also appears in its training images. A second tab runs the network on any image you
give it, in your browser; nothing is uploaded.

The images come from the official test set of the HiRISE labeled data set v3.2 (Doran, Dunkel, Lu and Wagstaff, JPL, CC BY 4.0), drawn with a fixed seed. The model
and its scores come from the [notebook](https://www.kaggle.com/code/azizulabedinazmi/mars-terrain-classifier). [Paper and code](https://github.com/azizulabedinazmi/Mars-Terrain-Classifier).

Images: NASA/JPL/University of Arizona.
