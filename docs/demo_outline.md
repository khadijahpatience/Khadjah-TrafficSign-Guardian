- **0:00–0:35 | Problem and input.** 
 Say why road signs are hard to read at a distance or in bad lighting. 
 Open the real input image in Colab.
- **0:35–1:05 | Baseline.** 
 Run or replay the baseline cell. 
 Explain that the COCO model has one road-sign class, stop sign.
- **1:05–2:15 |  Custom model.** 
 Show the labeled source and the fine-tuned output. 
 Point out a box, the broad class, the confidence, and the OCR text in the JSON report. 
 State what the OCR actually returned.
- **2:15–3:20 | Failure case.** 
 Show the saved miss from the test run. 
 Compare the input with the prediction and identify a visible reason only if the image supports it. 
 A wrong class, an empty OCR field, or a missed box all count as failures worth explaining.
- **3:20–4:00 | Results.** 
 Open `test_metrics.json`. Read the measured values and compare them with the targets on your results slide. 
 Mention one thing you would improve.
