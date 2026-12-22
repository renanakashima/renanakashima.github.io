---
title: "Vector-ICL for Text-Free Histopathology"
order: 2
institution: Nanyang Technological University (NTU)
year: 2026
award: '**Global Connect Fellowship**<br>Selected as [one of 39 fellows from over 2,700 applicants](https://www.linkedin.com/posts/ntusg_ntusg-ntusggcf-ntusgresearch-activity-7435602051314774017-bfzS){:target="_blank" rel="noopener noreferrer"}'
excerpt: "Vector-ICL lets Qwen3-32B classify tissue images without text prompts. With the Virchow2 image encoder, it reached **86.2% accuracy** on MHIST, compared with 82.5% for a linear probe."
image: /images/projects/ntu-vector-icl.webp
image_alt: "Global Connect Fellowship poster on Vector-ICL for text-free histopathology"
link: /files/projects/ntu-vector-icl-poster.pdf
link_label: View poster (PDF)
---

The model receives labeled images as examples, then predicts the class of a new tissue sample. A single trainable linear layer maps image features into the language model’s input space. Both the vision encoder and the language model stay frozen.

Across 977 test images, Vector-ICL outperformed a linear probe and a nearest-neighbor classifier with each of the four pathology encoders. The choice of encoder had a larger effect on accuracy than the choice of classifier.
