---
layout: default
title: Vision-Generative Assurance for Spacecraft Rendezvous and Proximity Operations
description: AIAA SciTech 2027 research project on assurance-centered generative autonomy for spacecraft RPO.
img: assets/img/vision_generative_rpo.png
importance: 5
---

<div class="post" markdown="block">
<header class="post-header">
  <h1 class="post-title">Evaluating Spacecraft Classification, Localization, and Segmentation on SPARK 2026</h1>
  <p class="post-description">Azhari Abbas, Luca Sportelli, and Di Wu<br>Embry-Riddle Aeronautical University · Submitted to AIAA SciTech 2027</p>
</header>

<article markdown="block">

A model can identify a spacecraft and draw a tight box around it while missing a solar panel that extends beyond the body. We used synthetic images of ten spacecraft to ask why panels were so hard to segment. We tested how the training code interpreted the annotation colors, then measured how panel overlap varied with the number of panel pixels in the reference image.

Our EfficientNet-B0 model predicts the spacecraft class, a bounding box, and separate masks for the body and solar panels from a single image. We used the University of Luxembourg’s SPARK 2026 Stream 1 release, with 60,000 training images and 20,000 validation images of the same ten spacecraft. All results below are internal measurements on the released validation set. [SPARK 2026 challenge](https://cvi2.uni.lu/spark2026/)

## What the mask colors revealed

The released JPEG annotations use red for the body and blue for panels. Our original decoder converted the colors to grayscale and split the spacecraft pixels by brightness. On the 256 × 256 validation grid, it assigned **96.64% of pixels closest to blue** to the body channel. The disagreement extended into panel interiors, even away from compressed edges.

We retrained the ImageNet-initialized model on all 60,000 training images, using two types of training targets. One used grayscale brightness and the other assigned each pixel to the nearest of black, red, and blue in RGB space. We scored both against the same color reference. Across two training seeds, using color targets raised mean per-image panel intersection over union (IoU) **from 0.0523 to 0.3302**. An IoU of 1 means the predicted panel and the reference overlap perfectly. Confirming the physical panel boundaries would require independent annotations.

## Did pair pretraining help?

In a separate experiment, we reserved 1,000 training images for development and trained on the other 59,000. We compared direct ImageNet fine-tuning with four ways of pretraining on pairs of augmented images. All five models received the same supervised training budget. The table compares direct fine-tuning with the pair configuration that had the highest mean panel IoU. Values are averages over two seeds.

<table class="table table-sm">
  <thead>
    <tr>
      <th scope="col">Validation metric</th>
      <th scope="col">Direct fine-tuning</th>
      <th scope="col">Balanced pairs with black padding</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">Classification accuracy</th><td>99.16%</td><td>97.73%</td></tr>
    <tr><th scope="row">Bounding-box IoU</th><td>0.8557</td><td>0.8590</td></tr>
    <tr><th scope="row">Body IoU</th><td>0.6142</td><td>0.6001</td></tr>
    <tr><th scope="row">Panel IoU</th><td>0.3179</td><td>0.3095</td></tr>
  </tbody>
</table>

The balanced-pair model gave slightly better box overlap on average. Direct fine-tuning had the highest panel IoU of all five configurations at both seeds. The smallest panels remained the hardest to segment. With direct fine-tuning, mean panel IoU was **0.0138** on images with 1–64 reference panel pixels and **0.6088** on images with at least 656, measured on the same 256 × 256 grid.

## What this means for rendezvous

A box or mask locates a spacecraft in the image. Estimating how much clearance an approaching vehicle has around a panel would also require a navigation estimate with error bounds. The manuscript proposes an interface that would pass those bounds, a candidate trajectory, and the applicable mission rules to an independent verifier. Navigation, procedure generation, and closed-loop safety verification remain future work.

## Earlier project report

The [May 2026 project report (PDF)]({{ '/assets/pdf/rpo_aiaa_scitech2027.pdf' | relative_url }}) describes the original rendezvous concept and preliminary perception experiments.

<iframe
  src="{{ '/assets/pdf/rpo_aiaa_scitech2027.pdf' | relative_url }}"
  title="Earlier project report from May 2026"
  width="100%"
  height="600"
  loading="lazy"
  style="border: none;">
</iframe>

</article>
</div>
