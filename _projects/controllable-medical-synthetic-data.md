---
title: "AnySyn: A diffusion-based framework for multimodality synthetic tasks"
subtitle: "arXiv:2612.10851"
order: 1
image: /images/projects/Project1.png
additional_image: /images/projects/AnySyn-overview.png
additional_image_alt: "AnySyn overview showing joint generation, any-subset completion, and cross-dataset synthesis."
links:
  - name: "Project Page"
    url: "https://hintlab.github.io/AnySyn/"
  - name: "arXiv:2612.10851"
    url: "https://arxiv.org/abs/2612.10851"
---

#### Problem

Clinical MRI is rarely complete, as protocols vary across sites and datasets cover different sequences. Existing generators synthesize one sequence at a time or need complete scans for training, so they cannot learn a joint model from such partially observed data.

#### Method

AnySyn learns one joint model of all modalities from partially observed scans, each supervising the projection onto its observed modalities. The same model then serves generation, completion and every case in between. Lightweight modality attention layers turn an existing unimodal generator into a multimodal one whose sequences share the same anatomy.

#### Results

On 3D brain MRI from MR-RATE and BraTS, AnySyn lowers FID by 38 to 51% relative to the strongest baseline. In a blinded study, clinicians judged its synthesized volumes real 57.5% of the time, versus 32.5% for a joint baseline. A tumor segmentation model trained only on its synthetic data reaches a Dice of 0.82, close to 0.87 with real data. Most notably, AnySyn synthesizes the modality each dataset lacks. The approach also carries over to natural images.
