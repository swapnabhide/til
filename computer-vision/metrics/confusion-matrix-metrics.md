# Confusion Matrix Metrics - 2025-12-27

## What I Learned
Using [Confusion Matrix](metrics/confusion-matrix.md) we can calculate Accuracy, Precision, Recall, Specificity and F1 Score of the model. Using these metrics we can evaluate performance of a model.

## Why It Matters
Using Confusion Matrix alone for evaluation is not enough as it does not give us full picture. Moreover, Depending on the use case we must prioritize different metrics.
- Accuracy: Using accuracy alone on imbalanced datasets (e.g., 95% negative, 5% positive)  is misleading - a model that always predicts the dominant class achieves high accuracy  while being useless.
- Precision: Fraud detection in financial services, spam filtering and cancer-screening follow-up need high precision since having more FP can overwhelm the system or add stress to users/patients.  
- Recall: High recall is important in medical dignosis (missing a dignosis can be fatal). Similaryly, airport security screening and AV pedestrian detection are recall-critical.
- F1 Score: It's is used where a balance between precision and recall is needed e.g. object detections in robotics or search engines.

## Key Takeaways
- Accuracy is ratio of correct labels to total labels
  Accuracy = (TP + TN) / (TP + TN + FP + FN)
- Precision is ratio of TP to predicted positives
  Precision = TP / (TP + FP)
- Recall or Sensitivity is ratio of TP to actual positives from GT
  Recall = TP / (TP + FN)
- F1 score (or F-score) is harmonic mean of precision and recall
  f-score = (2 * precision * recall) / (precision + recall)
- Specificity is TN by the number of actual negatives
  Specificity = TN / (TN + FP)

## Example
Let's assume for a hypothetical model:
TP = 1000
TN = 300
FP = 700
FN = 500

Accuracy = (1000 + 300) / (1000 + 300 + 700 + 500) = 0.52
Precision = 1000 / (1000 + 700) = 0.588
Recall = 1000 / (1000 + 500) = 0.667
Specificity = 300 / (300 + 700) = 0.3
F1 Score = 2 * (0.667 * 0.588) /(0.667 + 0.588) = 0.625

Admittedly, this is not a very good model. Low specificity (0.3) means it's generating too many false positives. 

## Questions/Next Steps
- What is IoU (Intersection over Union) and how does it determine if a detection matches ground truth?
- How does optimal matching (e.g., Munkres algorithm) solve the assignment problem in multi-object scenarios?
- What are some common computer vision models? 


## Connection to prior work
In my prior work at Motorola Solutions (2020-2025) testing public safety camera systems, production systems typically required precision > 85% and recall > 80%. 

## Source
- DataCamp: "What is a Confusion Matrix in Machine Learning"
- Professional experience in CV testing (2020-2025)