**Author:** Khadijah Patience  
**Course:** ITAI 1378 – Computer Vision & AI  
**Tier 1**

---

## 📌 Project Overview

Traffic Sign Guardian recognizes German traffic signs from cropped images. The model uses the shape, edges, and colors of a sign to predict one of 43 named sign classes.

---

## 🎯 Problem Statement

Traffic signs can be hard to recognize when they are far away, blurry, or poorly lit. My experience with the InSync traffic detection system helped shape this idea. For the final build, I focused on identifying the sign type once a crop is available.

---

## 💡 Solution Overview

The application takes a cropped image containing one traffic sign and returns its predicted sign name. The original Blueprint proposed locating signs in full road images with YOLO and reading them with OCR. I switched to crop classification because the new dataset provides individual sign images and class labels.

**System flow:** Cropped sign image → Resize to 32 × 32 pixels → Extract edge and color features → Classify the sign → Display the predicted sign name

---

## 🛠 Technical Approach

- **Technique:** Multiclass image classification.
- **Features:** Edge-direction histograms describe the sign’s shape and symbols. Pooled RGB values capture color cues such as a red border.
- **Model:** A ridge classifier learns a score for each of the 43 classes and returns the class with the highest score.
- **Training:** Fit the model on the training split, choose the regularization setting on the validation split, and measure final performance on the test split.
- **Tools:** Python, NumPy, and Pillow. The notebook can run on CPU in Google Colab.

---

## 📂 Data Plan

- **Training source:** [German Traffic Sign Dataset on Kaggle](https://www.kaggle.com/datasets/harbhajansingh21/german-traffic-sign-dataset)
- **Local archive:** `train.p`, `valid.p`, `test.p`, and `signname.csv`.
- **Image format:** 32 × 32 RGB crops, each labeled with one of 43 sign classes.
- **Dataset splits:** 34,799 training images, 4,410 validation images, and 12,630 test images.
- **Example classes:** Speed limit (30 km/h), stop, slippery road, and wild animals crossing.

See [the dataset notes](data/README.md) for more detail.

---

## 📏 Success Metrics

| Metric | Target or comparison | Measured result |
| --- | --- | --- |
| Top-1 crop classification accuracy | Use 80% as a reference from the Blueprint. The original 80% target measured image-level detection. | **84.29%** on 12,630 held-out crops |
| Macro recall | Average recall across all 43 classes, giving each class equal weight. | **74.71%** |
| Mean prediction time | The original goal was under 10 seconds per image in Colab. The new benchmark used a local CPU and excluded file loading. | **0.73 ms per crop** over 100 warmed-up predictions |

The switch to crop classification changed what the project measures. Bounding-box mAP and the original detection metrics do not apply to this build. See [the measured results](results/metrics.json) for the full numbers.

---

## 🗓 Milestone Plan

| Phase | Week | Goal | Milestone |
| --- | --- | --- | --- |
| Blueprint | Week 10 | Define the traffic-sign problem, initial model plan, and targets. | Prepare the midterm proposal and GitHub repository. |
| First Working Demo | Week 11 | Test the initial YOLO pipeline on a sample road image. | Inspect the baseline output and identify which sign types it can report. |
| Make It Yours | Weeks 12–13 | Switch to the German Traffic Sign dataset and train a crop classifier. | Return a named sign class from a real crop. |
| Improve and Measure | Week 14 | Select the model on validation data and evaluate it on the held-out test split. | Record accuracy, macro recall, prediction time, and a real failure. |
| Package and Present | Week 15 | Prepare the code, notebook, results, slides, and demo. | Submit the final proof of concept. |

---

## ⚠️ Risks & Plan B

**Risk 1:** Signs with similar shapes and colors can be confused. The model classified one slippery-road sign as wild animals crossing.  
**Plan B:** Inspect the confusion matrix for recurring mistakes and compare the current model with a small convolutional network.

**Risk 2:** Dark or blurry crops can hide the symbol inside the sign.  
**Plan B:** Test on more difficult crops and compare results across lighting and image quality.

**Risk 3:** The classifier expects a crop containing one sign.  
**Plan B:** Add a separate sign detector trained on labeled road scenes if the project expands to full-image input.

---

## Midterm Proposal

[View the original Blueprint slides](docs/proposal.pdf).

[View the final presentation](docs/presentation.pdf) · [Open the Colab notebook](notebooks/TrafficSignGuardian_GTSRB.ipynb) · [Read the demo outline](docs/demo_outline.md)


