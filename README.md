**Author:** Khadjah  
**Course:** ITAI 1378 – Computer Vision & AI  
**Midterm Blueprint**

---

## 📌 Project Overview

Traffic Sign Guardian is a computer vision application that detects traffic signs in road images. I will start with a pretrained YOLOv8n model to test the detection pipeline, then fine-tune it on labeled traffic sign images from Kaggle. The application will use optical character recognition (OCR) to try to read visible text or numbers inside detected sign regions.

---

## 🎯 Problem Statement

Drivers and camera-based systems can miss traffic signs when they are far away, partly blocked, or difficult to see in rain or darkness. This project explores how reliably a computer vision model can locate signs under different conditions. My experience with the InSync traffic detection system helped shape the idea.

---

## 💡 Solution Overview

The application will take a road image, draw a bounding box around each detected sign, and generate a report that lists detection classes, counts, and any text OCR can read.

**System flow:** Road image → YOLOv8 detection → Sign crops → OCR → Annotated image and traffic sign report

---

## 🛠 Technical Approach

- **Technique:** Object detection with OCR for visible sign text and numbers.
- **Baseline:** Run COCO-pretrained YOLOv8n on sample road images. Stop sign is its only pretrained road-sign class.
- **Fine-tuning:** Use the pretrained weights as a starting point and fine-tune on the Kaggle dataset’s labeled bounding boxes. This teaches the model to detect the sign categories in the project dataset.
- **Tools:** Ultralytics YOLO, Python, OpenCV, and Tesseract OCR.
- **Environment:** Google Colab with a GPU.

---

## 📂 Data Plan

- **Training source:** [Traffic Signs Dataset in YOLO Format on Kaggle](https://www.kaggle.com/datasets/valentynsichkar/traffic-signs-dataset-in-yolo-format)
- **Local archive:** 741 JPG images with YOLO-format labels. Each label gives the object class and bounding-box coordinates.
- **Archive classes:** Prohibitory, danger, mandatory, and other.
- **Specific sign types:** Speed-limit and pedestrian-crossing signs would need more specific annotations to become separate detection classes. OCR will be tested separately for reading visible sign text or numbers.
- **Evaluation:** Set aside labeled images before training. Use a small set of self-collected road images to test the workflow and document examples involving rain, darkness, distance, or partial obstruction.

See [the dataset notes](data/README.md) for more detail.

---

## 📏 Success Metrics

| Metric | Target | How I will measure it |
| --- | --- | --- |
| Image-level detection success | At least 80% | On held-out images containing a labeled sign, count the percentage with at least one prediction that matches the labeled class and has at least 50% bounding-box overlap (IoU). |
| Average inference time | Under 10 seconds per image | In Google Colab, time YOLOv8 inference on the held-out images after one warm-up run. Report OCR time separately if measured. |
| mAP50, precision, and recall | At least 70% each | Evaluate on the held-out labeled images and report these alongside the image-level result. |

---

## 🗓 Milestone Plan

| Phase | Week | Goal | Milestone |
| --- | --- | --- | --- |
| Blueprint | Week 10 | Define the problem, dataset, model plan, and targets. | Submit the midterm proposal and set up the GitHub repository. |
| First Working Demo | Week 11 | Run the pretrained stop-sign baseline on sample road images. | Produce an annotated output image from a real input. |
| Make It Yours | Weeks 12–13 | Fine-tune YOLOv8 on the Kaggle dataset and add OCR and reporting. | Run the custom detector and produce a traffic sign report. |
| Improve and Measure | Week 14 | Evaluate on held-out images and review missed detections. | Record detection results, inference time, and failure examples. |
| Package and Present | Week 15 | Prepare the notebook, README, demo video, and final slides. | Submit the final proof of concept. |

---

## ⚠️ Risks & Plan B

**Risk 1:** YOLOv8 may mislabel certain traffic signs.  
**Plan B:** Filter detections by keywords (“stop”, “sign”, “traffic”) to improve report accuracy.

**Risk 2:** Some images may have poor lighting or occlusion.  
**Plan B:** Collect clearer images or adjust confidence threshold.


**Risk 1:** The dataset’s broad labels may not distinguish specific sign types.  
**Plan B:** Report the four available categories. If time permits, add finer labels for a small subset of signs and evaluate those separately.

**Risk 2:** Low light, rain, distance, or partial obstruction may cause missed detections.  
**Plan B:** Review failures on the validation set and test whether a different confidence threshold improves detection without adding too many false positives. Record the remaining failures in the demo.

**Risk 3:** OCR may struggle with small or blurry sign text.  
**Plan B:** Compare OCR on the original crop with an enlarged, contrast-adjusted crop. Flag unreadable text in the report.

## Midterm Proposal

[View the Blueprint slides](docs/proposal.pdf).

