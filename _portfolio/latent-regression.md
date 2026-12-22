---
title: "Direct Latent Regression for Text-to-Image Generation"
order: 6
institution: EPFL VITA Lab
year: 2025
image: /images/projects/vita-model-architecture.png
image_alt: "Model architecture comparing diffusion transformer denoising with an MLP that predicts the VAE image latent directly from a CLIP text embedding."
excerpt: "Could one prediction replace repeated denoising steps? The study tested how well a 200-million-parameter network could predict image latents after training on 10,000 versus 100,000 captioned images."
---

A frozen CLIP text encoder converted each caption into a vector. A multilayer perceptron (MLP) then predicted the image’s latent representation in one pass. A frozen variational autoencoder (VAE) decoder converted that prediction into pixels.

{% include project-image.html entry=page %}

With 10,000 image-caption pairs from CC12M, the model reproduced training images closely but struggled with unfamiliar captions. With 100,000 pairs, training loss plateaued near 0.2. Images from new captions showed some recognizable shapes, though fine details remained difficult to reproduce.
