---
title: "Longitudinal MS Lesion Evolution (SimCLR + 3D Siamese U-Net)"
header:
  teaser: "simclr-ms-mri.png"
excerpt: |
  <p style='font-size:0.95rem; line-height:1.6; text-align:justify; margin-bottom:12px;'>A <b>PyTorch</b> and <b>MONAI</b> pipeline that tracks how Multiple Sclerosis white-matter plaques grow, shrink, or stay stable across longitudinal 3D brain MRI visits on the ISBI 2015 dataset. To tackle label scarcity (only 5 labeled patients out of 19), I pretrained 3D MedicalNet ResNet-18 and BraTS SegResNet encoders with longitudinal <b>SimCLR</b> on unlabeled visit pairs before training a 3D Siamese U-Net decoder, boosting overall Dice by up to +5.0% (0.703) and reaching 95.8% of human inter-rater agreement.</p>
  <div class='tech-stack'>
    <span class='tag'>PyTorch</span>
    <span class='tag'>MONAI</span>
    <span class='tag'>Self-Supervised Learning</span>
    <span class='tag'>Medical Imaging</span>
  </div>
collection: portfolio
link: "https://github.com/EduPras/simclr-ms-mri"
date: 2026-12-01
---

A **PyTorch** and **MONAI** pipeline that tracks how Multiple Sclerosis white-matter plaques grow, shrink, or stay stable across longitudinal 3D brain MRI visits on the ISBI 2015 dataset. To tackle label scarcity (only 5 labeled patients out of 19), I pretrained 3D MedicalNet ResNet-18 and BraTS SegResNet encoders with longitudinal **SimCLR** on unlabeled visit pairs before training a 3D Siamese U-Net decoder, boosting overall Dice by up to +5.0% (0.703) and reaching 95.8% of human inter-rater agreement.

### Tech Stack
<div class="tech-stack">
  <span class="tag">PyTorch</span>
  <span class="tag">MONAI</span>
  <span class="tag">Self-Supervised Learning</span>
  <span class="tag">Medical Imaging</span>
</div>

### Project Visuals
<div style="display: flex; gap: 10px; flex-wrap: wrap; margin-top: 15px;">
  <img src="/images/simclr-ms-mri.png" style="width: 100%; max-width: 720px; border-radius: 8px; box-shadow: 0 4px 10px rgba(0,0,0,0.3);">
  <img src="/images/simclr-ms-mri-pair.png" style="width: 100%; max-width: 500px; border-radius: 8px; box-shadow: 0 4px 10px rgba(0,0,0,0.3);">
</div>

[Open GitHub Repository](https://github.com/EduPras/simclr-ms-mri){:target="_blank" rel="noopener noreferrer" .btn .btn--primary}
