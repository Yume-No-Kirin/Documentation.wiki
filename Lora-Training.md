# LoRA Training Guide for Consistent Character Generation

This guide explains how to prepare images and generate variations for training a LoRA that faithfully reproduces your character in your desired style.

---

## 1️⃣ Number of Images

* **Minimum**: 10-20 images (basic coverage, few angles)
* **Optimal**: 30-50 images (full coverage, different poses and expressions)
* **Very Solid**: 80-100 images or more (full-body, portraits, multiple angles and poses)

> More images lead to better style capture and finer detail in the LoRA.

---

## 2️⃣ Types of Images

### a) Angles and Views

* Portraits (front, close-up and medium)
* Side profiles (left/right)
* Full-body / half-body
* Dynamic angles (3/4, low angle, high angle)

### b) Expressions and Poses

* Include 2-3 variations (neutral, slight smile, serious) to avoid single-expression bias.
* If the character has signature poses (arms crossed, sitting, standing), include 1-2 images per type.

### c) Style Consistency

* All images must maintain the same artistic style.
* Avoid filters or backgrounds that differ drastically, unless you want the LoRA to learn the character only.

### d) Image Quality

* Resolution: minimum 512x512, ideal 768x768 or 1024x1024
* No text or watermark on the character
* Character centered, correct proportions

---

## 3️⃣ Practical Tips

* Neutral/simple background preferred to focus on the character
* Naming images is optional but helpful for reference
* Light augmentation (±15° rotation, zoom, horizontal flip) can increase dataset diversity
* Avoid mixing drastically different styles or lighting conditions

---

## 4️⃣ Recommended Dataset Breakdown

| Image Type                       | Recommended Count | Details |
|----------------------------------|-----------------|--------|
| Portrait front                   | 10              | Close-up & medium, neutral or 1-2 expressions |
| Side profile (L/R)               | 6-8             | Medium/half-body, same style & proportions |
| 3/4 view (L/R)                   | 8-10            | Slight angle variation for volume capture |
| Full-body front                  | 6-8             | Standing, clothes & accessories visible |
| Full-body 3/4 / side             | 6-8             | Dynamic angles, full-body, accessories visible |
| Sitting / varied poses           | 4-6             | Natural, flexible positions |
| Extra expressions                | 4-6             | Slight smile, serious, neutral |

> For robust training: 50-60 images. Ultra-stable LoRA: 80-100 images including slight variations.

---

## 5️⃣ Quality and Preparation

1. Resolution: min 512x512, ideally 768x768 or 1024x1024
2. Consistent style across all images
3. Neutral/simple backgrounds preferred
4. Character centered, proportions correct
5. No text/watermark on character
6. Optional augmentations: small rotation, flip, zoom

---

## 6️⃣ Generating Variations from a Turnaround

### a) Using Img2Img (Low Denoising)

* Load the base turnaround image (front/3/4)
* Denoising: 0.2-0.35
* Possible variations:
  - Facial expressions (smile, neutral, serious)
  - Slight angle variations (10-15°)
  - Minor pose variations
* Keep lighting and background consistent for dataset uniformity

### b) Using ControlNet / Pose-guided

* For radical pose/angle changes (sitting, low angle, dynamic 3/4):
  - Generate skeleton/croquis for the pose
  - Feed base turnaround into ControlNet + Img2Img
  - Style and proportions remain consistent

### c) Prompt Engineering

* Always include `[Character: exact same as reference image]`
* Reuse style from turnaround:
  ```
  [Style: highly detailed semi-realistic digital painting, same brushwork, lighting, texture as turnaround::2]
  ```
* Environment: `uniform white / neutral` for consistency

### d) Diversification

* Expressions: Img2Img on frontal/3/4 views
* Poses: ControlNet for full-body guidance
* Extreme angles / close-ups: Img2Img + reference + low denoising
* Avoid mixing backgrounds/styles to maintain LoRA consistency

### e) Consistency Check

* Compare generated images to the original turnaround
* Remove images that distort face, clothes, or style

---

## 7️⃣ Summary Workflow

1. Base = Complete turnaround
2. Close variations = Img2Img low denoising
3. Radical variations = ControlNet / pose-guided
4. Always lock `[Character]` and `[Style]`
5. Visual verification before adding to dataset

---

This workflow ensures your LoRA learns the character **faithfully**, keeps **style integrity**, and supports **full-body, portrait, and multiple-angle generation**.
