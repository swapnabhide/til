# mAP (mean Average Precision) - 2025-12-29

## What I Learned
Mean Average Precision (mAP) is a comprehensive evaluation metric used in information retrieval, ranking, and specifically object detection. It builds on Confusion Matrix Metrics and IoU to evaluate how well a model detects and ranks objects across all classes and confidence thresholds. Different evaluation frameworks (PASCAL VOC, COCO) have different definitions of mAP.

## Why It Matters
mAP gives us insight into how well a model finds objects (recall), avoids false detections (precision), and ranks detections by confidence (using IoU thresholds) across all classes. This makes it vital for evaluating CV systems in production, where we need a single metric that captures detection quality holistically rather than evaluating each class separately. 

## Key Takeaways
#### Building blocks:

- Precision = TP / (TP + FP) 
- Recall = TP / (TP + FN)
- Average Precision (AP) is the area under the precision-recall curve for a single class
- Mean Average Precision (mAP) is the mean of AP values across all classes

#### Calculation process:

1. Sort detections by confidence score (highest first)
2. Calculate precision and recall at each detection using IoU threshold
3. Build precision-recall curve
4. Compute AP as area under the interpolated curve
5. Average AP across all classes to get mAP

#### Common mAP notations:

- mAP@0.5 or mAP@IoU=0.5: Uses IoU threshold of 0.5 (PASCAL VOC standard)
- mAP@0.75: Stricter IoU threshold of 0.75
- mAP@[0.5:0.95] or COCO mAP: Average of mAP values at IoU thresholds from 0.5 to 0.95 in steps of 0.05 (10 different thresholds)
- mAP-small/medium/large: COCO also reports mAP separately for different object sizes


## Example
Let's say we want to detect blue cars in an image. The image has 4 blue cars which will serve as our GT. We will use IoU >= 0.5 as the matching threshold.
**Step 1: Sort predictions by confidence and determine TP/FP**
```
Prediction | Confidence | IoU  | Match?
1          | 0.90       | 0.60 | TP
2          | 0.85       | 0.75 | TP
3          | 0.75       | 0.30 | FP (IoU too low)
4          | 0.70       | 0.55 | TP
5          | 0.65       | 0.45 | FP
```
Results:
True Positive (TP) -> correct detections -> 3
False Positive (FP) -> wrong detection -> 2
False Negative (FN) -> missed GT object -> 1 (since the model missed one car)

**Step 2: Calculate cumulative Precision and Recall**
Recall = TP / (TP + FN) = TP / Total GT objects = TP / 4
Precision = TP / (TP + FP)
```
Point | Conf | TP | FP | Precision      | Recall
1     | 0.90 | 1  | 0  | 1/1 = 1.00     | 1/4 = 0.25
2     | 0.85 | 2  | 0  | 2/2 = 1.00     | 2/4 = 0.50
3     | 0.75 | 2  | 1  | 2/3 = 0.67     | 2/4 = 0.50
4     | 0.70 | 3  | 1  | 3/4 = 0.75     | 3/4 = 0.75
5     | 0.65 | 3  | 2  | 3/5 = 0.60     | 3/4 = 0.75
```
**Step 4: Plot the Precision-Recall curve**
The (Recall, Precision) points are:

(0.25, 1.00)
(0.50, 1.00)
(0.50, 0.67) ← notice recall stayed same, precision dropped
(0.75, 0.75)
(0.75, 0.60)

**Step 5: Calculate AP**
There are two different methods to calculate AP. We will use all-point interpolation used in COCO: 
i. For each unique recall level, use the maximum precision at that recall or higher
ii. Calculate area under this interpolated curve

For our example:
```
Recall | Max Precision (at this recall or higher)
0.25   | max(1.00, 1.00, 0.67, 0.75, 0.60) = 1.00
0.50   | max(1.00, 0.67, 0.75, 0.60) = 1.00
0.75   | max(0.75, 0.60) = 0.75
```

AP = Area under interpolated curve:

From recall 0.00 to 0.25: 0.25 × 1.00 = 0.25
From recall 0.25 to 0.50: 0.25 × 1.00 = 0.25
From recall 0.50 to 0.75: 0.25 × 0.75 = 0.1875
From recall 0.75 to 1.00: 0.25 × 0.00 = 0 (no detections here)

AP@0.5 for blue car = 0.25 + 0.25 + 0.1875 + 0 = 0.6875 or 68.75%

Now, this is AP for one class - blue car. mAP would be mean of AP across all clasees. 

Example:
AP for blue car = 0.6875
AP for red car = 0.4625
AP for yellow van = 0.75

then,
mAP@0.5 = (0.6875 + 0.4625 + 0.75) / 3 = 1.90 / 3 = 0.6333 or 63.33%

To calculate mAP@[0.5:0.95] (COCO mAP), we'd repeat this entire process at IoU thresholds 0.5, 0.55, 0.60, ..., 0.95 and average the results.
## Questions/Next Steps
- How do PASCAL VOC and COCO evaluation standards differ in their AP calculation methods?
- How does Non-Maximum Suppression (NMS) affect mAP scores?
- What are typical mAP benchmarks for production CV systems?

## Source
- learnopencv: Mean Average Precision (mAP) in Object Detection
- datacamp: Precision-Recall Curve in Python Tutorial