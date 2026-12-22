---
title: "SOLVE: Inferring Omitted Subjects in Japanese and English"
order: 7
institution: EPFL Data Science Lab
year: 2024
image: /images/projects/solve-patchscope.png
image_alt: "Patchscope heatmap showing the Japanese pronoun あなた (you) emerging as the most likely first token in Gemma’s later layers."
excerpt: "SOLVE tests whether language models can infer who is acting when a sentence leaves the subject unstated. The benchmark pairs 40 Japanese questions with English translations."
---

In Japanese, speakers often leave out the subject when context makes it clear. Given a short conversation, each model chose the missing subject from four options.

{% include project-image.html entry=page %}

In this example, the missing subject is あなた (“you”). The Patchscope heatmap shows how that answer becomes more likely in Gemma’s later layers. Each row represents a layer, and warmer colors indicate higher token probabilities.
